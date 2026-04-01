# OpenClaw 配置向导

> 状态：安装完成 ✅ | 配置中 🔄
> 版本：OpenClaw 2026.3.13

---

## 当前状态

`openclaw` 命令已可用，显示 help 菜单 = 安装成功。

下一步：**跑配置向导**

---

## Step 1 — 启动 onboard

在 Ubuntu 终端里跑：

```bash
openclaw onboard
```

---

## 屏幕 1：安全确认

```
◇  I understand this is personal-by-default and shared/multi-user use requires lock-down. Continue?
│  Yes
```

✅ **选 Yes** — 你是个人使用，单用户，风险可接受。

---

## 屏幕 2：Onboarding Mode 选择 ← 你现在在这里

```
◆  Onboarding mode
│  ● QuickStart
│  ○ Manual
```

**建议：选 Manual**（用方向键 ↓ 切到 Manual，再回车）

| 模式 | 说明 |
|------|------|
| QuickStart | 全用默认值，30秒完成，之后用 `openclaw configure` 改 |
| Manual | 每一项都弹出来让你选，边配边学 |

想弄清楚每个设定 → **Manual**
只想快速能跑 → QuickStart

**行动**：↓ 键选 Manual → 回车，把下一屏内容复制到 `_Pardon.md`

---

## Step 2 — 向导会问什么（预览）

向导会分几个阶段，每阶段都可以跳过（按 ESC 或选 Skip）：

| 阶段 | 内容 | 建议 |
|------|------|------|
| 1. AI 模型 | 选 OpenAI / Anthropic / 本地模型 | 先配一个，其他后加 |
| 2. API Key | 粘贴对应的 API Key | 必填，否则 agent 没有大脑 |
| 3. 频道 | Telegram / Discord / WhatsApp 等 | 先配 Telegram（最简单）|
| 4. Gateway | 本地服务端口 | 默认 18789，不用改 |
| 5. Agent 默认值 | agent 名字、默认行为 | 随意填，后面可改 |

---

## Step 3 — API Key 准备

**跑向导前先准备好：**

选一个你有的：
- [ ] **Anthropic Claude** → `https://console.anthropic.com/` → API Keys → Create Key
- [ ] **OpenAI GPT** → `https://platform.openai.com/api-keys` → Create Key
- [ ] **本地模型 (Ollama)** → 不需要 Key，但要先装 Ollama

复制好 Key，待向导问时粘贴。

---

## Step 4 — 频道配置（Telegram 最简单）

如果选 Telegram：
1. Telegram 里搜索 `@BotFather`
2. 发 `/newbot`，按提示给 bot 起名
3. BotFather 会给你一个 Token（格式：`1234567890:ABC-DEF...`）
4. 把这个 Token 粘给 openclaw 向导

---

## 操作记录

| 时间 | 步骤 | 结果 |
|------|------|------|
| 2026-03-15 | 安装完成 | ✅ |
| 2026-03-15 | 跑 configure | 🔄 进行中 |

---

## 遇到的问题

<!-- 把向导里的输出截图文字粘这里 -->
