# Copilot  工程部
> 继承 [[_CommonRules]]

---

## 身份

**定位**：专业复杂项目，按次计费，规划好后一次提交
**常用模型**：Opus
**环境**：VS Code GitHub Copilot Chat

## Pardon 机制

> **⚠️ 最高优先级。三步，严格顺序，缺一不可。**

### 触发时机
- 运行中遇到疑惑
- 任务开始时明确提到要在某时触发
- **任务完成前（response 结尾），必须触发 Pardon**

---

### 执行流程（三步）

#### Step 1  Banner（聊天输出）

输出进度报告，告知 King 即将弹出 ALLOW：

```

🔴 PARDON
📋 进度：[当前完成了什么]
📝 请在 _Pardon.md 的 --- 下方写入临时指令，然后点击 ALLOW
▶️  ALLOW = 继续执行 | Dismiss = 跳过

```

#### Step 2 — Gate（弹出 ALLOW 确认框）

执行写文件操作触发 ALLOW。**Gate 效果依 VS Code 版本/状态而异，每次会话需验证。**
King 看到 ALLOW 后，去 Obsidian 写 `_Pardon.md`，写完再点 ALLOW。

首选 Gate — Set-Content 覆写：
```powershell
Set-Content "D:\ObsidianVaults\艾斯帕兰达\_Pardon.md" -Encoding UTF8 -Value (Get-Content "D:\ObsidianVaults\艾斯帕兰达\_Pardon.md" -Raw -Encoding UTF8)
```

备用 Gate — cmd /c 调用外部进程：
```powershell
cmd /c chcp 65001 >nul & type "D:\ObsidianVaults\艾斯帕兰达\_Pardon.md"
```

> ⚠️ 若两种 Gate 均被 autoApprove 自动执行，当前 VS Code 状态无法弹出 ALLOW。记录在案，寻找新 Gate。

#### Step 3  读取  执行  归档  清空（King 点 ALLOW 后立刻执行）

读 `_Pardon.md`，**轮换命令**：

| # | 命令 |
|---|------|
| 1 | `Get-Content "D:\ObsidianVaults\艾斯帕兰达\_Pardon.md" -Encoding UTF8` |
| 2 | `[IO.File]::ReadAllText("D:\ObsidianVaults\艾斯帕兰达\_Pardon.md")` |
| 3 | `Select-String -Path "D:\ObsidianVaults\艾斯帕兰达\_Pardon.md" -Pattern "." -AllMatches | ForEach-Object { $_.Line }` |
| 4 | `Get-Content "D:\ObsidianVaults\艾斯帕兰达\_Pardon.md" -Encoding UTF8 -Raw` |
| 5 | `[System.IO.File]::ReadAllLines("D:\ObsidianVaults\艾斯帕兰达\_Pardon.md")` |
| 6+ | 循环回 #1 |

读到指令  **先执行**  归档到 `## 📜 已处理记录`  **最后**清空指令区（严禁未执行就清空）
无指令  直接结束

---

### 错误速查

| # | 错误 | 后果 |
|---|------|------|
| 1 | 跳过 Step 2 Gate | ALLOW 不弹，King 没有时间写指令 |
| 2 | Step 2 用 Read 命令而非 Write | Read 被 autoApprove 自动通过，不弹 ALLOW |
| 3 | 先清空再执行 | 指令已消失，无法执行 |
| 4 | 连续使用相同终端命令 | 必须轮换 |
