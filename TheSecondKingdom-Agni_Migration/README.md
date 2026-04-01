# TheSecondKingdom — Agni Migration
> 👑 King: MiiCoo (Archimios) | Est. 2026-03-10 | Agni v1.0: 2026-03-12
> *火祭不是终点——是净化。旧的燃尽，新的锻出。*

---

## Bureau 接入（所有 AI 软件从这里开始）

1. 读本文件 → 了解王国结构
2. 读 `_Config.md` → 获取 `$VAULT_ROOT`
3. 读你的 Bureau 档案 → `Bureau/{你的名字}.md`
4. 读 `Protocol/Operating.md` → 操作协议
5. 检查 `_Interrupt.md` → 临时指令
6. 进入任务 → `Gover/Dispatch.md`

---

## 架构

```
👑 King (MiiCoo / Archimios)
│
├── Protocol/Operating.md    ← 所有 Bureau 共享的操作协议
├── _Config.md               ← $VAULT_ROOT 全局路径
├── _Interrupt.md            ← 热插拔指令通道
├── _Scratch.md              ← 临时备忘 + AI 回复区
│
├── Gover/                   ← 治理
│   ├── Council.md           ← 政策层（怎么运行）
│   ├── Dispatch.md          ← 事务层（今天做什么）
│   └── Projects/            ← 活跃项目工作文件
│
├── Bureau/                  ← AI 软件（Copilot · OpenClaw · ClaudeCode）
├── Agents/                  ← AI 人格（TARS · Elizabeth · 泰戈尔 · 黑斯廷斯）
│
├── Knowledge/               ← \knowio · 未精炼知识
├── Archive/                 ← \archivo · 精炼永久存档
├── _ChatSession/            ← \compacto · 会话持久化
└── _Lab/                    ← 外部文件临时处理台
```

### 核心分离原则

| 层 | 定义 | 关系 |
|---|------|------|
| **Bureau** | AI 软件（Copilot, OpenClaw, ClaudeCode） | Bureau 调用 Agent |
| **Agent** | AI 人格（TARS, Elizabeth, 泰戈尔, 黑斯廷斯） | Agent 不绑定 Bureau，任何 Bureau 可调用任何 Agent |
| **Protocol** | 操作规则（共享） | 所有 Bureau 遵守同一套协议 |

> *Agent（人格）不绑定 Bureau（软件）— 这是信息时代的超有机社会。资源自由流动，知识链接一切。*

### 治理层级

| 层 | 文件 | 管什么 |
|---|------|--------|
| 🔱 Council | `Gover/Council.md` | 政策、运营偏好、Agent 行为、Bureau 策略 |
| 📋 Dispatch | `Gover/Dispatch.md` | 日常任务、执行协调、Bureau 圆桌 |

King 可在任意层发言。Agent 执行后标记 `[✅ PROCESSED by AGENT YYYY-MM-DD]`。

### 快捷指令

| 指令 | 作用 | 目标 |
|------|------|------|
| `\compacto` | 保存当前对话摘要 | `_ChatSession/` |
| `\archivo` | 归档精炼内容 | `Archive/` |
| `\knowio` | 存入未精炼知识 | `Knowledge/` |
| `\upgradeo` | 系统升级（就地修改协议） | 各协议文件 |

> 这些只是快捷方式。自然语言说"帮我保存""归档这个"效果一样。

---

## 🔥 Agni Migration Notes

本架构从 TheSecondKingdom v2.4 火祭重生：
- 52 文件 → ~20 文件（-60%）
- 3 层治理 → 2 层（删除 Nexus 层）
- Bureau 协议从 Copilot.md 提取为共享 Protocol
- 5 个任务追踪文件 → 合并入 Dispatch
- 占位目录（Skills/Modules/Wares_Begin）→ 焚毁
- Agent 子目录 → 扁平化

**下一步**：合并第一王国（雅典学院）→ 之后进入 Vedic 时代。

---

> *"不是槌的打击，而是水的载歌载舞，使鹅卵石臻于完美。"* — 泰戈尔
