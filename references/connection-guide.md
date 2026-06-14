# SSH 连接指南

## 架构

```
Mac (你的工作机) ──SSH 隧道──▶ Windows PC (192.168.1.5)
                                      │
                                      └── FastAPI + pyJianYingDraft (端口 7879)
                                              │
                                              └── 剪映草稿文件
```

Mac 和 Windows 之间有防火墙，不能直连。需要建立 SSH 隧道，把 Windows 的 7879 端口映射到 Mac 本地。

---

## 核心配置

| 项 | 值 |
|:---|:---|
| Windows IP | 192.168.1.5 |
| SSH 用户 | Administrator |
| SSH Key | ~/.ssh/pc_kimi |
| API 端口 | 7879 |
| 脚本位置 | `C:\Users\Administrator\jianying_api.py` |
| Python 路径 | `C:\Python314\python.exe` |
| 开机自启 | 计划任务 `JianYingAPIService` |

---

## 步骤1：确认 Windows 服务在运行

服务已配置计划任务开机自启。先检查是否在运行：

```bash
ssh -i ~/.ssh/pc_kimi Administrator@192.168.1.5 "netstat -ano | findstr 7879"
```

看到 `LISTENING` → 服务正常，继续步骤2。

没有 `LISTENING` → 手动启动服务：

```bash
ssh -i ~/.ssh/pc_kimi Administrator@192.168.1.5 "C:\Python314\python.exe C:\Users\Administrator\jianying_api.py"
```

---

## 步骤2：建立 SSH 隧道

```bash
ssh -i ~/.ssh/pc_kimi -L 7879:localhost:7879 -N Administrator@192.168.1.5
```

这条命令把 Windows 的 7879 端口映射到 Mac 的 7879。

⚠️ **保持这个终端窗口不要关。** 开了隧道后新开一个终端窗口继续下面操作。

---

## 步骤3：验证连通

```bash
curl --noproxy '*' http://localhost:7879/draft/list
```

返回 `{"drafts":["草稿1","草稿2"]}` 或 `{"drafts":[]}` → 通了。

返回 502 → 代理拦截了，确认加了 `--noproxy '*'`。

返回 `Connection refused` → 隧道没开或断了，回到步骤2。

---

## 隧道持久化（可选）

如果不想一直开着终端窗口，可以后台运行：

```bash
ssh -i ~/.ssh/pc_kimi -L 7879:localhost:7879 -N -f Administrator@192.168.1.5
```

`-f` 让它在后台跑。要关掉：

```bash
pkill -f "ssh.*7879.*192.168.1.5"
```
