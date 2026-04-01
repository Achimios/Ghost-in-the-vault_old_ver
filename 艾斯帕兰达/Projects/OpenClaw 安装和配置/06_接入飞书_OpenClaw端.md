# 接入飞书 — OpenClaw 端操作记录

> 状态：渠道配置完成 ✅ | Gateway 待启动

---

## 已完成步骤

### 1. 创建飞书应用（飞书开放平台）

- App：OpenClaw爱多事爸爸
- App ID：`cli_a93c7e30b178dbb6`
- App Secret：已配置（存储在 `~/.openclaw/openclaw.json`）
- 权限：已申请
- 机器人能力：已开启

### 2. 添加 Feishu 渠道

```bash
openclaw channels add
```

配置参数：
| 项目 | 值 |
|------|-----|
| Channel | Feishu |
| App ID | `cli_a93c7e30b178dbb6` |
| App Secret | 已存入配置 |
| Connection mode | **WebSocket**（长连接，无需公网URL）|
| Domain | Feishu China (feishu.cn) |
| Group chat policy | Disabled |
| DM policy | pairing（默认）|
| Agent binding | feishu default → main agent |

结果：
```
✅ Channels updated.
Config overwrite: ~/.openclaw/openclaw.json
```

---

## 待完成步骤

### 3. 启动 Gateway

```bash
openclaw gateway start
```

后台运行版：
```bash
openclaw gateway start --daemon
# 或
nohup openclaw gateway > ~/openclaw-gateway.log 2>&1 &
```

验证：
```bash
openclaw gateway status
```

### 4. 飞书开放平台 — 配置事件订阅

> ⚠️ **必须在 Gateway 运行后才能保存**

1. 飞书开放平台 → 你的应用 → **事件与回调** → **事件配置**
2. 订阅方式：选 **"使用 长连接 接收事件"**（不是"将事件发送至开发者服务器"）
3. 点 **添加事件** → 搜索 `im.message.receive_v1` → 添加
4. 保存

### 5. 发布应用

飞书开放平台 → **版本管理与发布** → 创建版本 → 申请发布

### 6. 配对（Pairing）

Bot 默认 DM policy = pairing，需要先配对才能私聊：

```bash
openclaw pairing list      # 查看待配对请求
openclaw pairing approve   # 批准配对
```

或在飞书里给 bot 发消息，Gateway 日志里会出现配对请求，按提示操作。

---

## 常用运维命令

```bash
openclaw channels list          # 查看渠道列表
openclaw gateway status         # 查看 Gateway 状态
openclaw logs --follow          # 实时日志
openclaw gateway restart        # 重启 Gateway
```

---

## 已知问题

| 问题 | 说明 |
|------|------|
| `duplicate plugin id` 警告 | 飞书插件内置+扩展版重复，不影响功能，忽略 |
| `plugins.allow is empty` 警告 | 安全提示，个人使用可忽略 |
