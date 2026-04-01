# Nano 编辑器快捷键说明

> 你正在 Ubuntu 终端里的 `nano` 文本编辑器中

---

## 快捷键速查

| 按键 | 含义 | 用途 |
|------|------|------|
| `^G` = Ctrl+G | Help | 显示帮助 |
| `^O` = Ctrl+O | Write Out | 保存文件（会问确认文件名） |
| `^X` = Ctrl+X | Exit | **退出 nano**（会问要不要保存） |
| `^W` = Ctrl+W | Where Is | 搜索 |
| `^\` = Ctrl+\ | Replace | 替换 |
| `^K` = Ctrl+K | Cut | 剪切当前整行 |
| `^U` = Ctrl+U | Paste | 粘贴 |
| `M-A` = Alt+A | Set Mark | 开始选中（类似鼠标按下） |
| `M-6` = Alt+6 | Copy | 复制选中内容 |
| `M-U` = Alt+U | Undo | 撤销 |
| `M-E` = Alt+E | Redo | 重做 |
| `^/` = Ctrl+/ | Go To Line | 跳到指定行号 |
| `^C` = Ctrl+C | Location | 显示当前光标位置（行号/列号） |

> `^` = Ctrl键，`M-` = Alt键（或 ESC + 字母）

---

## 你要做的：替换整个配置文件内容

nano 里没有 Ctrl+A 全选，方法如下：

### 方法 A（推荐）：直接退出 nano，用命令行写文件

1. 先**退出 nano 不保存**：
   ```
   Ctrl+X  →  nano 问 "Save modified buffer?" →  按 N
   ```

2. 回到命令行，用 `cat` 命令一次性写入整个配置：
   ```bash
   cat > ~/.openclaw/config.json << 'ENDOFCONFIG'
   {
     ...把阿里给的配置内容粘贴在这里...
   }
   ENDOFCONFIG
   ```
   - 粘贴完配置内容，新起一行只写 `ENDOFCONFIG`，回车
   - 文件就写好了

3. 验证写入成功：
   ```bash
   cat ~/.openclaw/config.json
   ```

### 方法 B：在 nano 里全选替换

1. `Ctrl+Home` → 跳到文件开头  
2. `Alt+A` → 开始标记  
3. `Ctrl+End` → 选到文件结尾  
4. `Ctrl+K` → 剪切（删除）所有内容  
5. `Ctrl+U` → 粘贴新内容（从系统剪贴板粘到 nano 不直接支持，需要右键粘贴）

---

## 当前状态

你现在在 nano 里。**操作建议**：

1. `Ctrl+X` → `N` → 退出 nano 不保存
2. 把阿里给的完整 JSON 复制到 `_Pardon.md` 告诉我
3. 我来帮你确认格式，再告诉你 cat 命令怎么写

---

## ⚠️ 注意：你粘贴的 JSON 不完整

你复制的内容开头是：
```json
{
  "wizard"    "lastRunAt": ...
```

这个格式有点奇怪，正常的 JSON 应该是：
```json
{
  "wizard": {
    "lastRunAt": ...
```

**先把完整的阿里给的配置文件内容复制给我看看，确认格式正确再写入。**
