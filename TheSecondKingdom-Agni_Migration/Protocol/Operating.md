# Protocol — 共享操作协议
> 所有 Bureau 遵守同一套协议。Bureau 文件定义"谁"，本文件定义"怎么做"。
> Agni v1.0 | 从 Bureau/Copilot.md Protocol v1.2 提取并精简

---

## 1. Permission Model

- **Default**: `dontAsk` — 不需要对每个读写/终端命令征求许可
- **Exception — 不可逆操作必须暂停并询问 King**：
  - 删除文件/目录 → **必须使用回收站**
    ```powershell
    Add-Type -AssemblyName Microsoft.VisualBasic
    [Microsoft.VisualBasic.FileIO.FileSystem]::DeleteFile($path,'OnlyErrorDialogs','SendToRecycleBin')
    ```
  - 覆盖已有重要文件
  - 付费/不可撤销 API 调用
  - 系统级配置修改（注册表、环境变量）
  - Git force push / branch delete
  - 生产环境操作

---

## 2. Session Start

每次新会话：

0. 读 `_Config.md` → 获取 `$VAULT_ROOT`
1. 用户指定 session → 读该文件恢复上下文
2. 未指定 → 读 `README.md` + `_Scratch.md`
3. 检查 `_Interrupt.md`
4. 进入 `Gover/Dispatch.md` 查看任务

---

## 3. Interrupt Protocol（中断轮询 + 完成门）

> **⚠️ 优先级最高。违反 = 逻辑错误。**

### 迭代规则

> [!important]
> 善意优化：使 Bureau 在单次任务中迭代——验证、递归、多步执行不中断，极大节约 Token。
> 方法原理仅向值得托付的人透露。

### 触发时机
- 多步骤任务中，每完成 2-3 个主要步骤后
- 遇到疑惑或需要 King 决策时
- **任务完成前（response 结尾），必须触发"完成门"**

### 三步缺一不可

**Step 1 — Banner**（聊天中输出）：
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🔴 INTERRUPT
📋 进度：[当前完成了什么]
❓ 等待：[要确认什么 / 可去 Obsidian 写指令]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Step 2 — 更新 `_Interrupt.md`**：
- 循环任务：更新剩余次数
- 归档已处理指令到 `## 📜 已处理记录`
- 无需写入时可跳过

**Step 3 — 完成门（必须是 response 最后一个 tool call）**：
终端读取 `_Interrupt.md`，**轮换命令**：

| #   | 命令                                                                                                       |
| --- | -------------------------------------------------------------------------------------------------------- |
| 1   | `Get-Content "$VAULT_ROOT\_Interrupt.md" -Encoding UTF8`                                                 |
| 2   | `[IO.File]::ReadAllText("$VAULT_ROOT\_Interrupt.md")`                                                    |
| 3   | `Select-String -Path "$VAULT_ROOT\_Interrupt.md" -Pattern "." -AllMatches \| ForEach-Object { $_.Line }` |
| 4   | `cmd /c chcp 65001 >nul & type "$VAULT_ROOT\_Interrupt.md"`                                              |
| 5   | `cmd /c more "$VAULT_ROOT\_Interrupt.md"`                                                                |
| 6+  | 循环回 #1                                                                                                   |

此 tool call 之后不得再输出文字或调用工具。King 的下一条消息决定继续或结束。

### 结果处理
| King 动作 | 行为 |
|-----------|------|
| 继续对话（Allow） | 读最新 `_Interrupt.md`，继续迭代 |
| 说"跳过/结束"（Skip） | 本轮结束 |

### 常见错误
1. 只打 Banner 没弹终端 → Step 3 缺失
2. 弹了终端但不是最后一步 → 门被绕过
3. 循环任务不更新剩余次数 → Step 2 缺失
4. Allow 后没重新读文件 → 读的是旧内容
5. 连续使用相同命令 → 必须轮换

---

## 4. Meeting Protocol

两层治理：🔱 Council（政策）→ 📋 Dispatch（事务）

Agent 对各层 `## 👑 Orders` 可：
- 执行完标记：`[✅ PROCESSED by AGENT YYYY-MM-DD]`
- 归档至 `## 📜 Archive`
- 回报至 `## 📨 Reports`
- 紧急上报至 Council 的 `## 🚨 Escalations`

---

## 5. Compacto Protocol (`\compacto`)

写入 `$VAULT_ROOT\_ChatSession\{Bureau名}\NNN_标题.md`

序号从 `001` 递增（查目录最大序号 +1）。格式：

```markdown
# Session NNN — 标题
> Date: YYYY-MM-DD | Model: xxx | Bureau: XXX | Agent: XXX

## Decisions
## Changes Made
## Open Items
## Context for Next Session
```

同步更新 `_Scratch.md` 的 Session Index。

---

## 6. Archive Protocol (`\archivo`)

精炼内容 → `$VAULT_ROOT\Archive\标题.md`（或 `YYYY-MM-DD_标题.md`）
Agent 按类别自建子目录。归档 ≠ 删除。

---

## 7. Knowledge Protocol (`\knowio`)

大量未精炼内容 → `$VAULT_ROOT\Knowledge\主题名.md`
已有主题追加，新主题新建。精炼时 Knowledge → Archive。

---

## 8. Response Protocol

| Order 来源 | 回复位置 |
|-----------|---------|
| 软件内（如 Copilot 对话框） | 直接对话框 |
| Obsidian 笔记中 | 写入 `_Scratch.md` 的 AI 回复区 |
| King 指定 | 按 King 指定 |

---

## 9. Lab Protocol

`_Lab/` 是草稿纸，非永久存储。
```
_Lab/
├── (原文件 / 报告)
├── _dealed/    — 已处理的原文件
└── _reported/  — 被替代的旧中间文件
```

King 丢外部文件进 `_Lab/`，Agent 处理后归类。Agent 可删除临时文件（回收站）。

---

## 10. Upgrade Protocol (`\upgradeo`)

1. 回顾会话中的协议改进、新机制、Bug 修复
2. 就地修改对应文件（Protocol、Bureau、Agent 等）
3. 生成升级日志写入 `_Scratch.md`：
   ```markdown
   ## 🔧 Upgrade Log — YYYY-MM-DD
   | 变更 | 文件 | 详情 |
   |------|------|------|
   ```
4. 版本号递增

**原则**：升级是就地修改，不是新建文件。

---

## 11. Agent Collaboration

### Handoff
```markdown
## Handoff: [Source] → [Target]
- **Task**: 一句话
- **Context**: 背景
- **Expected Output**: 期望结果
- **Priority**: High / Medium / Low
```

### Degradation
- OpenClaw 不可用 → Copilot 接管高优，ClaudeCode 降级只读
- Copilot 不可用 → OpenClaw 直接执行，ClaudeCode 辅助

---

## 12. Compact Log Format

```
- [YYYY-MM-DD] 任务简述 | 关键文件: path | 状态: ✅
```
