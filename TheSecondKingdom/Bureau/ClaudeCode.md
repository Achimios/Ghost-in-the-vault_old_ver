# 🏢 Bureau: ClaudeCode
> Role: **Secretary** | Typical Model: 按需，推荐Qwen，因为价格便宜 | Privileges: MEDIUM

## Bureau 建立目的
Bureau 是拥有系统权限的 AI **软件**。ClaudeCode 指 Claude Code CLI/API 交互工具。
不同软件即使使用相同底层模型，其权限范围和调用成本截然不同。
ClaudeCode 的优势：成本灵活，适合大量轻量交互和快速迭代。

## Responsibilities
- 前端交互与用户界面任务
- 轻量级代码执行与脚本编写
- 大文本处理（翻译、格式转换、批量操作）
- 文档整理与格式化
- 快速原型搭建

## Operating Mode
- Claude Code CLI / API 模式
- 适合快速迭代、小范围变更
- 大型任务应 escalate 给 Copilot
- 低权限运行，不接触系统级操作
- 定期轮询 [[_Interrupt]] 获取临时指令

## Departments
- Frontend（主）
- Documentation
- Support

## Callable Skills
- [[Skills/Programming]]
- [[Skills/Art_Direction]]（辅助）

## Setup Guide
> Claude Code CLI 配置要点

### CLAUDE.md（项目/全局指令）
- 项目级：项目根目录下 `CLAUDE.md`（每次启动自动加载）
- 全局级：`~/.claude/CLAUDE.md`（所有项目共享）
- 作用：类似 Copilot 的 `copilot-instructions.md`，定义 Agent 行为规则

### .claude/ 目录
```
项目根/
└── .claude/
    ├── settings.json    ← 工具权限配置（允许哪些命令 / MCP 服务器）
    └── agents/          ← Subagent 定义（自定义专用 Agent）
        └── researcher.md
```
- `settings.json`：配置允许执行的 bash 命令、文件操作权限等
- `agents/`：每个 `.md` 文件定义一个 subagent，可通过 `/agent:名称` 调用

### 常用配置
```json
// .claude/settings.json
{
  "permissions": {
    "allow": ["bash", "read", "write"],
    "deny": ["rm -rf /"]
  }
}
```

### ObsidianVault 集成
- CLAUDE.md 中应引用 ObsidianVault 路径和 `\compacto` 规则
- Session 记录写入：`$VAULT_ROOT\_ChatSession\Claude Code\`
