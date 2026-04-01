# 🏛️ Affairs — 事务总览
> ObsidianVault Digital Kingdom | Est. 2026-03-10

## 目的
ObsidianVaults 是一个基于 Obsidian 的**数字治理架构**，用于：
- 管理跨 AI Agent 的协作工作流
- 持久化各 Bureau 会话记录
- 建立技能库与人格系统，实现 Agent 的自由调用与复用
- 以"国家"比喻组织信息时代的超级工作架构

## 组织结构
```
👑 King (MiiCoo)
├── ⚡ Nexus — 全局总枢纽（King 最高指令）
├── 🔴 _Interrupt — 热插拔指令通道
├── 📝 _Memo_Temp — 上下文快照
├── 🏛️ Gover/ — 治理中枢
│   ├── 🔱 Council — 治理层会议
│   └── Affairs/ — 事务管理
│       ├── 📋 Dispatch — 事务层调度
│       ├── Todo → Doing → Did — 任务生命周期
│       ├── Notes — 杂记
│       └── Future_Plans — 远期规划
├── 🏢 Bureau/ — AI 软件内阁
│   ├── Copilot (Expert / Opus)
│   ├── OpenClaw (总管 / Sonnet·Gemini·GPT)
│   └── ClaudeCode (Secretary)
├── 🤖 Agents/ — 人格档案
│   └── TARS/ — 首席 Agent
├── 🛠️ Skills/ — 技能库
├── 🧩 Modules/ — 中间层工具（占位中）
└── 💬 _ChatSession/ — 各 Bureau 会话持久化
```

## Bureau 概念说明
> Bureau = 拥有系统权限的 AI **软件**（如 VS Code Copilot、Claude Code、OpenClaw）。
> 不同软件有不同的权限级别和调用成本（即使使用相同底层模型）。
> Bureau 调用 Agents，Agents 调用 Skills。模型可在 Bureau 内切换。

## Token Economics
| Bureau | 典型模型 | 成本 | 权限 | 角色 |
|--------|----------|------|------|------|
| Copilot | Opus | 高（但消耗慢） | HIGH | 专家・复杂编码・文件管理（经总结后接手） |
| OpenClaw | Sonnet/Gemini/GPT | 中 | HIGHEST | 总管・系统控制・YOLO监控・协调调度 |
| ClaudeCode | 按需 | 变动 | MEDIUM | 秘书・前端交互・轻量执行・大文本处理 |

## 本目录文件
- [[📋 Dispatch]] — 事务层调度会议
- [[Todo]] — 待办任务
- [[Doing]] — 进行中
- [[Did]] — 已完成
- [[Notes]] — 杂记
- [[Future_Plans]] — 未来规划

## 项目入口（临时、活跃）
> Projects/ 下的文件是当前活跃工作的入口，完成后可归档或删除。

- [[Projects/Ecom_Data_Scraper|🛒 Ecom Data Scraper]] — Python 爬取海外电商数据趋势
- [[Did]] — 已完成
- [[Notes]] — 杂记
- [[Future_Plans]] — 未来规划
