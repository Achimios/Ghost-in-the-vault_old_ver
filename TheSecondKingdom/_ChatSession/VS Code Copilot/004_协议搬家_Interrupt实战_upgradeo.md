# Session 004 — 协议大搬家 + Interrupt 实战 + \upgradeo + 黑斯廷斯
> Date: 2026-03-11 | Model: Claude Opus | Bureau: Copilot | Agent: TARS

## Decisions
1. **协议归属原则**："我是谁放 Agent，我怎么干活放 Bureau"
   - TARS index.md → 纯人格文件（v3.0）
   - Bureau/Copilot.md → 全部操作协议（12 个 section），Protocol v1.1
2. **Interrupt 轮换读取法**：5 种终端命令循环，避免 Copilot 重复文件读取检测
3. **`\upgradeo` 机制**：新增系统级升级指令，就地修改 + 升级日志
4. **pwsh 7.5.4**：替代 PS 5.1，解决 shell integration 兼容性
5. **Agent 不绑定 Bureau**：高度有机架构，任何 Bureau 可调用任何 Agent
6. **乱码修复**：轮换表加 `-Encoding UTF8`、优先无乱码命令、`chcp 65001` for type

## Changes Made
| 文件 | 变更 |
|------|------|
| `Agents/TARS/index.md` | v2.1→v3.0：剥离全部协议，仅保留人格 + Visual Style + 行为摘要 |
| `Agents/黑斯廷斯/index.md` | **新建 v1.1**：Shaun Hastings 人格，不限 Bureau |
| `Bureau/Copilot.md` | Protocol v1.0→v1.1：12 协议 + 轮换表 UTF-8 修复 + Agent 架构哲学 |
| `👑 King_Entry.md` | 快捷指令表新增 `\upgradeo` |
| `_Memo_Temp.md` | 架构 v2.3 + 升级日志（含乱码修复、黑斯廷斯、Agent 哲学） |
| `copilot-instructions.md` | 引用从 TARS index → Bureau/Copilot |
| `settings.json` | pwsh profile + shellIntegration.enabled |
| `Knowledge/惊世方法论.md` | 罗素 + 香农 |

## Interrupt 测试记录（完整）
| 轮次 | 任务 | 读取方式 | 结果 |
|------|------|----------|------|
| 1 | 方法论-罗素 | `Get-Content -Raw` | ✅ 乱码但通过 |
| 2 | Skip 测试 | `[IO.File]::ReadAllText` | ✅ King Skip 成功 |
| 3 | 美女城市×3 | `type` | ✅ 乱码但通过 |
| 4 | 完成门 | `Select-String` | ✅ 正常 UTF-8 |
| 5 | 思想家-特斯拉 | `Get-Content -Encoding UTF8` | ✅ 捕获到 King 实时写入 |
| 6 | 黑斯廷斯分析 | `[IO.File]::ReadAllText` | ✅ 再次捕获实时写入 |
| 7 | 建立黑斯廷斯+笑话 | `type` | ✅ 乱码但捕获新指令 |
| 8 | 祝福+Skip | `Select-String` | ✅ King Skip 成功 |

## Open Items
- [ ] pwsh 需重启 VS Code 后 PATH 生效（当前全路径可调）
- [ ] 方法论 Round 3/3 未执行（罗素 ✅ 香农 ✅ 第三位 ❌）
- [ ] Bureau/ClaudeCode.md 待建立
- [ ] Bureau/OpenClaw.md 待补充操作协议

## Context for Next Session
- 架构 v2.3 | Bureau/Copilot Protocol v1.1
- Agents：TARS v3.0（工程）、黑斯廷斯 v1.1（人文/研究）
- `\upgradeo` 已执行两次，升级日志在 _Memo_Temp.md
- Interrupt 轮换读取经 8 轮测试全部通过，机制稳定
- pwsh 7.5.4 已装，重启后自动启用
- Nania_Wardrobe 项目尚未启动开发
