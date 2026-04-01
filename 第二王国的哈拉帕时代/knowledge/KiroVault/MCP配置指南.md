# 🔌 MCP 配置指南

> **Model Context Protocol** · 让 Claude 直接连接外部工具和服务

---

## 📖 什么是 MCP？

MCP 是 Anthropic 开发的开放协议，让 Claude Code 能直接调用外部服务——文件系统、数据库、GitHub、浏览器等——而不需要通过 Bash 中转。

```
传统方式:  Claude → Bash → python脚本 → 文件
MCP方式:   Claude → filesystem MCP → 文件  ✨更快更直接
```

---

## 🗂️ Filesystem MCP（已配置）

### 功能

- 直接读写文件，无需 `python` 或 `Bash`
- 支持目录列表、文件搜索、内容读取
- 权限限定在指定目录，更安全

### 配置位置

`C:/Users/MiiCoo/.claude/.mcp.json`（用户级别，跨项目生效）

> ⚠️ MCP 不能放在 `settings.json`，必须单独放 `.mcp.json`

### 当前配置

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "C:/Program Files/nodejs/npx.cmd",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "E:/KiroVault",
        "E:/■Note_Ware Tips",
        "C:/Users/MiiCoo/Desktop",
        "C:/Users/MiiCoo/.claude"
      ]
    }
  }
}
```

### 已授权目录

| 目录 | 用途 |
|------|------|
| `E:/KiroVault` | 知识库主目录 |
| `E:/■Note_Ware Tips` | 3D笔记源文件 |
| `C:/Users/MiiCoo/Desktop` | 桌面文件 |
| `C:/Users/MiiCoo/.claude` | Claude 配置目录 |

### 生效方式

重启 Claude Code 后运行 `/mcp` 查看连接状态。

---

## 🧩 可用 MCP 插件

### 🌐 Context7

```json
"context7": {
  "command": "npx",
  "args": ["-y", "@upstash/context7-mcp"]
}
```

**功能**：查询最新技术文档（React、Python、ZBrush API 等）
**适合**：写代码时查文档，不用离开 Claude

---

### 🐙 GitHub

```json
"github": {
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-github"],
  "env": { "GITHUB_TOKEN": "your_token" }
}
```

**功能**：读写 Issues、PR、代码仓库
**适合**：项目管理、代码审查

---

### 🎭 Playwright

```json
"playwright": {
  "command": "npx",
  "args": ["@playwright/mcp@latest"]
}
```

**功能**：控制浏览器，截图、填表、爬取网页
**适合**：自动化测试、网页内容提取

---

### 🔍 Serena

**功能**：代码语义分析，理解项目结构
**适合**：大型代码库导航

---

## ⚙️ 如何添加新 MCP

编辑 `C:/Users/MiiCoo/.claude/settings.json`：

```json
{
  "mcpServers": {
    "服务器名称": {
      "command": "npx",
      "args": ["-y", "包名"],
      "env": {
        "API_KEY": "如果需要的话"
      }
    }
  }
}
```

然后运行 `/mcp` 查看连接状态，重启 Claude Code 生效。

---

## 🔄 MCP vs Bash 对比

| 对比项 | Bash | MCP |
|--------|------|-----|
| 速度 | 需要启动进程 | 直接调用 |
| 权限控制 | 宽泛 | 精细（目录级别） |
| 需要确认 | ✅ 每次询问 | ❌ 自动执行 |
| 适合场景 | 系统命令 | 文件/服务操作 |
| 错误处理 | 手动解析 | 结构化返回 |

---

← [[knowledge/KiroVault/Claude-Code指南]] | [[HOME]] | [[knowledge/KiroVault/记忆管理策略|记忆管理 →]]
