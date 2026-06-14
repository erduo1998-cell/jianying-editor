# Jianying Editor v2 Semantic Recomposition Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Upgrade the `jianying-editor` skill from continuous-range rough cutting to semantic recomposition: original speech only, cross-segment reordering allowed, proposal review before timeline execution.

**Architecture:** This is a documentation/specification migration for a Claude skill. Replace the v1.3 continuous `word_range` workflow in `SKILL.md`, `references/shot-script-format.md`, and `templates/shot-script-template.md` with a v2 pipeline: whisper words → sentence transcript → semantic index → clip proposals → user approval → timeline execution. Keep the existing Windows API/Whisper execution constraints, but change the planning interface from content blocks to semantic units and clip sequences.

**Tech Stack:** Markdown skill files, JSON data contracts, Windows Jianying FastAPI service, local faster-whisper word timestamps, FFmpeg, pyJianYingDraft segments API.

---

## Scope Check

This plan changes the skill instructions and script contract only. It does not modify the Windows API server, `whisper_transcribe.py`, or add new executable Python tooling. The result is immediately usable by Claude agents because skills are instruction-driven.

## File Structure

- Modify: `/Users/erduo/.claude/skills/jianying-editor/SKILL.md`
  - Owns the top-level skill behavior and end-to-end workflow.
  - Must become the authoritative v2 process: semantic recomposition, user-reviewed proposals, natural cutting rules.

- Modify: `/Users/erduo/.claude/skills/jianying-editor/references/shot-script-format.md`
  - Owns the interface between main Agent and execution Subagent.
  - Must change from `内容区块` to `semantic_index + clip_proposal + sequence`.

- Modify: `/Users/erduo/.claude/skills/jianying-editor/templates/shot-script-template.md`
  - Owns the reusable script template agents copy when preparing execution.
  - Must provide a v2 semantic proposal template with concrete fields.

- Leave unchanged: `/Users/erduo/.claude/skills/jianying-editor/references/api-reference.md`
  - Already documents the current API constraints: `start_time` timeline positioning, `speed=1.0`, English draft names, `--noproxy '*'`.

- Leave unchanged unless contradiction is discovered: `/Users/erduo/.claude/skills/jianying-editor/references/connection-guide.md`
  - Connection mechanics do not change.

---

### Task 1: Rewrite `SKILL.md` as v2 semantic recomposition workflow

**Files:**
- Modify: `/Users/erduo/.claude/skills/jianying-editor/SKILL.md`

- [ ] **Step 1: Replace metadata version and positioning**

Change the frontmatter version to `2.0.0`. Replace the opening positioning section with this exact content:

```markdown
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
```

- [ ] **Step 2: Replace the old two-role diagram**

Replace the old `主 Agent（粗剪·文字端）/Subagent（精剪·时间线端）` diagram with this exact v2 role diagram:

```markdown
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
```

- [ ] **Step 3: Replace workflow overview**

Replace the old three-stage overview with this exact v2 overview:

```markdown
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
```

- [ ] **Step 4: Keep Stage 1 but rename its output contract**

Keep the existing API and Whisper connection instructions, but make the end of Stage 1 say:

```markdown
阶段1产物：

- `data/whisper-{草稿名称}.json`：词级时间戳，供句级切分、语义索引和最终执行使用。
- 源视频路径：从 tracks/materials API 获取，供 Subagent 执行 FFmpeg 使用。
```

- [ ] **Step 5: Add Stage 2 sentence transcript section**

Insert this section after Stage 1:

```markdown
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
```

- [ ] **Step 6: Add Stage 3 semantic index section**

Insert this section after sentence transcript:

```markdown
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
```

- [ ] **Step 7: Add Stage 4 clip proposal section**

Insert this section after semantic index:

```markdown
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
```

- [ ] **Step 8: Add Stage 5 user approval gate**

Insert this exact section before execution:

```markdown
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
```

- [ ] **Step 9: Replace Subagent execution rules**

Replace old mechanical gap rules with this priority list and execution contract:

```markdown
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
```

- [ ] **Step 10: Verify `SKILL.md` contains no v1-only constraints**

Run:

```bash
grep -n "主 Agent 只选词范围\|每个区块必须指定\|合并条件: 相邻保留词间隙 ≤ 0.3s\|内容区块" /Users/erduo/.claude/skills/jianying-editor/SKILL.md
```

Expected: no matches for v1-only hard constraints. It is acceptable for historical comparison text to appear only if clearly marked as old behavior, but this implementation should remove those phrases entirely.

---

### Task 2: Rewrite `references/shot-script-format.md` for v2 proposal interface

**Files:**
- Modify: `/Users/erduo/.claude/skills/jianying-editor/references/shot-script-format.md`

- [ ] **Step 1: Replace the title and purpose**

Replace the whole file with a v2 contract. Start with:

```markdown
# 语义重组剪辑脚本格式规范

剪辑脚本是主 Agent 和 Subagent 之间的唯一接口。v2 不再把一条短视频定义为一个连续词范围，而是定义为一组按短视频逻辑排序的语义单元。

主 Agent 负责内容导演：生成句级稿、语义索引、剪辑提案，并让用户确认。
Subagent 负责时间线执行：根据确认后的 sequence 裁剪、轻度精剪、FFmpeg、API 创建草稿。
```

- [ ] **Step 2: Add file dependency section**

Add:

```markdown
## 必需输入文件

每次执行一个 clip proposal 时，Subagent 必须拿到：

| 文件 | 说明 |
|------|------|
| `data/whisper-{draft}.json` | 词级时间戳，最终裁剪依据 |
| `data/transcript-sentences-{draft}.json` | 句级稿，辅助理解 unit 边界 |
| `data/semantic-index-{draft}.json` | 语义单元索引，提供 unit_id 到 word_range 的映射 |
| `data/clip-proposals-{draft}.json` | 已经用户确认的剪辑提案 |
```

- [ ] **Step 3: Add semantic unit schema**

Add the complete `semantic_unit` schema and field explanations exactly as in Task 1 Step 6. Use the same field names: `unit_id`, `sentence_ids`, `word_range`, `time_range`, `text`, `topic`, `roles`, `strength`, `standalone`, `requires_context`, `context_note`, `density`, `recommended_usage`.

- [ ] **Step 4: Add clip proposal schema**

Add the complete `clip_proposal` schema and constraints exactly as in Task 1 Step 7. Use the same field names: `clip_id`, `draft_name`, `title`, `structure`, `target_duration_s`, `estimated_duration_s`, `theme`, `sequence`, `logic_check`.

- [ ] **Step 5: Add Subagent execution protocol**

Add:

```markdown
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
```

- [ ] **Step 6: Add natural cutting rules**

Add:

```markdown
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
```

- [ ] **Step 7: Verify no old `内容区块` contract remains**

Run:

```bash
grep -n "内容区块\|区块1\|主 Agent 只选词范围\|合并条件: 相邻保留词间隔 ≤ 0.3s" /Users/erduo/.claude/skills/jianying-editor/references/shot-script-format.md
```

Expected: no output.

---

### Task 3: Replace `templates/shot-script-template.md` with v2 semantic proposal template

**Files:**
- Modify: `/Users/erduo/.claude/skills/jianying-editor/templates/shot-script-template.md`

- [ ] **Step 1: Replace the template title and metadata**

Replace the whole file with:

```markdown
# 语义重组剪辑脚本模板

## 元信息

```yaml
script_id: clip-[NNN]
source_draft: "[源草稿名]"
output_draft: "[英文草稿名]"
created_at: [YYYY-MM-DD]
status: pending_user_confirmation
mode: semantic_recomposition_original_speech_only
```

## 数据源

```yaml
source_video_path: "[Windows 源视频路径]"
whisper_json: "data/whisper-[源草稿名].json"
sentence_transcript: "data/transcript-sentences-[源草稿名].json"
semantic_index: "data/semantic-index-[源草稿名].json"
clip_proposals: "data/clip-proposals-[源草稿名].json"
api_base: "http://localhost:7879"
```
```

- [ ] **Step 2: Add output settings template**

Add:

```markdown
## 输出规格

```yaml
resolution: "1920x1080"
fps: 30
target_duration_s: [60-90]
max_duration_s: [120]
speed: 1.0
export: false
subtitles: false
background_music: false
```
```

- [ ] **Step 3: Add semantic units excerpt template**

Add:

```markdown
## 使用到的语义单元

| unit_id | time_range | roles | strength | text |
|---------|------------|-------|:--------:|------|
| U014 | 00:07:42.100-00:08:06.300 | hook, claim | 5 | 很多人以为 Agent 越自由越好，但其实越自由越容易跑偏。 |
| U003 | 00:01:20.000-00:01:48.000 | context | 4 | [原话文本] |
```
```

- [ ] **Step 4: Add clip proposal template**

Add:

```markdown
## 剪辑提案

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
```

- [ ] **Step 5: Add user confirmation block**

Add:

```markdown
## 用户确认

执行前必须填写：

```yaml
user_confirmed: false
confirmed_at: null
allowed_changes:
  - 删除某个 unit
  - 调换 unit 顺序
  - 换开头
  - 重新生成整条 clip
```

当 `user_confirmed` 为 `false` 时，Subagent 不得执行 FFmpeg 或创建草稿。
```

- [ ] **Step 6: Add execution summary template**

Add:

```markdown
## Subagent 执行摘要

```yaml
actual_duration_s: null
final_segment_count: null
created_draft: null
status: not_started
failure_reason: null
```

执行后回填：

| 字段 | 说明 |
|------|------|
| `actual_duration_s` | 最终成片时长 |
| `final_segment_count` | FFmpeg 产出的最终子片段数量 |
| `created_draft` | 成功创建的剪映草稿名 |
| `status` | `success` / `failed` |
| `failure_reason` | 失败原因 |
```

- [ ] **Step 7: Verify template uses v2 terminology**

Run:

```bash
grep -n "semantic_recomposition_original_speech_only\|semantic_index\|clip_proposals\|user_confirmed" /Users/erduo/.claude/skills/jianying-editor/templates/shot-script-template.md
```

Expected: at least four matching lines.

---

### Task 4: Consistency pass across all skill docs

**Files:**
- Modify if needed: `/Users/erduo/.claude/skills/jianying-editor/SKILL.md`
- Modify if needed: `/Users/erduo/.claude/skills/jianying-editor/references/shot-script-format.md`
- Modify if needed: `/Users/erduo/.claude/skills/jianying-editor/templates/shot-script-template.md`

- [ ] **Step 1: Verify terminology consistency**

Run:

```bash
grep -R "v1.3\|内容区块\|主 Agent 只选词范围\|严格去除废词\|间隙 ≤ 0.3s" /Users/erduo/.claude/skills/jianying-editor/SKILL.md /Users/erduo/.claude/skills/jianying-editor/references/shot-script-format.md /Users/erduo/.claude/skills/jianying-editor/templates/shot-script-template.md
```

Expected: no matches, except API/Whisper historical notes if they are clearly not part of current behavior. If matches appear in current behavior sections, edit them to v2 wording.

- [ ] **Step 2: Verify v2 files mention all core artifacts**

Run:

```bash
grep -R "transcript-sentences\|semantic-index\|clip-proposals" /Users/erduo/.claude/skills/jianying-editor/SKILL.md /Users/erduo/.claude/skills/jianying-editor/references/shot-script-format.md /Users/erduo/.claude/skills/jianying-editor/templates/shot-script-template.md
```

Expected: each file should mention all three artifacts.

- [ ] **Step 3: Verify user confirmation gate exists**

Run:

```bash
grep -R "用户确认\|user_confirmed\|不允许直接创建草稿\|不得执行 FFmpeg" /Users/erduo/.claude/skills/jianying-editor/SKILL.md /Users/erduo/.claude/skills/jianying-editor/references/shot-script-format.md /Users/erduo/.claude/skills/jianying-editor/templates/shot-script-template.md
```

Expected: matches in all three files or equivalent wording.

- [ ] **Step 4: Verify API constraints are preserved**

Run:

```bash
grep -R "start_time.*累加\|speed=1.0\|英文\|--noproxy" /Users/erduo/.claude/skills/jianying-editor/SKILL.md /Users/erduo/.claude/skills/jianying-editor/references/shot-script-format.md /Users/erduo/.claude/skills/jianying-editor/templates/shot-script-template.md /Users/erduo/.claude/skills/jianying-editor/references/api-reference.md
```

Expected: at least one match for each preserved constraint somewhere in the docs.

- [ ] **Step 5: Manual read-through**

Read the first 160 lines of `SKILL.md` and confirm it is coherent:

```bash
python3 - <<'PY'
from pathlib import Path
p = Path('/Users/erduo/.claude/skills/jianying-editor/SKILL.md')
for i, line in enumerate(p.read_text().splitlines()[:160], 1):
    print(f'{i}: {line}')
PY
```

Expected: the top-level workflow describes v2 semantic recomposition, not v1 continuous range cutting.

---

### Task 5: Optional memory update after successful implementation

**Files:**
- Modify: `/Users/erduo/.claude/projects/-Users-erduo/memory/jianying-editor-project.md`
- Modify: `/Users/erduo/.claude/projects/-Users-erduo/memory/MEMORY.md` only if creating a new memory is necessary; prefer updating the existing Jianying memory.

- [ ] **Step 1: Read existing memory**

Use Read on:

```text
/Users/erduo/.claude/projects/-Users-erduo/memory/jianying-editor-project.md
```

Expected: existing memory describes the v1/v1.3 state.

- [ ] **Step 2: Update memory only if docs were successfully changed**

Append this fact to the body, preserving frontmatter:

```markdown

2026-06-06：`jianying-editor` skill 设计升级为 v2 语义重组型口播切片：全文 → 句级稿 → semantic-index → clip-proposals → 用户确认 → Subagent 执行。核心边界是不改原话但允许跨段重组，解决旧版连续段精剪模板化问题。
**Why:** 用户明确反馈旧版输出模板化、不够精确，最初目标是让 agent 基于带时间码全文打散重组出逻辑通顺、有亮点的口播切片。
**How to apply:** 下次处理剪映口播切片时，先生成语义索引和剪辑提案，用户确认后再创建草稿；不要退回到单个连续词范围脚本。
```

- [ ] **Step 3: Verify memory index still points to the file**

Run:

```bash
grep -n "剪映编辑器项目" /Users/erduo/.claude/projects/-Users-erduo/memory/MEMORY.md
```

Expected: existing index line remains present.

---

## Self-Review

- Spec coverage: The plan covers the approved v2 decisions: cross-segment recomposition, original speech only, proposal before execution, semantic-index core layer, and natural cutting rules.
- Placeholder scan: No task uses TBD/TODO/fill-in placeholders. Bracketed values in templates are intentional user-filled script fields.
- Type consistency: Field names are consistent across tasks: `transcript-sentences`, `semantic-index`, `clip-proposals`, `unit_id`, `word_range`, `time_range`, `sequence`, `logic_check`, `user_confirmed`.
- Scope: This plan is docs/skill-only and does not attempt to change the Windows API or write automation scripts.
- Git note: `/Users/erduo` is not a git repository in this session, so commit steps are intentionally omitted.
