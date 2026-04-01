# OpenClaw 接入 Claude Sonnet/Opus — 省钱方案对比

> 问题：Anthropic 官方 API 太贵（3 小时 $26）
> 目标：找到最划算的方式在 OpenClaw 里用 Claude

---

## 方案总览

| # | 方案 | 月费/成本 | Claude 模型 | 配置复杂度 | 推荐度 |
|---|------|----------|-------------|-----------|--------|
| A | **GitHub Copilot** | $10-39/月（你已有订阅） | Opus 4.6 / Sonnet 4.6 | ⭐ 最简单 | ⭐⭐⭐⭐⭐ |
| B | **Claude Max 订阅 + 代理** | $100-200/月固定 | Opus/Sonnet 无限量 | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| C | **OpenRouter 中转** | 按量计费（比官方便宜） | 全系列 | ⭐⭐ | ⭐⭐⭐ |
| D | Anthropic API 直连 | 按量（贵） | 全系列 | ⭐ | ⭐ |

---

## 方案 A：GitHub Copilot（最推荐）

**你已经有 Copilot 订阅 → 直接白嫖 Claude 模型**

OpenClaw 原生支持 GitHub Copilot 作为模型提供商，通过 GitHub 设备登录流程获取令牌。

### 支持的 Claude 模型

```
github-copilot/claude-haiku-4.5
github-copilot/claude-opus-4.5
github-copilot/claude-opus-4.6
github-copilot/claude-sonnet-4
github-copilot/claude-sonnet-4.5
github-copilot/claude-sonnet-4.6
```

> 注意：可用模型取决于你的 Copilot 订阅计划。Pro+ 或 Enterprise 解锁更多。

### 配置步骤

```bash
# 1. 登录 GitHub Copilot
openclaw models auth login-github-copilot

# 按提示：浏览器打开 URL → 输入一次性代码 → 授权

# 2. 设置默认模型
openclaw models set github-copilot/claude-sonnet-4.6

# 3. 重启 Gateway
openclaw gateway restart
```

### 配置文件写法

```json5
{
  agents: {
    defaults: {
      model: { primary: "github-copilot/claude-sonnet-4.6" }
    }
  }
}
```

### 优缺点
- ✅ 你已有订阅，零额外成本
- ✅ OpenClaw 原生支持，一条命令搞定
- ❌ 模型可用性受 Copilot 计划限制（Free/Pro/Pro+/Enterprise 不同）
- ❌ 有请求速率限制（个人使用够用）

---

## 方案 B：Claude Max 订阅 + claude-max-api-proxy

**月付 $100-200，无限量使用 Claude Opus/Sonnet**

### 工作原理

```
OpenClaw → claude-max-api-proxy（本地代理）→ Claude Code CLI → Anthropic（订阅）
```

代理把你的 Claude Max/Pro 订阅暴露成 OpenAI 兼容 API，OpenClaw 直接调用。

### 费用对比

| 方式 | 费用 | 用量限制 |
|------|------|---------|
| Anthropic API | Opus: $15/M input, $75/M output | 无限（但贵） |
| Claude Max 订阅 | $200/月固定 | 无限 |

> 如果你每月 API 花费超过 $200，Max 订阅更划算。

### 配置步骤

```bash
# 1. 安装代理
npm install -g claude-max-api-proxy

# 2. 确认 Claude Code CLI 已认证
claude --version

# 3. 启动代理
claude-max-api
# 服务器运行在 http://localhost:3456

# 4. OpenClaw 配置指向代理
openclaw config set env.OPENAI_API_KEY "not-needed"
openclaw config set env.OPENAI_BASE_URL "http://localhost:3456/v1"
openclaw models set openai/claude-opus-4
openclaw gateway restart
```

### 配置文件写法

```json5
{
  env: {
    OPENAI_API_KEY: "not-needed",
    OPENAI_BASE_URL: "http://localhost:3456/v1"
  },
  agents: {
    defaults: {
      model: { primary: "openai/claude-opus-4" }
    }
  }
}
```

### 可用模型

| 模型 ID | 对应 |
|---------|------|
| `claude-opus-4` | Claude Opus 4 |
| `claude-sonnet-4` | Claude Sonnet 4 |
| `claude-haiku-4` | Claude Haiku 4 |

### 优缺点
- ✅ 固定月费，无限量
- ✅ 支持 Opus 4 级别（最强模型）
- ❌ 需要 Claude Max 订阅（$100-200/月）
- ❌ 需要额外运行代理进程
- ❌ 社区工具，非官方支持

---

## 方案 C：OpenRouter 中转

**一个 API Key 访问所有模型，按量计费，比 Anthropic 官方便宜**

### 配置步骤

```bash
# 1. 到 https://openrouter.ai 注册，获取 API Key

# 2. OpenClaw 配置
openclaw onboard --auth-choice apiKey --token-provider openrouter --token "sk-or-xxxx"

# 3. 设置模型
openclaw models set openrouter/anthropic/claude-sonnet-4-5

# 4. 重启 Gateway
openclaw gateway restart
```

### 配置文件写法

```json5
{
  env: { OPENROUTER_API_KEY: "sk-or-..." },
  agents: {
    defaults: {
      model: { primary: "openrouter/anthropic/claude-sonnet-4-5" }
    }
  }
}
```

### 优缺点
- ✅ 一个 Key 多个模型
- ✅ 比 Anthropic 官方便宜（中间商竞价）
- ❌ 仍然按量计费
- ❌ 多一层中转，延迟略增

---

## 方案 D：Anthropic API 直连（你当前在 Copilot VS Code 里用的）

### 两种认证方式

**方式 1：API Key（按量计费）**
```bash
openclaw onboard --anthropic-api-key "sk-ant-xxxx"
openclaw models set anthropic/claude-opus-4-6
```

**方式 2：setup-token（用 Claude 订阅额度）**
```bash
# 在任意机器上跑（需要 Claude Code CLI）
claude setup-token

# 粘贴到 OpenClaw
openclaw models auth paste-token --provider anthropic
openclaw models set anthropic/claude-opus-4-6
```

### 省钱技巧：开启提示缓存

```json5
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-opus-4-6": {
          params: { cacheRetention: "long" }  // 1 小时缓存
        }
      }
    }
  }
}
```

缓存可节省 80-90% 的重复 token 费用。

---

## 推荐决策树

```
你有 Copilot 订阅吗？
├── 是 → 方案 A（GitHub Copilot）→ 零成本，一条命令
│   └── 速率限制不够？→ 方案 B 或 C 补充
├── 否 → 你每月愿花多少？
│   ├── $0-50 → 方案 C（OpenRouter）+ 选便宜模型
│   ├── $100-200 → 方案 B（Claude Max）→ 无限量
│   └── 按需 → 方案 D（API 直连）+ 开缓存
```

---

## 下一步操作

- [ ] 试 方案 A：`openclaw models auth login-github-copilot`
- [ ] 如速率不够，再加 方案 C（OpenRouter）作为 fallback
