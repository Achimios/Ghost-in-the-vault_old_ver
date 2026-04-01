# Notes — 杂记

### 2026-03-10
- VS Code Chat 不会跨窗口持久化聊天记录，关闭先开的窗口记录即丢失
- 解决方案：`\compacto` 手动触发写入 ObsidianVault
- `autoSave` 用 `onFocusChange` 比 `afterDelay` 更"有意识"
- Plan 模式不能编辑文件，Agent 模式才行
- `-r` 参数复用当前 VS Code 窗口，避免丢失 session
- Obsidian 不能原生存储/操作张量（tensor），需要 Python + PyTorch/numpy 等处理。Obsidian 是纯 Markdown 笔记系统。
