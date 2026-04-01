# ✍🏼 Init for Bureau

> **建议做的一件事：** 打开 Copilot Agent 模式，说：
>
> 「帮我把这个项目的所有 Bureau 初始化一遍，读 `Bureau/Copilot.md` 的协议。」
>

> [!NOTE]
> > Copilot 会搞定一切。以下是背景知识，看不看随意。

---

## 各 Bureau 需要什么初始化文件

### 🤝 Copilot Bureau

**文件：** `.github/copilot-instructions.md`

**为什么：** Copilot 在每次对话时会自动读取这个文件作为项目背景。没有它，每次都要重新解释项目是什么。有了它，Copilot 一开口就知道语言、框架、规范、关联 Vault。

**内容包括：** 项目名、语言、运行方式、代码规范、Vault 关联路径。

---

### 🤖 ClaudeCode Bureau

**文件：** 
`settings.json` (安装地址，.claude文件夹内，配置API KEY，设置权限)
你在哪里买的API KEY，就去哪里看如何设置

`CLAUDE.md`（项目根目录）
 Claude Code 启动时自动读取 `CLAUDE.md`。它相当于 ClaudeCode 的 copilot-instructions，告诉它项目结构、常用命令、注意事项。

---

### 🦅 OpenClaw Bureau

**文件：** 目前安装比较麻烦，不建议新手碰哟。

---

## 初始化的本质

这些文件只需创建一次。之后每次 AI 启动，它们就是 AI 的"记忆前置"——无需每次重新介绍项目，不浪费 Token，不依赖 AI 的上下文长度。
