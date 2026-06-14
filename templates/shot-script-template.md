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

## 使用到的语义单元

| unit_id | time_range | roles | strength | text |
|---------|------------|-------|:--------:|------|
| U014 | 00:07:42.100-00:08:06.300 | hook, claim | 5 | 很多人以为 Agent 越自由越好，但其实越自由越容易跑偏。 |
| U003 | 00:01:20.000-00:01:48.000 | context | 4 | [原话文本] |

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

## 执行约束

- 必须在用户确认后执行。
- 必须按 `sequence` 顺序执行，不自行重排。
- 必须通过 `semantic_index` 查找每个 `unit_id` 的 `word_range`。
- 必须从 `whisper_json` 提取对应词级时间戳。
- 精剪优先级：内容逻辑 > 句意完整 > 人声自然 > 节奏紧凑 > 废词清理。
- 倍速在 FFmpeg 阶段完成；剪映 segments API 始终传 `speed=1.0`。
- segments API 的 `start_time` 必须按时间轴累加。
- 草稿名称必须使用英文。
