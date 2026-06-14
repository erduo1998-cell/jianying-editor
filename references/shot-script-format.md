# 语义重组剪辑脚本格式规范

剪辑脚本是主 Agent 和 Subagent 之间的唯一接口。v2 不再把一条短视频定义为一个连续词范围，而是定义为一组按短视频逻辑排序的语义单元。

主 Agent 负责内容导演：生成句级稿、语义索引、剪辑提案，并让用户确认。
Subagent 负责时间线执行：根据确认后的 sequence 裁剪、轻度精剪、FFmpeg、API 创建草稿。

---

## 必需输入文件

每次执行一个 clip proposal 时，Subagent 必须拿到：

| 文件 | 说明 |
|------|------|
| `data/whisper-{draft}.json` | 词级时间戳，最终裁剪依据 |
| `data/transcript-sentences-{draft}.json` | 句级稿，辅助理解 unit 边界 |
| `data/semantic-index-{draft}.json` | 语义单元索引，提供 unit_id 到 word_range 的映射 |
| `data/clip-proposals-{draft}.json` | 已经用户确认的剪辑提案 |

---

## 语义单元 schema

一个语义单元是：

> 可以被单独搬动的一小段完整意思。

通常 1-5 个句子，约 5-30 秒。每个 unit 必须保留原话，不做改写。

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

| 字段 | 类型 | 说明 |
|------|------|------|
| `unit_id` | string | 语义单元唯一编号，如 `U014` |
| `sentence_ids` | string[] | 来源句子编号 |
| `word_range` | [number, number] | 对应 whisper JSON 的词索引范围，闭区间 |
| `time_range` | [number, number] | 原视频中的起止秒 |
| `text` | string | 原话文本，不改写 |
| `topic` | string | 语义主题 |
| `roles` | string[] | 这个 unit 可承担的剪辑用途 |
| `strength` | number | 亮点强度，1-5 |
| `standalone` | boolean | 是否可独立理解 |
| `requires_context` | boolean | 是否需要前置上下文 |
| `context_note` | string | 所需上下文说明；没有则为空字符串 |
| `density` | string | `low` / `medium` / `high` |
| `recommended_usage` | string | 推荐使用方式 |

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

---

## clip proposal schema

每条短视频由多个 `unit_id` 组成，允许跨段重排，但不改原话。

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

| 字段 | 类型 | 说明 |
|------|------|------|
| `clip_id` | string | 提案编号，如 `clip_01` |
| `draft_name` | string | 英文剪映草稿名 |
| `title` | string | 给用户看的短视频标题 |
| `structure` | string | 叙事结构 |
| `target_duration_s` | number | 目标时长 |
| `estimated_duration_s` | number | 基于 unit 粗估的时长 |
| `theme` | string | 单条视频主题 |
| `sequence` | object[] | 按成片顺序排列的语义单元 |
| `logic_check` | object | 主 Agent 的逻辑自检结果 |

每条 clip 必须满足：

1. 主题单一。
2. 开头有钩子或明确问题。
3. 中间有解释、方法或案例。
4. 结尾有总结或情绪落点。
5. 不依赖原视频上下文。
6. 不改原话。
7. 不为了凑时长加入弱内容。
8. 相同 unit 默认不重复用于多条视频，除非是特别强的金句。

---

## Subagent 执行协议

1. 读取用户确认后的单条 `clip_proposal`。
2. 按 `sequence` 顺序遍历，不自行调换顺序。
3. 对每个 `unit_id`，在 `semantic-index` 中找到对应 `word_range`。
4. 从 `whisper` 词级 JSON 中提取该范围的词。
5. 以语义单元边界为主，计算安全裁剪范围。
6. 在 unit 内做轻度废词处理和停顿压缩。
7. 为每个最终子片段执行 FFmpeg 预裁剪、倍速和缩放。
8. 创建英文名剪映草稿。
9. 通过 segments API 写入所有片段，`start_time` 按时间轴累加，`speed=1.0`。
10. 汇报实际时长、片段数、失败原因。

---

## 精剪优先级

```text
内容逻辑 > 句意完整 > 人声自然 > 节奏紧凑 > 废词清理
```

### 安全 handle

- 前置：80-120ms
- 后置：120-180ms
- 不得因为删除轻微语气词而切断咬字或呼吸。

### 废词处理

删除：独立出现、前后间隙明显、删除后不影响语气的 `嗯`、`呃`、`啊`、`对吧`、`是吧`、`就是说` 等。
保留：嵌入实义表达、删除会造成跳音、承担自然承接作用的语气词。

### 停顿处理

- 0.3s-0.8s：保留或压到 0.25s
- 0.8s-1.5s：压到 0.3s
- >1.5s：硬切或压到 0.3s

---

## FFmpeg 命令模板

```bash
ffmpeg -y -ss {start_s} -i "SOURCE.mp4" -t {duration} \
  -filter:v "setpts={1/speed}*PTS,scale=1920:1080" \
  -filter:a "atempo={speed}" \
  -c:v libx264 -preset fast -crf 23 -c:a aac -b:a 128k \
  "{output}_sped.mp4"
```

> ⚠️ `-ss` 在 `-i` 前（快速 seek），用 `-t` 而非 `-to`。

---

## API 写入约束

- 所有 curl 必须加 `--noproxy '*'`。
- 草稿命名使用英文，避免中文 URL path 触发 500。
- 倍速在 FFmpeg 阶段完成，segments API 始终传 `speed=1.0`。
- segments API 的 `start_time` 是时间轴绝对位置，必须从 0 开始累加。
- 如果 segments API 返回 500，依次尝试：独立 `track_index`、`add-video`、FFmpeg concat 后单文件导入。
