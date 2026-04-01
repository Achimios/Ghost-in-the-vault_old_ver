# _Scratch — 临时工作区
> 备忘 + AI 回复 + 上下文快照。阅后可清。

---

## 📋 Session Index

| # | 标题 | 日期 | 存档路径 |
|---|------|------|----------|
| 001 | 建国大会 | 2026-03-10 | `_ChatSession/Copilot/001_建国_KisVaults与Oasis初始化.md` |
| 002 | 架构重构与会议制度 | 2026-03-10 | `_ChatSession/Copilot/002_朝会_架构重构与会议制度.md` |
| 003 | 记忆与Interrupt机制 | 2026-03-10 | `_ChatSession/Copilot/003_记忆清理与Interrupt升级.md` |
| 004 | 协议大搬家与Interrupt实战 | 2026-03-11 | `_ChatSession/Copilot/004_协议搬家_Interrupt实战_upgradeo.md` |
| 005 | 超级任务+Dispatch批量+upgradeo | 2026-03-12 | `_ChatSession/Copilot/005_超级任务_Dispatch批量_upgradeo.md` |
| 006 | Agni Migration 火祭重建 | 2026-03-12 | `_ChatSession/Copilot/006_Agni_Migration.md` |

## 🏗️ Architecture: Agni v1.0

```
TheSecondKingdom-Agni_Migration/
├── README.md · _Config.md · _Interrupt.md · _Scratch.md
├── Protocol/Operating.md
├── Gover/ (Council · Dispatch · Projects/)
├── Bureau/ (Copilot · OpenClaw · ClaudeCode)
├── Agents/ (TARS · Elizabeth · 泰戈尔 · 黑斯廷斯)
├── Knowledge/ · Archive/ · _ChatSession/ · _Lab/
```

## 🚀 Active Projects

- **Oasis** — `E:\Oasis\` — Nania_Wardrobe (Python, 尚未启动)
- **Ecom_Data_Scraper** — 详见 `Gover/Projects/`

## ⚙️ 当前配置

- Copilot Memory: **关闭**（使用 KisVaults 自建体系）
- Agent 架构: 人格不绑定 Bureau
- pwsh 7.5.4 + VS Code shell integration
- Interrupt: 终端轮换读取 + 完成门

## 💬 AI 回复区
> Agent 较长回复写在此处，King 在 Obsidian 查看。阅后可清。

*(空)*

---

## 🔧 Upgrade Log

### 2026-03-12 — Agni Migration v1.0
| 变更 | 详情 |
|------|------|
| 火祭重建 | 52 文件 → ~20 文件，删除 60% 冗余 |
| 协议共享化 | Bureau/Copilot.md 126KB → Protocol/Operating.md（所有 Bureau 共享） |
| 治理精简 | 3 层 → 2 层（删除 Nexus 层） |
| 任务统一 | Todo/Doing/Did/Notes/Future → Dispatch 单一来源 |
| 扁平化 | Agent 子目录 → 单文件；删除占位目录 |

### 2026-03-15 — ClaudeCode 优化 & OpenClaw 配置
| 变更 | 详情 |
|------|------|
| AskUserQuestion 机制 | 在艾斯帕兰达 Ai_Wares/ClaudeCode.md 中集成 AskUserQuestion 中断机制 |
| 权限扩展 | 添加 WebFetch(*) 和 WebSearch(*) 权限到 Claude Code settings.json |
| 圆桌协作 | 在艾斯帕兰达圆桌会议发起 Copilot 协作讨论 |
| OpenClaw 配置转换 | 生成 DeepSeek 配置文件及替换指南（艾斯帕兰达/Projects/） |
