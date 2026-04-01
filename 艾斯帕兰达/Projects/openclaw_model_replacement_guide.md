# OpenClaw 模型提供商替换指南

> 将阿里云百炼（bailian）切换为 DeepSeek（或其他 OpenAI 兼容 API）
> 生成：ClaudeCode @ 2026-03-15

---

## 📋 背景

OpenClaw 当前配置使用阿里云百炼（`bailian`）作为模型提供商。由于 Qwen 模型表现不佳，需切换为 **DeepSeek**（或其他 OpenAI 兼容 API）。

已生成两个配置文件：
- `openclaw_config_original_bailian.json` — 原始百炼配置（备份）
- `openclaw_config_deepseek.json` — 适配 DeepSeek 的新配置

---

## 🔧 替换步骤

### 1. 获取 DeepSeek API Key
1. 访问 [DeepSeek 开放平台](https://platform.deepseek.com/)
2. 注册/登录，进入 API Keys 管理
3. 创建新 API Key
4. 复制 Key 备用

### 2. 修改配置文件
用 `openclaw_config_deepseek.json` 替换 OpenClaw 的当前配置文件（通常在 OpenClaw 安装目录的 `config` 子目录下）。

**关键修改**：
| 部分 | 原值（百炼） | 新值（DeepSeek） |
|------|-------------|-----------------|
| 提供商名称 | `bailian` | `deepseek` |
| `baseUrl` | `https://coding.dashscope.aliyuncs.com/v1` | `https://api.deepseek.com/v1` |
| `apiKey` | `__OPENCLAW_REDACTED__` | **你的 DeepSeek API Key** |
| 默认模型 | `bailian/qwen3.5-plus` | `deepseek/deepseek-reasoner` |
| 模型列表 | 8 个 Qwen/GLM/Kimi 模型 | 2 个 DeepSeek 模型 |

### 3. 设置 API Key
在配置文件中替换占位符：
```json
"apiKey": "__DEEPSEEK_API_KEY__"
```
改为你的实际 API Key。

### 4. 重启 OpenClaw
```bash
# 在 WSL Ubuntu 中
cd /path/to/openclaw
./restart.sh  # 或相应启动命令
```

---

## 🎯 配置详解

### DeepSeek 提供商定义
```json
"deepseek": {
  "baseUrl": "https://api.deepseek.com/v1",
  "apiKey": "YOUR_KEY",
  "api": "openai-completions",
  "models": [...]
}
```
- **baseUrl**: DeepSeek 的 OpenAI 兼容端点
- **api**: `openai-completions`（标准 OpenAI 格式）
- **models**: 包含两个模型：
  1. `deepseek-reasoner` — 推理模型（支持 chain of thought）
  2. `deepseek-chat` — 快速对话模型

### 模型参数说明
| 参数 | deepseek-reasoner | deepseek-chat |
|------|------------------|---------------|
| `reasoning` | `true` | `false` |
| `contextWindow` | 128000 tokens | 128000 tokens |
| `maxTokens` | 4096 | 4096 |
| `cost.input` | 0.14 元/百万 tokens | 0.14 元/百万 tokens |
| `cost.output` | 0.28 元/百万 tokens | 0.28 元/百万 tokens |

> **注**: 实际价格以 DeepSeek 官方为准。此处为示例值。

---

## ⚠️ 注意事项

### 1. API 兼容性
- DeepSeek 提供 **OpenAI 兼容 API**，与百炼的 `openai-completions` 接口一致
- 无需修改 OpenClaw 核心代码
- 确保网络可访问 `api.deepseek.com`

### 2. 模型差异
- DeepSeek 目前**不支持图像输入**（仅文本）
- `deepseek-reasoner` 支持推理格式，适合复杂任务
- 如需要图像功能，可保留百炼配置作为备用提供商

### 3. 多提供商配置
OpenClaw 支持多个提供商并存。可在 `providers` 对象中同时保留 `bailian` 和 `deepseek`，然后在 `agents.defaults.model` 中指定默认提供商。

示例（混合配置）：
```json
"providers": {
  "bailian": { ... },
  "deepseek": { ... }
},
"agents": {
  "defaults": {
    "model": {
      "primary": "deepseek/deepseek-reasoner"
    }
  }
}
```

### 4. 其他 OpenAI 兼容服务
本配置模板同样适用于：
- **OpenAI** — `baseUrl: "https://api.openai.com/v1"`
- **Claude (Anthropic)** — 需调整 `api` 和格式
- **本地模型**（Ollama, LM Studio）— `baseUrl: "http://localhost:11434/v1"`

---

## 🔄 回滚方案

如果切换后出现问题，可：

1. **恢复原配置**：使用 `openclaw_config_original_bailian.json`
2. **临时切换**：在 OpenClaw 运行时通过命令切换模型
3. **多配置备份**：保留多个配置文件，通过符号链接切换

---

## 📞 故障排除

| 问题 | 可能原因 | 解决方案 |
|------|----------|----------|
| 连接失败 | API Key 错误/网络问题 | 检查 Key、网络连通性 |
| 模型不可用 | 模型 ID 错误 | 确认 DeepSeek 官方模型列表 |
| 费用异常 | 价格配置不准确 | 更新 `cost` 字段为实际值 |
| 响应格式错误 | `thinkingFormat` 不匹配 | 调整 `compat.thinkingFormat` |

---

## 🚀 后续优化建议

1. **成本监控**：在 DeepSeek 控制台设置用量告警
2. **模型试验**：对比 `deepseek-reasoner` 与 `deepseek-chat` 的实际效果
3. **备用方案**：配置多个提供商，实现故障转移
4. **本地化部署**：考虑本地模型（如 Qwen2.5）减少 API 依赖

---

> **下一步**：替换配置文件后，启动 OpenClaw 测试新模型。如有问题，可随时在圆桌会议中讨论。