# Obsidian CLI 与外部操作

> Obsidian 没有官方 CLI — 但这反而是优势

---

## 核心认知

```
Obsidian Vault = 普通文件夹 + .md 文件
→ 任何工具都能操作: Claude Code, Python, PowerShell...
→ 不需要 CLI — 文件操作就是 "CLI"
```

## Claude Code 直接操作示例

```bash
# 读取笔记
claude> 读 D:\ObsidianVault\Knowledge\PID控制.md

# 创建新笔记
claude> 在 D:\ObsidianVault\Knowledge\ 创建 ESP-NOW.md, 内容是...

# 建立双向链接 (就是在文本里写 [[]])
claude> 在 PID控制.md 末尾加上 "相关: [[数学直觉方法论]]"

# 搜索所有笔记
claude> 在 D:\ObsidianVault\ 里搜索包含 "UART" 的所有笔记

# 整理导航
claude> /导航更新   ← 用 COMMAND CENTER 里的命令
```

## PowerShell 操作 Vault

```powershell
# 搜索所有笔记里包含某关键词
Select-String -Path "D:\ObsidianVault\**\*.md" -Pattern "PID" -Recurse

# 列出孤立笔记 (没有被其他笔记链接的)
# (需要稍复杂的脚本, 让 Claude Code 帮你写)

# 批量添加标签
# 让 Claude Code 写脚本批量处理
```

## Obsidian Local REST API 插件 (进阶)

如果你想在 Obsidian **运行时**通过程序控制:
1. Obsidian → Community Plugins → 搜 "Local REST API"
2. 安装 → 启动 → 默认端口 27123
3. Claude Code 可以通过 HTTP 请求操作:
   ```
   GET  http://localhost:27123/vault/笔记路径  ← 读取
   PUT  http://localhost:27123/vault/笔记路径  ← 写入
   POST http://localhost:27123/search          ← 搜索
   ```

## 结论

```
日常使用: 直接文件操作 = 够了 ✅
进阶需求: Local REST API 插件 = 解锁更多
不需要: 任何第三方 obsidian-cli
```

## 相关
- [[⚡ COMMAND CENTER]]
- [[AI工作流方法论]]

---

#工具 #Obsidian
