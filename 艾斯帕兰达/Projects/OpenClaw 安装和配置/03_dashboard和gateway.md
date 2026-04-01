# Dashboard 与 Gateway 说明

---

## 输出逐行解释

```
🦞 OpenClaw 2026.3.13 — You had me at 'openclaw gateway start.'
```
开场白（彩蛋，暗示你接下来要跑的命令）。

---

```
Dashboard URL: http://127.0.0.1:18789/#token=0c05a78e259bda7da172090f3520e7c7e5e3383adadac448
Copied to clipboard.
```

- `127.0.0.1:18789` = **OpenClaw Gateway 的地址**，运行在 WSL Ubuntu 里
- `#token=...` = 你的登录 Token，嵌在 URL 里，打开就自动登录
- `Copied to clipboard` = 已复制到剪贴板（WSL 的剪贴板）

---

```
No GUI detected. Open from your computer:
ssh -N -L 18789:127.0.0.1:18789 archimios@<host>
```

- `No GUI detected` = WSL 没有图形界面，无法自动打开浏览器
- SSH 命令 = **如果 OpenClaw 跑在远程服务器上**（比如云主机），需要用 SSH 端口转发才能本地访问。**你不需要这个**，因为你是 WSL，直接 localhost 就行。

---

```
Then open:
http://localhost:18789/
http://localhost:18789/#token=0c05a78e259bda7da172090f3520e7c7e5e3383adadac448
```

- 第一个：Dashboard 首页，不带 Token（会要求手动输入 Token）
- 第二个：**带 Token 直接登录**，直接打开这个

---

## ⚠️ 关键问题：Gateway 还没启动！

`openclaw dashboard` 只是**打印 URL**，不会启动服务。
你打开浏览器没有看到页面 = Gateway 没在跑。

---

## 正确步骤

### Step 1 — 启动 Gateway

在 Ubuntu 终端里：
```bash
openclaw gateway start
```

或者跑在前台（看日志）：
```bash
openclaw gateway
```

成功后会看到类似：
```
Gateway running on ws://127.0.0.1:18789
```

### Step 2 — 在 Windows 浏览器打开 Dashboard

复制这个 URL 到 Windows 浏览器（Chrome/Edge）：
```
http://localhost:18789/#token=0c05a78e259bda7da172090f3520e7c7e5e3383adadac448
```

> WSL2 的端口会自动转发到 Windows，所以浏览器用 `localhost` 就能访问 WSL 里的服务。

### Step 3 — 看到 Dashboard 后

把 Dashboard 的截图或者页面内容粘到 `_Pardon.md`，我告诉你下一步怎么配置。

---

## 操作记录

| 时间 | 步骤 | 结果 |
|------|------|------|
| 2026-03-15 | onboard 配置完成 | ✅ |
| 2026-03-15 | openclaw dashboard 输出 URL | ✅ |
| 2026-03-15 | Gateway 启动 | 🔄 待操作 |
| 2026-03-15 | Dashboard 打开 | 🔄 待操作 |
