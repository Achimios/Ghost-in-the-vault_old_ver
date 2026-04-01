
> [!quote]
> 上帝为了阻止人类建造巴别塔，故让人们说不同的语言。人类为了继续建造巴别塔，发明了LLM。

# 👑 King Entry — Obsidian Vaults 使用指南
> 欢迎回来，陛下。这是你的数字王国入口。

---

## 这是什么？
Obsidian Vaults 是你的 **AI 协作中枢**——多个 AI 软件（Bureau）在这里接收指令、汇报工作、存储记忆。
你不需要记住任何命令，**直接用自然语言对话就行**。

## 你的 Bureau（AI 软件内阁）
| Bureau         | 软件                     | 角色                     | 怎么用                                       |
| -------------- | ---------------------- | ---------------------- | ----------------------------------------- |
| **Copilot**    | VS Code GitHub Copilot | 专家 — 复杂编码、架构设计、文件管理    | VS Code 聊天窗口                              |
| **OpenClaw**   | Open Interpreter       | 总管 — 系统协调、鼠标键盘控制、屏幕监控  | 终端运行 `interpreter`，详见 [[Bureau/OpenClaw]] |
| **ClaudeCode** | Claude Code CLI        | 秘书 — 轻量前端交互、大文本处理、快速原型 | 终端里 `claude` 命令                           |

> Bureau = AI 软件，不同软件即使用相同 AI 模型，权限和成本也不同。

## 在哪里输入指令？
| 场景               | 在哪里                                                                                                        |
| ---------------- | ---------------------------------------------------------------------------------------------------------- |
| 和 Copilot 对话     | VS Code 聊天窗口                                                                                               |
| 和 Claude Code 对话 | 终端 `claude`                                                                                                |
| 和 OpenClaw 对话    | 终端 `interpreter`（[安装](https://github.com/OpenInterpreter/open-interpreter)：`pip install open-interpreter`） |
| 临时插入指令           | 编辑 [[_Interrupt]]，Agent 下次轮询时读取                                                                            |
| ⚡ 战略指令           | [[⚡ Nexus]] Orders 区 — 全局最高指令                                                                              |
| 🔱 政策变更          | [[Gover/🔱 Council]] Orders 区 — 运营偏好与协议                                                                    |
| 📋 日常任务          | [[Gover/Affairs/📋 Dispatch]] Orders 区 — 具体任务调度                                                            |

## 🔱 Council — 近期政策
> 王国运营偏好与风格规划，在 [[Gover/🔱 Council]] 查看/修改。

## 快捷指令（可选，不用背）
| 指令 | 作用 | 说明 |
|------|------|------|
| `\compacto` | 保存当前对话 | AI 会将会话摘要写入 `_ChatSession/` |
| `\archivo` | 归档精炼信息 | AI 将精炼内容存入 `Archive/` 永久保存 |
| `\knowio` | 存入详细知识 | AI 将大量未精炼内容写入 `Knowledge/` |
| `\upgradeo` | 升级系统协议 | AI 将本次会话的改进写入各协议文件，生成升级日志 |

> 💡 这些指令只是快捷方式。你也可以直接说"帮我保存这次对话"或"把这个归档"，效果一样。

## 王国地图（简版）
```
👑 你在这里
├── ⚡ Nexus        → AI 总入口（Bureau 从这里开始工作）
├── 🔴 _Interrupt   → 临时指令（热插拔，随时写）
├── 📝 _Memo_Temp   → 近期上下文备忘
├── 💬 _Response_Temp → AI 的临时回复（在 Obsidian 里看）
│
├── Gover/          → 治理
│   ├── 🔱 Council  → 政策会议（运营偏好、协议变更）
│   └── Affairs/    → 事务管理
│       ├── 📋 Dispatch → 任务调度
│       ├── Projects/   → 项目工作入口（临时、活跃）
│       └── Todo/Doing/Did → 任务状态流
│
├── Bureau/         → AI 软件档案（Copilot · OpenClaw · ClaudeCode）
├── Agents/         → AI 人格（TARS 等）
├── Skills/         → 技能库
├── Modules/        → 中间层工具（占位中）
├── Knowledge/      → 知识库（\knowio · 大量未精炼内容）
├── Archive/        → 永久归档（\archivo · 精炼内容）
├── _Lab/           → 🧪 临时文件处理工作台（外部文件中间步骤）
└── _ChatSession/   → 历史对话记录（\compacto · 可删可回溯）
```

## AI 使用建议
1. **不用客气** — AI 有完整读写权限，直接说干什么就行
2. **不用记命令** — 自然语言描述意图，AI 会理解
3. **丢失对话？** — 说"从 session XXX 恢复"，AI 会读取 `_ChatSession/` 中的记录
4. **临时打断** — 编辑 `_Interrupt.md`，AI 会轮询到
5. **重要信息** — 说"归档这个"或 `\archivo`，AI 存入 `Archive/`
6. **大量知识** — 说"记下这些"或 `\knowio`，AI 写入 `Knowledge/`
7. **临时文件处理** — 把外部文件扔进 `_Lab/`，AI 在这里中转处理，不污染主目录


## 秘密优化 

1. [[Bureau/Copilot#迭代规则 iteration-logic|迭代运行]]


### 🧠 記憶管理 (拒絕 Token 浪費)

- **記憶本質**：全是**純文本**。Compact 壓縮是「文本總結」，不是向量，可跨 AI 繼承。
    
- **環境隔離**：遇到新任務**直接開新會話**。切換對話比切換模型更能有效避免邏輯干擾。

---

> *详细架构：[[README]] | AI 入口：[[⚡ Nexus]]*
