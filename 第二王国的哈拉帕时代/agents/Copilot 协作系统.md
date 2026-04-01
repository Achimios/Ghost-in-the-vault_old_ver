# 🤖 Claude Code × Copilot 协作系统

> "独行者速，众行者远" — 非洲谚语

---

## 协作架构

```
┌────────────────────────────────────────────────────────────┐
│                     任务分类决策树                          │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  任务类型判断：                                             │
│                                                            │
│  ├─ 文件操作/整理/笔记 → Claude Code (TARS)               │
│  ├─ 代码审查/Bug 查找   → Claude Code (明日香)            │
│  ├─ 架构评审           → Claude Code (黑斯廷斯) 或 Copilot │
│  ├─ 方法论沉淀         → Claude Code (泰戈尔)             │
│  ├─ 3D 艺术指导         → Claude Code (达芬奇)             │
│  │                                                           │
│  └─ 大型代码项目        → Copilot (Opus)                   │
│     ├─ PIO 项目        → Copilot                          │
│     ├─ Python 数学     → Copilot                          │
│     └─ Blender API     → Copilot + 达芬奇协作              │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

---

## Obsidian 共享状态层

### 目录结构

```
E:/KiroVault/core/
├── tasks/                      ← 任务协作区
│   ├── queue.md               ← 待处理队列
│   ├── claude_work.md         ← Claude 正在处理
│   ├── copilot_work.md        ← Copilot 正在处理
│   ├── handoff.md             ← 交接记录
│   └── done.md                ← 已完成
│
├── context/                    ← 共享上下文
│   ├── project_state.md       ← 项目当前状态
│   ├── decisions.md           ← 重要决策记录
│   └── snippets/              ← 代码片段库
│
└── sync/                       ← 同步信号
    ├── claude_signal.md       ← Claude 状态标记
    └── copilot_signal.md      ← Copilot 状态标记
```

### 任务队列格式

```markdown
# 任务队列 _{最后更新：YYYY-MM-DD HH:MM}_

## 🔴 紧急

| ID | 任务描述 | 分配给 | 截止时间 | 状态 |
|----|----------|--------|----------|------|
| 001 | ... | Claude/Copilot | ... | 待处理 |

## 🟡 进行中

| ID | 任务 | 执行者 | 进度 | 阻塞 |
|----|------|--------|------|------|
| 001 | ... | Claude (TARS) | 67% | 无 |

## 🟢 等待交接

| ID | 从 | 到 | 任务 | 交接内容 |
|----|---|---|------|----------|
| 002 | Claude | Copilot | ... | 需求文档 |
```

---

## 同步 vs 异步模式

### 异步模式（推荐）

```
时间轴：
T0: Claude 分析需求 → 写入 task/queue.md
T1: Claude 执行文件操作 → 更新 progress
T2: Claude 写入 handoff.md → Copilot 读取
T3: Copilot 执行代码生成 → 写入结果
T4: Claude 审查代码 → 完成
```

**优点：**
- 不需要同时在线
- 各自发挥优势
- 有完整审计记录

### 同步模式

```
需要：
1. 共享屏幕/终端
2. 实时通讯渠道
3. 任务锁定机制

流程：
Claude: "Copilot，现在需要生成 Blender 导出脚本"
Copilot: "收到，3 分钟后交付"
[等待]
Copilot: "完成，路径：xxx"
Claude: "审查通过，任务完成"
```

---

## 交接协议

### Claude → Copilot

```markdown
## 交接单 #{编号}

**任务**: [简述]

**需求分析** (达芬奇/黑斯廷斯完成):
- 艺术/架构要求: ...
- 技术约束: ...

**输入材料**:
- [ ] 文件路径: ...
- [ ] 参考文档: ...

**预期输出**:
- [ ] 代码文件: ...
- [ ] 测试: ...

**验收标准**:
1. ...
2. ...

---
*Copilot 确认接收后，将此段改为 [x] 已接收*
```

### Copilot → Claude

```markdown
## 交付单 #{编号}

**代码位置**: `path/to/file`

**实现说明**:
```python
# 核心逻辑简述
```

**已知问题**:
- [ ] 问题 1
- [ ] 问题 2

**测试状态**:
- [ ] 单元测试：通过/失败
- [ ] 集成测试：通过/失败

---
*Claude (明日香) 审查意见:*
```

---

## 实用脚本

### 任务分配命令 (伪代码)

```bash
# 分配任务给 Copilot
claude assign --to copilot --task "编写 Blender 导出脚本" --priority high

# 检查 Copilot 进度
claude check copilot_status

# 获取 Copilot 完成的代码
claude fetch copilot_done
```

### 自动同步 (Python 脚本)

```python
# sync_monitor.py
# 监控任务队列，自动触发 Copilot

import time
from pathlib import Path

HANDBOFF_FILE = "E:/KiroVault/core/tasks/handoff.md"

def check_handoff_queue():
    content = Path(HANDBOFF_FILE).read_text()
    if "[待 Copilot 处理]" in content:
        # 触发 Copilot
        trigger_copilot()
```

---

## 最佳实践

### ✅ 推荐

1. **用 Obsidian 作共享状态** — 稳定、可追溯、人类可读
2. **明确交接格式** — 减少误解
3. **异步优先** — 不要求同时在线
4. **保留审查环节** — Claude (明日香) 审查 Copilot 产出

### ❌ 避免

1. ~~让 Claude 写大型复杂代码~~ → 交给 Copilot
2. ~~让 Copilot 整理笔记/文件~~ → 效率低
3. ~~口头交接~~ → 必须书面记录
4. ~~同时修改同一文件~~ → 用锁定机制

---

*独行者速，众行者远。协作，让 AI 更强大。*
