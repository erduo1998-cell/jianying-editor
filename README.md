# 剪映编辑器 (Jianying Editor) v2.0

> 长口播语义重组切片工具 —— 把一小时口播拆成语义单元，跨段重组为多条90秒短视频，一键生成剪映草稿。

[![Version](https://img.shields.io/badge/version-2.0.0-blue)](SKILL.md)
[![Status](https://img.shields.io/badge/status-active-success)]()

---

## 这是什么？

**Jianying Editor** 是一个 Claude Code Skill，解决「长口播 → 多条短视频切片」的内容重组问题。

传统的剪辑方式是「标记时间点 → 手动拖拽」。这个 Skill 把流程变成：

```
带时间码全文 → 句级稿 → 语义索引 → 跨段重组提案 → 用户确认 → 自动生成剪映草稿
```

你不是在剪时间线，你是在导演内容。

---

## v2.0 核心变化

| v1.x | v2.0 |
|------|------|
| 一条短视频 = 一个连续词范围 | 一条短视频 = 3-6个来自不同时间位置的语义单元 |
| 按时间顺序剪 | 按叙事逻辑重组 |
| 直接执行 | 先提案，用户确认后再执行 |
| 没有中间表示层 | 新增语义索引（semantic-index）作为核心接口 |

### 硬边界

1. **允许跨段重组** —— 一条短视频可由多个非连续语义单元组成
2. **不改原话** —— 不补AI旁白，不改写说法
3. **先提案后执行** —— 必须先展示剪辑提案，确认后才创建草稿
4. **精剪优先自然度** —— 内容逻辑、句意完整、人声自然优先于机械删除废词

---

## 架构：内容导演 + 时间线执行员

```
┌─────────────────────────────────┐     ┌──────────────────────────────┐
│  主 Agent（内容导演）             │     │  Subagent（时间线执行员）      │
│                                 │     │                              │
│  读草稿 → 调 Whisper             │────▶│  读取 clip proposal          │
│  生成句级稿                      │     │  读取 semantic-index         │
│  拆语义单元                      │     │  按 sequence 取 unit 词范围   │
│  标注角色/强度/依赖              │     │  单元内轻度去废词、压停顿     │
│  组合跨段短视频提案               │     │  加安全 handle               │
│  做逻辑自检                      │     │  FFmpeg 裁剪/倍速/缩放       │
│  展示提案给用户确认               │     │  API 创建草稿+写入片段       │
└─────────────────────────────────┘     └──────────────────────────────┘
```

---

## 工作流程（6个阶段）

| 阶段 | 做什么 | 产物 |
|:---:|--------|------|
| 1 | 连接Windows剪映API → 读草稿/素材 → 调用本地Whisper | `whisper-{draft}.json` |
| 2 | 词级JSON → 句级稿 | `transcript-sentences-{draft}.json` |
| 3 | 句级稿 → 语义单元索引 | `semantic-index-{draft}.json` |
| 4 | 语义单元 → 跨段重组提案 | `clip-proposals-{draft}.json` |
| 5 | 展示提案 → 用户确认/删改/重排 | 确认后的最终提案 |
| 6 | Subagent执行 → FFmpeg → 剪映API创建草稿 | 剪映草稿文件 |

---

## 前置条件

| 组件 | 说明 |
|------|------|
| **Windows PC** (192.168.1.5) | 运行 pyJianYingDraft 0.2.6 + FastAPI (端口7879) |
| **剪映专业版 5.9.0** ⚠️ | **必须此版本。** 5.9.0 草稿文件未加密，pyJianYingDraft 可直接读写。**升级到更新版本草稿会被加密，整个管线会炸。** 关闭自动更新：设置 → 通用 → 关闭"自动更新"。草稿目录 `E:\jianying\JianyingPro Drafts` |
| **faster-whisper** large-v3-turbo | CUDA加速，词级转写（RTF ≈ 0.1x） |
| **FFmpeg** | 视频裁剪、倍速、缩放 |
| **SSH隧道** | Mac通过SSH隧道访问Windows API |

> ⚠️ **为什么必须剪映 5.9.0？**  
> 5.9.0 是最后一个草稿文件未加密的版本。pyJianYingDraft 库通过直接读写草稿目录中的 JSON 文件来操作时间线。5.9.0 之后的版本对草稿文件做了加密，API 将无法解析草稿内容。**请在剪映设置中关闭自动更新。**

---

## 数据契约

### 语义单元 (Semantic Unit)

```json
{
  "unit_id": "U014",
  "sentence_ids": ["S043", "S044"],
  "word_range": [820, 881],
  "time_range": [462.1, 486.3],
  "text": "很多人以为Agent越自由越好，但其实越自由越容易跑偏。",
  "topic": "Agent 使用误区",
  "roles": ["hook", "claim", "golden_sentence"],
  "strength": 5,
  "standalone": true,
  "density": "high"
}
```

一个语义单元 = 可以被单独搬动的一小段完整意思（1-5个句子，5-30秒）。

### 剪辑提案 (Clip Proposal)

每条短视频由3-6个来自不同时间位置的语义单元按叙事逻辑重组：

```json
{
  "clip_id": "clip_01",
  "title": "你用不好AI，不是因为它不够聪明",
  "structure": "反常识钩子-误区解释-方法-金句结尾",
  "estimated_duration_s": 78,
  "sequence": [
    {"unit_id": "U014", "role_in_clip": "hook"},
    {"unit_id": "U003", "role_in_clip": "context"},
    {"unit_id": "U009", "role_in_clip": "method"},
    {"unit_id": "U017", "role_in_clip": "closing"}
  ],
  "logic_check": {
    "is_self_contained": true,
    "has_clear_hook": true,
    "has_clear_close": true,
    "risk": "低"
  }
}
```

---

## 精剪优先级

```
内容逻辑 > 句意完整 > 人声自然 > 节奏紧凑 > 废词清理
```

- **安全 handle**：前置80-120ms，后置120-180ms
- **废词**：独立出现且删除不影响语气的删除；嵌入实义表达的保留
- **停顿**：0.3-0.8s保留/压到0.25s，0.8-1.5s压到0.3s，>1.5s硬切

---

## 叙事结构

| 结构类型 | 模式 | 适用场景 |
|----------|------|----------|
| 反常识观点型 | hook → context → claim → method → summary | 认知刷新类内容 |
| 问题解决型 | problem → wrong_way → cause → method → result | 方法论/教程 |
| 金句密集型 | golden_sentence → claim → contrast → summary | 情绪/态度类 |
| 案例启发型 | case → conflict → action → insight → takeaway | 故事/经验 |
| 清单方法型 | context → point_1 → point_2 → point_3 → summary | 步骤/清单 |

---

## 已知限制

- `start_time` 是时间轴绝对位置，多片段需累加偏移
- `speed != 1.0` 可能触发 API 500，倍速统一在 FFmpeg 阶段完成
- 中文草稿名在 URL path 中可能500，建议英文命名
- 所有 curl 请求必须加 `--noproxy '*'` 避免被代理拦截
- 暂无删除草稿 API

---

## 文件结构

```
jianying-editor/
├── SKILL.md                          # Skill 主文件（Claude Code 入口）
├── README.md                         # 本文件
├── assets/
│   └── wechat-qrcode.jpg             # 微信二维码
├── references/
│   ├── api-reference.md              # 剪映 API 完整文档（13个接口）
│   ├── connection-guide.md           # SSH 隧道 + Windows 服务指南
│   └── shot-script-format.md         # 语义重组剪辑脚本格式规范
├── templates/
│   └── shot-script-template.md       # 剪辑脚本模板
├── data/                             # 运行时数据（whisper转写、语义索引等）
├── runs/                             # 历史运行记录
└── docs/
    └── superpowers/plans/            # 设计规划文档
```

---

## 技术栈

| 层级 | 技术 |
|------|------|
| AI编排 | Claude Code Skill (主Agent + Subagent) |
| 转写 | faster-whisper large-v3-turbo (CUDA) |
| 视频处理 | FFmpeg |
| 草稿操作 | pyJianYingDraft 0.2.6 + FastAPI |
| 剪映版本 | 剪映专业版 5.9.0 |

---

## 联系

有问题或合作想法？扫码加微信 👇

<p align="center">
  <img src="assets/wechat-qrcode.jpg" alt="微信二维码" width="200">
</p>

---

## License

MIT
