# 🤖 Claude Code 完整指南

> **KiroVault AI入口** · 由 Kiro 维护 · 最后更新: 2026-03-09

---

## 📋 目录

- [[#⚡ 斜杠命令 Slash Commands]]
- [[#🎛️ 操作模式]]
- [[#🔐 权限系统]]
- [[#🧠 记忆与上下文管理]]
- [[#🔌 MCP 服务器]]
- [[#💡 最佳实践]]

---

## ⚡ 斜杠命令 Slash Commands

> 在对话框输入 `/` 触发，是控制 Claude Code 行为的核心工具。

### 🗂️ 会话管理

| 命令 | 功能 | 说明 |
|------|------|------|
| `/clear` | 🧹 清空对话历史 | 释放上下文空间，开始新任务时用 |
| `/compact` | 📦 压缩对话历史 | 保留摘要，节省 token，长会话必备 |
| `/context` | 📊 查看上下文用量 | 显示 token 使用量和剩余空间 |
| `/resume` | ▶️ 恢复上次会话 | 继续之前未完成的对话 |

### 🔧 配置与工具

| 命令 | 功能 | 说明 |
|------|------|------|
| `/config` | ⚙️ 打开配置界面 | 修改模型、权限、行为等设置 |
| `/model` | 🧠 切换 AI 模型 | 在 Opus/Sonnet/Haiku 间切换 |
| `/fast` | ⚡ 切换快速模式 | 同模型更快输出，适合简单任务 |
| `/tools` | 🔨 查看可用工具列表 | 列出所有 Bash/Read/Write 等工具 |
| `/mcp` | 🔌 管理 MCP 服务器 | 查看连接状态、重启服务 |

### 📝 代码与任务

| 命令 | 功能 | 说明 |
|------|------|------|
| `/commit` | 💾 智能生成 git commit | 分析改动自动写 commit message |
| `/review` | 👁️ 代码审查 | 检查当前改动的质量和问题 |
| `/init` | 🚀 初始化项目 | 扫描项目生成 CLAUDE.md |
| `/pr` | 🔀 创建 Pull Request | 自动生成 PR 描述 |

### 💬 帮助与信息

| 命令 | 功能 | 说明 |
|------|------|------|
| `/help` | ❓ 查看帮助 | 显示所有命令和使用说明 |
| `/status` | 📡 查看系统状态 | API 连接、模型信息等 |
| `/login` | 🔑 重新登录 | API key 失效时用 |
| `/logout` | 🚪 退出登录 | 清除认证信息 |
| `/bug` | 🐛 报告问题 | 跳转到 GitHub Issues |

### 🎯 技能 Skills

| 命令 | 功能 |
|------|------|
| `/simplify` | ✨ 审查并简化代码 |
| `/claude-api` | 🤖 Claude API 开发助手 |

---

## 🎛️ 操作模式

### 权限模式（Permission Modes）

```
默认模式 ──► 每次工具调用都询问
     │
     ▼
Accept Edits ──► 自动批准 文件读写（Edit/Write/Read）
     │            仍需确认：Bash命令、网络请求
     ▼
Auto-approve ──► 自动批准 所有工具调用
     │            ⚠️ 谨慎使用，Bash可执行任意命令
     ▼
Plan Mode ──► 只规划不执行，需手动确认后才行动
```

#### 🟢 Accept Edits On（推荐日常使用）

- **自动通过**：Read、Write、Edit、Glob、Grep
- **仍需确认**：Bash 命令（安全边界）
- **适合**：写笔记、整理文件、代码编辑

#### 🟡 Auto-approve Mode

- **自动通过**：所有工具，包括 Bash
- **风险**：可能执行删除、网络、系统命令
- **适合**：完全信任的自动化任务

#### 🔵 Plan Mode（`/plan` 或 Shift+Tab）

- Claude 先**只分析不执行**，列出操作计划
- 你审查后按 **Approve** 才真正执行
- **适合**：复杂多步骤任务，避免意外操作

#### ⚪ 默认模式

- 每个工具调用都弹出确认框
- 最安全，但最繁琐

---

### 快捷键

| 快捷键 | 功能 |
|--------|------|
| `Shift + Tab` | 切换 Plan Mode |
| `Ctrl + C` | 中断当前操作 |
| `↑ / ↓` | 浏览历史输入 |
| `Ctrl + R` | 搜索历史命令 |

---

## 🔐 权限系统

### settings.json 权限配置

位置：`C:/Users/MiiCoo/.claude/settings.json`

```json
{
  "permissions": {
    "allow": [
      "Bash(python *)",        // 允许所有 python 命令
      "Bash(find *)",          // 允许 find 搜索
      "Read(*)",               // 允许读取任何文件
      "Write(E:/KiroVault/*)", // 只允许写 Vault
      "Edit(E:/KiroVault/*)"   // 只允许编辑 Vault
    ],
    "deny": [
      "Bash(rm -rf *)",        // 禁止危险删除
      "Bash(git push *)"       // 禁止自动推送
    ]
  }
}
```

### 权限粒度

```
工具级别    →  "Read(*)"  允许所有读取
路径级别    →  "Write(E:/KiroVault/*)"  只允许特定路径
命令级别    →  "Bash(python *)"  只允许特定命令前缀
```

---

## 🧠 记忆与上下文管理

→ 详见 [[knowledge/KiroVault/记忆管理策略]]

### 三层记忆架构

```
🔴 持久记忆（跨会话）
   ├── CLAUDE.md          → 项目规则，每次自动加载
   ├── memory/MEMORY.md   → AI自动维护的记忆文件
   └── KiroVault/         → 知识库，手动/AI共同维护

🟡 会话记忆（当前对话）
   ├── 对话历史           → /compact 可压缩
   └── core/MemoTemp.md   → AI临时记忆落地

🟢 上下文窗口（实时）
   └── 200k tokens        → /context 查看用量
```

---

## 🔌 MCP 服务器

→ 详见 [[knowledge/KiroVault/MCP配置指南]]

### 已配置

| 服务器 | 状态 | 功能 |
|--------|------|------|
| 🗂️ filesystem | ✅ 已配置 | 直接读写文件，无需 Bash |

### 可用插件

| 插件 | 用途 |
|------|------|
| context7 | 查询最新文档 |
| github | GitHub 操作 |
| playwright | 浏览器自动化 |
| serena | 代码语义分析 |

---

## 💡 最佳实践

### 上下文管理

1. **长任务开始前** → `/context` 检查剩余空间
2. **切换话题时** → `/clear` 清空，避免干扰
3. **长会话中途** → `/compact` 压缩，保留摘要
4. **重要规则** → 写入 `CLAUDE.md`，永久生效

### 记忆管理

1. **项目规则** → `CLAUDE.md`（自动加载）
2. **操作记录** → `MemoryRef/项目名.md`
3. **临时想法** → `core/MemoTemp.md`
4. **知识整理** → `knowledge/` 对应分类

### 效率技巧

- 用 **Plan Mode** 处理复杂任务，先看计划再执行
- 用 **Accept Edits** 处理文件整理，减少确认次数
- 在 `CLAUDE.md` 写明常用路径，减少重复说明
- 用 `[[wikilink]]` 建立笔记间联结，方便 AI 导航

---

← [[HOME]] | [[knowledge/KiroVault/MCP配置指南|MCP配置 →]] | [[knowledge/KiroVault/记忆管理策略|记忆管理 →]]
