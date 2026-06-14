---
name: jianying-editor
description: Use when the user wants to edit video through Jianying (剪映) / CapCut — read draft content, analyze speech via local Whisper timestamps, create semantic recomposition clip proposals, and execute approved batch edits on the Windows Jianying API.
version: 2.0.0
---

# 剪映编辑器 (Jianying Editor)

通过读取剪映本地草稿、调用本地 Whisper 词级转写，把长口播拆成语义单元，再重组为逻辑通顺、有亮点的短视频切片提案。用户确认提案后，Subagent 执行 FFmpeg 裁剪并创建剪映草稿。

## 定位

本 skill 是**长口播语义重组切片工具**，不是连续段粗剪工具。

核心目标：

> 带时间码全文 → 句级稿 → 语义单元 → 跨段重组提案 → 用户确认 → 自动生成剪映草稿。

v2 第一版的硬边界：

1. **允许跨段重组**：一条短视频可以由多个非连续语义单元组成。
2. **不改原话**：不补 AI 旁白，不改写原视频中的说法。
3. **先提案后执行**：必须先展示剪辑提案，用户确认后才创建草稿。
4. **新增 semantic-index**：语义单元是主 Agent 和 Subagent 之间的核心内容接口。
5. **精剪优先自然度**：内容逻辑、句意完整、人声自然优先于机械删除废词。

本 skill 实现**内容导演 + 时间线执行员**两级分工：

```text
主 Agent（内容导演）                  Subagent（时间线执行员）
───────────────────────              ─────────────────────────
读草稿 → 调 whisper                    读取 clip proposal
生成句级稿                              读取 semantic-index + whisper JSON
拆语义单元                              按 sequence 取 unit 的词范围
标注角色/强度/依赖                       在 unit 内轻度去废词、压停顿
组合跨段短视频提案                       加安全 handle，避免切字
做逻辑自检                              FFmpeg 预裁剪/倍速/缩放
展示提案给用户确认                       API 创建草稿+写入片段
```

**主 Agent 做什么：**
- 获取词级转写。
- 生成句级稿 `transcript-sentences-{draft}.json`。
- 生成语义索引 `semantic-index-{draft}.json`。
- 组合剪辑提案 `clip-proposals-{draft}.json`。
- 展示每条 clip 的标题、结构、片段来源、选择理由和逻辑风险。

**Subagent 做什么：**
- 按用户确认后的 `clip_proposal.sequence` 执行。
- 根据 `unit_id` 找到对应 `word_range`。
- 在每个 unit 内做轻度精剪，优先保证人声自然。
- FFmpeg 裁剪、倍速、缩放，并通过剪映 API 创建新草稿。

**Skill 不做什么：**
- 不判断画面内容。
- 不自动添加转场/特效。
- 不自动补桥接旁白。
- 不改写原话。
- 不在用户确认提案前创建草稿。

---

## 1. 前置条件

### 1.1 API 版本

本 skill 基于剪映 API v1.3（pyJianYingDraft 0.2.6 + FastAPI，剪映 5.9.0）。13 个接口均可使用。已知限制：

- **`start_time` 是时间轴绝对位置**（2026-06-05 实测修正）：API 代码 `Timerange(start_time * SEC, dur)` 直接做时间轴定位。多片段需累加偏移，全填 0 会堆叠。
- **`speed != 1.0` 可能触发 500**：倍速在 FFmpeg 阶段完成，segments API 始终传 `speed=1.0`。
- **中文草稿名 URL path 可能 500**：建议草稿命名用英文。
- **所有 curl 必须加 `--noproxy '*'`**，避免被 Mac 代理拦截。

完整文档见 [`references/api-reference.md`](references/api-reference.md)。

### 1.2 Windows API 服务

确保 Windows PC (192.168.1.5) 上的剪映 API 服务在运行，Mac 端建立 SSH 隧道。

服务已配置计划任务 `JianYingAPIService` 开机自启。如未运行，可通过 SSH 手动启动。

详见 [`references/connection-guide.md`](references/connection-guide.md)。

### 1.3 本地 Whisper 转写环境

源视频的语音转文字不依赖剪映内置 ASR。通过 Windows 上的本地 faster-whisper large-v3-turbo + CUDA 完成词级转写。

**转写脚本：** `C:\Users\Administrator\whisper_transcribe.py`
- 输入：视频/音频文件路径
- 输出：词级时间戳 JSON（每个字精确到毫秒）
- 可选：同时输出 SRT 字幕

**已验证：** CUDA 可用，22 分钟视频 RTF ≈ 0.1x（约 2 分钟完成转写）。

**关键：** 不需要用户在剪映里点“智能字幕 → 识别字幕”。skill 自动通过 SSH 调 whisper 拿到词级数据。

---

## 2. 工作流程总览

```text
阶段1: 连接 → 读草稿 → 读轨道/素材 → 调 whisper → 拿到词级时间戳 JSON
            │
阶段2: 词级稿 → 句级稿 transcript-sentences
            │
阶段3: 句级稿 → 语义单元 semantic-index
            │
阶段4: 语义单元 → 跨段剪辑提案 clip-proposals
            │
阶段5: 展示提案 → 用户确认/删改/重排
            │
阶段6: Subagent 执行 → FFmpeg → API → 创建剪映草稿
```

**关键变化（v2.0）：** 不再把一条短视频定义为一个连续词范围。每条短视频由 3-6 个语义单元组成，语义单元可以来自原视频的不同时间位置，但必须保持原话和逻辑闭环。

---

## 3. 阶段1：获取词级时间戳

### 3.1 建立连接

按 [`references/connection-guide.md`](references/connection-guide.md) 建立 SSH 隧道并验证连通。

### 3.2 列出可用的草稿

```bash
curl --noproxy '*' http://localhost:7879/draft/list
```

将草稿列表展示给用户，让用户选择要处理的源草稿。

### 3.3 读取轨道 → 找到视频素材

```bash
curl --noproxy '*' http://localhost:7879/draft/{草稿名称}/tracks
```

从返回结果中找到 `type: "video"` 的轨道，记录其 segments 中的 `material_id`。

```json
{
  "type": "video",
  "segment_count": 1,
  "segments": [
    {"start_s": 0.0, "end_s": 1320.133, "material_id": "A1F97E41-..."}
  ]
}
```

### 3.4 读取素材 → 拿到视频文件路径

```bash
curl --noproxy '*' http://localhost:7879/draft/{草稿名称}/materials
```

用上一步拿到的 `material_id` 匹配 `videos` 数组中的 `id`，取出 `path`：

```json
{
  "videos": [
    {
      "id": "A1F97E41-E71D-4221-8AD9-21A36961FFB9",
      "path": "F:/erduo/耳朵ai ip/万先锋培训项目/中山day8/DJI_20260519130931_0010_D.MP4",
      "duration_us": 1320133333
    }
  ]
}
```

**多视频素材的情况：** 如果 tracks 中有多个不同 material_id 的视频片段，需要分别找到各自的路径。通常一个口播视频只有 1 个 video track + 1 个 segment。

### 3.5 调用本地 Whisper 转写

拿到视频路径后，通过 SSH 在 Windows 上运行 whisper_transcribe.py：

```bash
ssh -i ~/.ssh/pc_kimi Administrator@192.168.1.5 \
  "python C:\Users\Administrator\whisper_transcribe.py \"{视频路径}\" --output C:\Users\Administrator\whisper_output.json"
```

> ⚠️ 视频路径中的反斜杠需转义，或改用正斜杠（如 `F:/erduo/...`）。建议用正斜杠，Windows 下 FFmpeg 和 Python 均可识别。

```bash
scp -i ~/.ssh/pc_kimi Administrator@192.168.1.5:C:/Users/Administrator/whisper_output.json \
  data/whisper-{草稿名称}.json
```

### 3.6 转写输出格式

whisper_transcribe.py 输出词级 JSON 数组：

```json
[
  {"word": "今天", "start": 0.000, "end": 0.320, "probability": 0.98},
  {"word": "我们", "start": 0.320, "end": 0.580, "probability": 0.95},
  {"word": "来",   "start": 0.580, "end": 0.720, "probability": 0.97}
]
```

| 字段 | 类型 | 说明 |
|------|------|------|
| word | string | 单个字/词 |
| start | float | 起始时间（秒，毫秒精度） |
| end | float | 结束时间（秒，毫秒精度） |
| probability | float | 置信度 0.0-1.0 |

### 3.7 阶段1产物

- `data/whisper-{草稿名称}.json`：词级时间戳，供句级切分、语义索引和最终执行使用。
- `source_video_path`：从 tracks/materials API 获取的源视频路径，供 Subagent 执行 FFmpeg 使用。

---

## 4. 阶段2：生成句级稿

Agent 将词级 JSON 整理为句级稿，保存为：

```text
data/transcript-sentences-{草稿名称}.json
```

句级稿格式：

```json
{
  "sentence_id": "S043",
  "word_range": [820, 849],
  "time_range": [462.1, 471.8],
  "text": "很多人以为 Agent 越自由越好，但其实越自由越容易跑偏。"
}
```

切分规则：

- 词间间隙 > 0.5s，优先断句。
- 单句过长时，按自然语义拆分。
- 每句必须保留 `word_range` 和 `time_range`。
- 句级稿只做可读整理，不做内容取舍。

---

## 5. 阶段3：生成语义索引

语义索引是 v2 的核心中间层，保存为：

```text
data/semantic-index-{草稿名称}.json
```

一个语义单元是：

> 可以被单独搬动的一小段完整意思。

通常 1-5 个句子，约 5-30 秒。每个 unit 必须保留原话，不做改写。

格式：

```json
{
  "unit_id": "U014",
  "sentence_ids": ["S043", "S044"],
  "word_range": [820, 881],
  "time_range": [462.1, 486.3],
  "text": "很多人以为 Agent 越自由越好，但其实越自由越容易跑偏。你不是要让它无限发挥，而是要给它清楚的边界。",
  "topic": "Agent 使用误区",
  "roles": ["hook", "claim", "golden_sentence"],
  "strength": 5,
  "standalone": true,
  "requires_context": false,
  "context_note": "",
  "density": "high",
  "recommended_usage": "适合作为开头钩子或核心观点。"
}
```

`roles` 可选值：

- `hook`：开头钩子
- `claim`：核心观点
- `context`：背景说明
- `problem`：痛点/问题
- `method`：方法
- `example`：案例
- `contrast`：对比/反常识
- `warning`：提醒/避坑
- `summary`：总结
- `golden_sentence`：金句
- `transition`：过渡
- `discard`：建议不用

语义索引必须覆盖全文中的有效内容，同时标出低价值或建议不用的内容。

---

## 6. 阶段4：生成短视频提案

剪辑提案保存为：

```text
data/clip-proposals-{草稿名称}.json
```

每条短视频由多个 `unit_id` 组成，允许跨段重排，但不改原话。

格式：

```json
{
  "clip_id": "clip_01",
  "draft_name": "clip-01-agent-boundary",
  "title": "你用不好 AI，不是因为它不够聪明",
  "structure": "反常识钩子-误区解释-方法-金句结尾",
  "target_duration_s": 90,
  "estimated_duration_s": 78,
  "theme": "Agent 使用边界",
  "sequence": [
    {
      "unit_id": "U014",
      "role_in_clip": "hook",
      "reason": "反常识表达，适合开头抓注意力。"
    },
    {
      "unit_id": "U003",
      "role_in_clip": "context",
      "reason": "解释为什么很多人会误用 Agent。"
    },
    {
      "unit_id": "U009",
      "role_in_clip": "method",
      "reason": "给出具体做法。"
    },
    {
      "unit_id": "U017",
      "role_in_clip": "closing",
      "reason": "一句话总结，适合结尾。"
    }
  ],
  "logic_check": {
    "is_self_contained": true,
    "has_clear_hook": true,
    "has_clear_close": true,
    "risk": "低",
    "notes": "四个单元虽然来自不同时间段，但围绕同一主题，逻辑完整。"
  }
}
```

每条 clip 必须满足：

1. 主题单一。
2. 开头有钩子或明确问题。
3. 中间有解释、方法或案例。
4. 结尾有总结或情绪落点。
5. 不依赖原视频上下文。
6. 不改原话。
7. 不为了凑时长加入弱内容。
8. 相同 unit 默认不重复用于多条视频，除非是特别强的金句。

建议优先使用这些叙事结构：

- 反常识观点型：`hook/contrast → context/problem → claim → method/example → summary`
- 问题解决型：`problem → wrong_way → cause → method → result`
- 金句密集型：`golden_sentence → claim → claim → contrast → summary`
- 案例启发型：`case_setup → conflict/problem → action → insight → takeaway`
- 清单方法型：`context → point_1 → point_2 → point_3 → summary`

---

## 7. 阶段5：展示提案并等待用户确认

执行前必须展示剪辑提案，不允许直接创建草稿。

展示格式：

```markdown
# 剪辑提案

源草稿：{draft}
目标：生成 {N} 条 {duration} 口播切片
模式：跨段重组原话，不改写

## Clip 01：{title}

结构：{structure}
预计时长：{estimated_duration_s}s
素材来源：{sequence.length} 个非连续语义单元
逻辑风险：{risk}

1. {start_time} - {end_time}｜{role_in_clip}
   “{unit.text}”
   选择理由：{reason}

建议操作：
- 确认全部执行
- 删除某条 clip
- 删除某个 unit
- 调换 unit 顺序
- 换一个开头
- 重新生成某条 clip
```

只有用户明确确认后，才能进入执行阶段。

---

## 8. 阶段6：Subagent 执行时间线

Subagent 接收：

- `data/whisper-{草稿名称}.json`
- `data/semantic-index-{草稿名称}.json`
- 用户确认后的 `clip_proposal`
- 源视频路径
- API 基地址 `http://localhost:7879`

执行原则：

```text
内容逻辑 > 句意完整 > 人声自然 > 节奏紧凑 > 废词清理
```

具体规则：

1. 按 `clip_proposal.sequence` 顺序执行，不自行重排。
2. 根据 `unit_id` 从 semantic-index 找到 `word_range`。
3. 每个 unit 以句子边界为主，不为删除 0.2 秒停顿切断气口。
4. 默认加安全 handle：前置 80-120ms，后置 120-180ms。
5. 只删除独立废词；嵌入实义表达中的语气词保留。
6. 长停顿压缩而不是清零：
   - 0.3s-0.8s：保留或压到 0.25s
   - 0.8s-1.5s：压到 0.3s
   - >1.5s：硬切或压到 0.3s
7. 控制跳切密度：如果 10 秒内子片段过多，优先合并。
8. FFmpeg 阶段完成倍速，segments API 始终传 `speed=1.0`。
9. segments API 的 `start_time` 必须按时间轴累加。
10. 草稿命名使用英文。

### 8.1 FFmpeg 命令模板

```bash
ffmpeg -y -ss {start_s} -i "SOURCE.mp4" -t {duration} \
  -filter:v "setpts={1/speed}*PTS,scale=1920:1080" \
  -filter:a "atempo={speed}" \
  -c:v libx264 -preset fast -crf 23 -c:a aac -b:a 128k \
  "{output}_sped.mp4"
```

> ⚠️ `-ss` 在 `-i` 前（快速 seek），用 `-t duration` 而非 `-to`（避免容器时长 bug）。

### 8.2 API 写入

1. **创建草稿**

```bash
curl --noproxy '*' -X POST http://localhost:7879/draft/create \
  -H "Content-Type: application/json" \
  -d '{"name":"{english_draft_name}","width":1920,"height":1080,"fps":30}'
```

2. **写入片段**

所有子片段按顺序，`start_time` 累加偏移，`speed=1.0`。

```bash
curl --noproxy '*' -X POST http://localhost:7879/draft/{english_draft_name}/segments \
  -H "Content-Type: application/json" \
  -d '{"segments":[{"type":"video","file_path":"...","start_time":0,"duration":5.0,"speed":1.0,"volume":1.0,"track_index":0}]}'
```

如果 segments API 返回 500：

- 备选方案1：每个片段用独立 `track_index`。
- 备选方案2：用 `add-video` 端点逐个添加。
- 备选方案3：FFmpeg concat 拼接为单文件后 `add-video`。

---

## 9. 交付收尾

完成所有剪辑后：

1. 列出所有新创建的草稿名称。
2. 汇报每条草稿的实际时长和最终片段数。
3. 提醒用户在剪映中打开 Windows PC 查看草稿。
4. 如有失败，提供失败原因和重试建议。

---

## 10. 引用文件

| 文件 | 内容 | 何时读 |
|------|------|--------|
| [`references/connection-guide.md`](references/connection-guide.md) | SSH 隧道建立与连接验证 | 阶段1 开始前 |
| [`references/api-reference.md`](references/api-reference.md) | Windows API 完整接口文档 | 阶段6 执行前 |
| [`references/shot-script-format.md`](references/shot-script-format.md) | 语义重组脚本格式详细规范 | 阶段3-6 |
| [`templates/shot-script-template.md`](templates/shot-script-template.md) | 语义重组剪辑脚本模板 | 阶段4 编写提案时 |
| Windows `C:\Users\Administrator\whisper_transcribe.py` | 词级转写脚本（faster-whisper + CUDA） | 阶段1 获取词级数据 |
