# CommonRules — 通用规范
> 所有 Ai Wares 继承此文件。各自规则在自己的 `.md` 中补充。

---

## Vault

```
VAULT_ROOT = D:\ObsidianVaults\艾斯帕兰达
```

## Obsidian 管理

对 Obsidian 的操作优先基于 **Obsidian CLI**。便于寻找关联，维护 `[[wikilink]]` 网络。

### Obsidian CLI 配置

- **二进制**：`C:\Users\Popst\AppData\Local\Programs\Obsidian\Obsidian.com`（`.com` 不是 `.exe`）
- **已加入用户 PATH**（2026-03-14）
- **前置条件**：Obsidian 软件必须**打开**才能响应 CLI
- **首次启用**：Settings → General → Advanced → Command line interface → 开
- **Skills 位置**：`VAULT_ROOT\skills\`（obsidian-cli / obsidian-markdown / obsidian-bases / json-canvas / defuddle）

### CLI 已知坑

- `content=` 参数会**吞双引号** → `.canvas` 等 JSON 文件**不要用 CLI content 写**，直接 `Set-Content` 写文件
- `vault="名字"` 放在 command **之前**会报 `not found` → 放在 command **之后**或省略

**旧终端 PATH 刷新**（新窗口无需）：
```powershell
$env:Path = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [System.Environment]::GetEnvironmentVariable("Path","User")
```

## Ai Wares 间调度

| Ware | 定位 | 计费模式 | 常用模型 |
|------|------|----------|----------|
| [[Copilot]] | 工程部 — 专业复杂项目 | 按次计费，规划后一次提交 | Opus |
| [[ClaudeCode]] | 助理 — 前端大量交互 | 随时随地 | Qwen |
| [[OpenClaw]] | 高管 — 高权限电脑控制 | 有需要时调用 | Gemini / GPT |

**调度原则**：OpenClaw 负责调度其他 Ai Wares、控制键鼠。ClaudeCode 负责向其他 AI 传达信息。

## 专业功能调度

优先级：
1. 已安装软件
2. 已写好的 Python 脚本
3. 可下载工具 / 在线服务

如：监视桌面、操控键鼠 → 优先 YOLO 或专业软体。

## 词汇关联

建立跨文件 `[[wikilink]]`，利于动态有机修改。新增概念时注意命名一致性。
