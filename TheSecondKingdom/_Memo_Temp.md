# _Memo_Temp — Session Context Snapshot
> Last Updated: 2026-03-12 | Latest Session: 005

## 📋 Session Index
| # | 标题 | 日期 | 存档路径 |
|---|------|------|----------|
| 001 | 建国大会 | 2026-03-10 | `_ChatSession/VS Code Copilot/001_建国_KisVaults与Oasis初始化.md` |
| 002 | 架构重构与会议制度 | 2026-03-10 | `_ChatSession/VS Code Copilot/002_朝会_架构重构与会议制度.md` |
| 003 | 记忆与Interrupt机制 | 2026-03-10 | `_ChatSession/VS Code Copilot/003_记忆清理与Interrupt升级.md` |
| 004 | 协议大搬家与Interrupt实战 | 2026-03-11 | `_ChatSession/VS Code Copilot/004_协议搬家_Interrupt实战_upgradeo.md` |
| 005 | 超级任务+Dispatch批量执行+upgradeo | 2026-03-12 | `_ChatSession/VS Code Copilot/005_超级任务_Dispatch批量_upgradeo.md` |

## 🏗️ Architecture: KisVaults Kingdom (v2.4)
```
👑 King (MiiCoo / Archimios)
├── ⚡ Nexus — 全局总枢纽 [🗣️ Bureau 圆桌]
├── 🔴 _Interrupt — 热插拔指令（v3: 终端轮换读取 + 完成门）
├── 📝 _Memo_Temp — 上下文快照（本文件）
├── 💬 _Response_Temp → AI 的临时回复
├── ⚙️ _Config.md — $VAULT_ROOT 全局路径配置
├── 🧪 _Lab/ — 外部文件处理工作台
│
├── 🏛️ Gover/
│   ├── 🔱 Council — 治理层会议 [🗣️ Bureau 圆桌]
│   └── Affairs/ — 事务管理
│       ├── 📋 Dispatch — 事务层调度 [🗣️ Bureau 圆桌] [📍 回复位置规则]
│       ├── Todo / Doing / Did
│       ├── Notes / Future_Plans
│       └── index — 事务总览
├── 🏢 Bureau/ — Copilot (v1.2), OpenClaw, ClaudeCode, index
├── 🤖 Agents/ — TARS (v3.1), 黑斯廷斯, 泰戈尔(v1.0), Elizabeth(v1.0)
├── 🛠️ Skills/ — Programming, Art, 3D, SysAdmin
├── 🧩 Modules/ — 占位中
├── 📚 Knowledge/ — `\knowio` 触发
├── 📦 Archive/ — `\archivo` 触发
├── 🧰 Wares_Begin/ — 新用户入门套件
└── 💬 _ChatSession/ — VS Code Copilot, Claude Code, Open Claw
```

## 🚀 Project: Oasis
- Main dir: `E:\Oasis\`
- First project: `Nania_Wardrobe` (Python) — 尚未启动开发

## ⌨️ Key Commands
| 命令 | 功能 |
|------|------|
| `\compacto` | 会话持久化 → `_ChatSession/` |
| `\archivo` | 精炼归档 → `Archive/` |
| `\knowio` | 未精炼知识 → `Knowledge/` |
| `\upgradeo` | 系统升级 → 就地更新协议文件 + 升级日志 |
| `_Interrupt.md` | 热插拔指令 + 终端轮换完成门 |
| `_Response_Temp.md` | AI 临时回复（Obsidian 查看） |

## ⚙️ 当前配置要点
- Copilot 官方记忆：**已关闭** — 使用 KisVaults 自建体系
- TARS v3.1：纯人格文件，操作协议已迁至 Bureau/Copilot.md
- Bureau/Copilot.md：含全部 12 个操作协议（含 `\upgradeo`），Protocol v1.2
- Interrupt v3：终端轮换读取（5种命令循环 + UTF-8 编码修复）+ 完成门机制
- pwsh 7.5.4：已安装，VS Code 终端已配置 shell integration
- Agent 架构：人格不绑定 Bureau，任何 Bureau 可调用任何 Agent
- Agents：TARS（工程）、黑斯廷斯（人文/研究）、泰戈尔（诗歌）、Elizabeth（好奇/感知）
- Wares_Begin/：新用户入门文档套件（4 文件）
- 会议三级均含 🗣️ Bureau 圆桌发言区
- Dispatch 含 📍 回复位置规则

## 🔧 Upgrade Log — 2026-03-12 (v1.2)
| 变更 | 文件 | 详情 |
|------|------|------|
| 超级任务执行 | 多文件 | 创建泰戈尔 Agent v1.0、Elizabeth Agent v1.0、3份研究报告合成行动计划、InternetVin归档+知识整理 |
| Wares_Begin 入门套件 | `Wares_Begin/` (4 文件) | Copilot_Basics, 01_Begin_Your_Kingdom, 02_Init_for_Bureau, index |
| Bureau 圆桌 | Nexus, Council, Dispatch | 三级会议均新增 🗣️ Bureau 圆桌发言区 |
| 回复位置规则 | Dispatch, Copilot.md §9 | 软件内→对话框；Obsidian→_Response_Temp；King指定→按指定 |
| InternetVin 精炼 | Archive/, Knowledge/ | Archive: 方法论+审美精炼；Knowledge: 完整美化版 |
| Protocol v1.2 | Bureau/Copilot.md | 版本升级，新增回复位置规则到 §9 Response Protocol |
| TARS v3.1 | Agents/TARS/index.md | 版本同步升级 |
| Architecture v2.4 | _Memo_Temp.md | 新增 Wares_Begin、Bureau圆桌标注、4 Agents、_Config.md |
| $VAULT_ROOT | _Config.md (已完成) | 全局路径变量，本次确认已完成并跳过 |
| Did 记录 | Did.md | 两批次执行记录完整入账 |

## 🔧 Upgrade Log — 2026-03-11
| 变更 | 文件 | 详情 |
|------|------|------|
| 协议大搬家 | TARS index → Bureau/Copilot.md | TARS v2.1→v3.0 纯人格；13 个协议迁入 Bureau |
| Interrupt 轮换读取 | Bureau/Copilot.md §4 | 5 种终端命令循环，避免重复检测 |
| `\upgradeo` 机制 | Bureau/Copilot.md §11 + King Entry | 新增系统升级指令 |
| pwsh 7.5.4 | settings.json + winget | 安装 + shell integration 配置 |
| copilot-instructions.md | .github/ | 引用从 TARS index → Bureau/Copilot |
| **乱码修复** | Bureau/Copilot.md §4 轮换表 | 加 `-Encoding UTF8`、`chcp 65001`、优先无乱码命令 |
| **黑斯廷斯 Agent** | Agents/黑斯廷斯/index.md v1.1 | 新建人格，不限 Bureau，中文文件名 |
| **Agent 架构哲学** | Bureau/Copilot.md §6 | Agent 不绑定 Bureau，高度有机复用 |
| Knowledge/惊世方法论.md | 新建 | 罗素（逻辑原子主义）+ 香农（信息熵）|

## v2.3 新增 (Session 002 最终)
- `_Lab/` 外部文件处理工作区：分为 `01_read/` `02_dealed/` `03_to_delete/`，King 手动删除
- TARS 删除任何文件必须走回收站，不可直接删除
- 哲学方法论对话分析报告：`_Lab/Research_Report_哲学方法论对话分析.md`
- `temp.markdown`（DeepSeek对话110KB）已处理，移入 `_Lab/02_dealed/`
- 核心思想：巴别塔隐喻 / FK→IK范式 / 语言即接口感受是底层 / Bureau-Ministry分治
- Kingdom evolves: 村镇→城邦→王国，治理架构参考英国宪政（公务员永续，政客换届）
- Affairs/Projects/ — 项目工作入口
- Council 政策范围明确（运营偏好、协议变更、工作风格）
- Interrupt 复杂机制延后，当前偶尔轮询
