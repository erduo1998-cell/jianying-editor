# 剪映 API 接口文档

> 基地址：`http://localhost:7879`
> 版本：v1.3 | 2026-06-05
> 基于 pyJianYingDraft 0.2.6 + FastAPI，剪映 5.9.0
> ⚠️ 所有 curl 必须加 `--noproxy '*'`，否则会被 Mac 代理拦截
> Windows 路径在 JSON 中用双反斜杠 `\\` 或正斜杠 `/`

---

## 服务概况

Windows PC (192.168.1.5) 上运行 FastAPI 服务，直接操作剪映草稿文件（无需打开剪映界面）。

| 配置项 | 值 |
|:---|:---|
| API 服务地址 | `http://localhost:7879`（SSH 隧道映射） |
| Windows 内网地址 | `192.168.1.5:7879` |
| 草稿目录 | `E:\jianying\JianyingPro Drafts` |
| 脚本位置 | `C:\Users\Administrator\jianying_api.py` |
| Python 路径 | `C:\Python314\python.exe` |
| 开机自启 | 计划任务 `JianYingAPIService` |
| Whisper 转写 | `C:\Users\Administrator\whisper_transcribe.py`（faster-whisper large-v3-turbo + CUDA） |
| 剪映版本 | 5.9.0（草稿文件未加密，所有接口正常） |

---

## 接口总览

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/draft/list` | 列出所有草稿 |
| POST | `/draft/create` | 创建新草稿 |
| POST | `/draft/from-template` | 从模板创建草稿 |
| GET | `/draft/{name}` | 读取草稿详情 |
| GET | `/draft/{name}/timeline` | 读取文字轨道时间线 |
| GET | `/draft/{name}/tracks` | 读取所有轨道 |
| GET | `/draft/{name}/materials` | 读取素材列表（含文件路径） |
| POST | `/draft/{name}/add-video` | 添加视频素材 |
| POST | `/draft/{name}/add-audio` | 添加音频素材 |
| POST | `/draft/{name}/add-text` | 添加文字 |
| POST | `/draft/{name}/add-subtitle` | 添加 SRT 字幕 |
| POST | `/draft/{name}/replace-materials` | 替换素材（模板模式） |
| POST | `/draft/{name}/segments` | 批量写入片段 |
| POST | `/draft/{name}/export` | 导出视频 |

---

## 1. 列出草稿

```bash
curl --noproxy '*' http://localhost:7879/draft/list
```

返回：
```json
{"drafts": ["草稿1", "草稿2"]}
```

---

## 2. 创建新草稿

```bash
curl --noproxy '*' -X POST http://localhost:7879/draft/create \
  -H "Content-Type: application/json" \
  -d '{"name":"我的新视频","width":1920,"height":1080,"fps":30}'
```

| 参数 | 必填 | 说明 |
|------|:---:|------|
| name | 是 | 草稿名称 |
| width | 否 | 视频宽度，默认 1920 |
| height | 否 | 视频高度，默认 1080 |
| fps | 否 | 帧率，默认 30 |

---

## 3. 从模板创建

```bash
curl --noproxy '*' -X POST http://localhost:7879/draft/from-template \
  -H "Content-Type: application/json" \
  -d '{"template_name":"我的模板","new_name":"新视频"}'
```

| 参数 | 必填 | 说明 |
|------|:---:|------|
| template_name | 是 | 已有草稿名称（作为模板） |
| new_name | 是 | 新草稿名称 |

用途：保留模板的转场、特效、贴纸等，只替换素材和文字。

---

## 4. 读取草稿详情

```bash
curl --noproxy '*' http://localhost:7879/draft/{草稿名称}
```

返回草稿元信息、轨道统计、素材概览。

---

## 5. 读取文字时间线

```bash
curl --noproxy '*' http://localhost:7879/draft/{草稿名称}/timeline
```

返回草稿中所有文字轨道的内容，带时间码（秒）：

```json
{
  "draft": "草稿名",
  "encrypted": false,
  "timeline": [
    {"start_s": 0.0, "end_s": 3.0, "content": "第一句话"},
    {"start_s": 3.0, "end_s": 6.5, "content": "第二句话"}
  ]
}
```

| 字段 | 说明 |
|------|------|
| start_s | 起始时间（秒，浮点数） |
| end_s | 结束时间（秒，浮点数） |
| content | 文字内容 |

---

## 6. 读取所有轨道

```bash
curl --noproxy '*' http://localhost:7879/draft/{草稿名称}/tracks
```

返回所有类型的轨道（视频、音频、文字）及每个片段的时间码。

---

## 7. 读取素材列表（含文件路径）

```bash
curl --noproxy '*' http://localhost:7879/draft/{草稿名称}/materials
```

返回所有素材的 ID、文件路径、时长等：

```json
{
  "name": "草稿名",
  "videos": [
    {"id": "A1F97E41-...", "path": "F:/erduo/视频.mp4", "duration_us": 1320133333}
  ],
  "audios": [
    {"id": "B2...", "path": "F:/erduo/音频.mp3", "duration_us": 5000000}
  ],
  "texts": [
    {"id": "C3...", "content": "文字内容"}
  ]
}
```

| 字段 | 说明 |
|------|------|
| videos[].id | 素材 ID，对应 tracks 中 segment 的 material_id |
| videos[].path | 视频文件的完整路径 |
| videos[].duration_us | 素材时长（微秒） |
| audios[].id/path/duration_us | 同上，音频素材 |
| texts[].id/content | 文字素材 ID 及内容 |

**用途：** 配合 tracks API，通过 material_id 匹配拿到视频源文件路径，供 whisper 转写等下游使用。

---

## 8. 添加视频素材

```bash
curl --noproxy '*' -X POST http://localhost:7879/draft/{草稿名称}/add-video \
  -H "Content-Type: application/json" \
  -d '{"file_path":"C:\\路径\\视频.mp4","volume":1.0,"start_time":0}'
```

| 参数 | 必填 | 说明 |
|------|:---:|------|
| file_path | 是 | 视频文件的完整路径（Windows） |
| volume | 否 | 音量 0.0-1.0，默认 1.0 |
| start_time | 否 | 从源视频第几秒开始截取 |

---

## 9. 添加音频素材

```bash
curl --noproxy '*' -X POST http://localhost:7879/draft/{草稿名称}/add-audio \
  -H "Content-Type: application/json" \
  -d '{"file_path":"C:\\路径\\音频.mp3","volume":0.8,"fade_in":"3s","fade_out":"3s"}'
```

| 参数 | 必填 | 说明 |
|------|:---:|------|
| file_path | 是 | 音频文件路径（Windows） |
| volume | 否 | 音量 0.0-1.0 |
| fade_in | 否 | 淡入时长，如 "3s" |
| fade_out | 否 | 淡出时长，如 "3s" |

---

## 10. 添加文字

```bash
curl --noproxy '*' -X POST http://localhost:7879/draft/{草稿名称}/add-text \
  -H "Content-Type: application/json" \
  -d '{"text":"Hello 世界","font_size":60,"duration":5.0,"color":"#FF0000"}'
```

| 参数 | 必填 | 说明 |
|------|:---:|------|
| text | 是 | 文字内容 |
| font_size | 否 | 字号 |
| duration | 否 | 显示时长（秒） |
| color | 否 | 十六进制颜色，如 "#FF0000" |
| start_time | 否 | 开始时间（秒） |

---

## 11. 添加 SRT 字幕

```bash
curl --noproxy '*' -X POST http://localhost:7879/draft/{草稿名称}/add-subtitle \
  -H "Content-Type: application/json" \
  -d '{"srt_path":"C:\\路径\\字幕.srt"}'
```

| 参数 | 必填 | 说明 |
|------|:---:|------|
| srt_path | 是 | SRT 文件完整路径（Windows） |

---

## 12. 替换素材（模板模式）

```bash
curl --noproxy '*' -X POST http://localhost:7879/draft/{草稿名称}/replace-materials \
  -H "Content-Type: application/json" \
  -d '{"replacements":{"原始视频.mp4":"C:\\新路径\\新视频.mp4","原始音频.mp3":"C:\\新路径\\新音频.mp3"}}'
```

| 参数 | 说明 |
|------|------|
| replacements | 键值对：原始素材文件名 → 新素材完整路径 |

---

## 13. 批量写入片段

> ⚠️ **2026-06-05 实测修正：`start_time` 是时间轴上的绝对位置，不是源素材偏移量。** 
> API 代码 `Timerange(int(seg.start_time * SEC), dur_us)` 直接用作时间轴定位。
> 所有 segment 填相同的 start_time 会堆叠在一起而非按数组顺序拼接。

### 正确用法

segments API 的工作方式：
- **`start_time` = 该片段在时间轴上的起始位置（秒），从 0 开始累加**
- `duration` = 片段的播放时长（秒）
- `speed` = 总是 1.0（倍速在 FFmpeg 阶段完成）
- 片段按 `start_time` 在时间轴上定位，不会自动拼接

**推荐流程：FFmpeg 预裁剪 + 累加 start_time**

```
FFmpeg 裁剪每个源片段 → 独立 .mp4 文件
→ 计算累加偏移: clip_01 start=0, clip_02 start=clip_01.end, ...
→ segments API（speed=1.0, start_time=累加值, duration=该段时长）
```

```bash
curl --noproxy '*' -X POST http://localhost:7879/draft/{草稿名称}/segments \
  -H "Content-Type: application/json" \
  -d '{
    "segments": [
      {
        "type": "video",
        "file_path": "C:\\素材\\clip_01.mp4",
        "start_time": 0,
        "duration": 15.0,
        "speed": 1.0,
        "volume": 1.0,
        "track_index": 0
      },
      {
        "type": "video",
        "file_path": "C:\\素材\\clip_02.mp4",
        "start_time": 15.0,
        "duration": 12.5,
        "speed": 1.0,
        "volume": 1.0,
        "track_index": 0
      },
      {
        "type": "text",
        "content": "显示的文本内容",
        "start_time": 0,
        "duration": 3.0,
        "track_index": 1
      }
    ]
  }'
```

每个 segment 的字段：

| 参数 | 类型 | 说明 | 适用于 |
|------|------|------|:---:|
| `type` | string | `"video"` / `"audio"` / `"text"` | 全部 |
| `file_path` | string | 素材文件路径（Windows）。可直接用正斜杠 `F:/path/file.mp4` | video, audio |
| `content` | string | 文本内容 | text |
| `start_time` | number | **时间轴上的起始位置（秒）**——从 0 累加。clip_01=0, clip_02=clip_01的结束时间, ... | 全部 |
| `duration` | number | 片段的播放时长（秒）。预裁剪文件的真实时长 | 全部 |
| `speed` | number | 播放倍速，默认 1.0。**⚠️ 始终填 1.0**，倍速在 FFmpeg 阶段完成 | video, audio |
| `volume` | number | 音量 0.0-1.0，默认 1.0 | video, audio |
| `fade_in` | string | 淡入时长，如 "2s"（仅 audio） | audio |
| `fade_out` | string | 淡出时长，如 "3s"（仅 audio） | audio |
| `font_size` | integer | 字号（text 需要），默认 40 | text |
| `track_index` | integer | 轨道序号，从 0 开始 | 全部 |
| `create_if_not_exists` | boolean | 草稿不存在时自动创建 | 全部 |

### ⚠️ 常见错误

| 错误做法 | 为什么不行 |
|----------|-----------|
| 所有 segment start_time=0 | 全部堆叠在时间轴开头，互相覆盖而非顺序排列 |
| 中文草稿名在 URL path | curl URL 编码中文草稿名仍可能 500，**建议用英文命名草稿** |
| 多段不同文件 + speed != 1.0 | 可能触发 500 Internal Server Error |
| 相邻片段源时间码重叠 | 导出的素材内容重复；后一个片段的源起始时间必须 ≥ 前一个片段的源结束时间 |

### 正斜杠 vs 反斜杠

Windows 路径在 JSON 中推荐用正斜杠 `F:/path/file.mp4`，避免 JSON 转义的麻烦。实测正斜杠可用。

### 同一草稿只能调一次

`POST /draft/{name}/segments` 每个草稿只能调用一次。第二次调用会叠加而非覆盖。

### 与 add-video 的区别

| | segments | add-video |
|--|----------|-----------|
| start_time 含义 | 源素材偏移量 | 源素材偏移量 |
| 拼接方式 | 数组顺序 | 单段，多次调用叠加 |
| 多次调用 | ⚠️ 同一草稿只能调一次 | ✅ 可多次调用 |
| speed 参数 | ✅ 有但不建议用 | ❌ 无此参数 |

**选择建议：** 需要拼多段素材 → 用 segments（一次传完）。需要灵活追加 → 用 add-video（但没有 speed）。

---

## 14. 导出视频

```bash
curl --noproxy '*' -X POST http://localhost:7879/draft/{草稿名称}/export \
  -H "Content-Type: application/json" \
  -d '{"output_path":"C:\\Users\\Administrator\\Desktop\\成品\\我的视频.mp4"}'
```

> ⚠️ 导出需要剪映窗口打开。

---

## 典型工作流程

### 场景1：用素材做一条新视频

```
① 创建草稿             → POST /draft/create
② 批量添加片段         → POST /draft/{name}/segments（一次搞定视频+音频+文字）
③ 添加字幕             → POST /draft/{name}/add-subtitle
④ 读取文字时间线验证   → GET /draft/{name}/timeline
⑤ 导出成品             → POST /draft/{name}/export
```

### 场景2：套模板批量生产

```
① 从模板创建       → POST /draft/from-template
② 替换素材         → POST /draft/{name}/replace-materials
③ 导出             → POST /draft/{name}/export
```

---

## 草稿清理

API 暂无删除草稿接口。测试积压的垃圾草稿通过 SSH 手动清理：

```bash
# 列出所有草稿目录
ssh -i ~/.ssh/pc_kimi Administrator@192.168.1.5 "dir E:\jianying\JianyingPro Drafts"

# 删除指定草稿（谨慎：不可恢复）
ssh -i ~/.ssh/pc_kimi Administrator@192.168.1.5 "rmdir /s /q \"E:\jianying\JianyingPro Drafts\草稿名称\""
```

> 规划中：未来在 API 中新增 `DELETE /draft/{name}` 接口。

---

## 通用注意事项

1. **路径格式**：Windows 路径在 JSON 里要用双反斜杠 `\\`，或者用正斜杠 `/`
2. **素材文件**：素材必须已经在 Windows 电脑上（可通过 SCP 或飞书云盘传输到素材文件夹）
3. **中文路径**：pyJianYingDraft 遇到中文文件名可能有编码问题，建议素材文件名用英文
4. **草稿刷新**：创建草稿后如在剪映中看不到，点进别的草稿再退出或重启剪映刷新
5. **API 服务**：已设置计划任务开机自启，若挂了可通过 SSH 手动重启：
   ```bash
   ssh -i ~/.ssh/pc_kimi Administrator@192.168.1.5 "python C:\Users\Administrator\jianying_api.py"
   ```
6. **中文草稿名**：curl 直接 `-d` 传中文 JSON 可能因空格/编码导致 shell 断裂。推荐做法：
   ```bash
   # 写 JSON 到临时文件
   cat > /tmp/jy_payload.json << 'EOF'
   {"name":"我的新视频","width":1920,"height":1080,"fps":30}
   EOF
   # 用 --data-binary 传文件
   curl --noproxy '*' -X POST http://localhost:7879/draft/create \
     -H "Content-Type: application/json" \
     --data-binary @/tmp/jy_payload.json
   ```
   所有 POST 请求均可用此模式，避免 shell 转义问题。
