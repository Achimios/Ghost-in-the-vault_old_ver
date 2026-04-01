# 🧩 自定义 Commands

> 快速触发特定 AI 行为

---

## 命令列表

| 命令 | 作用 | 示例 |
|------|------|------|
| `/scan` | 扫描 Vault 问题 | `/scan` 或 "扫描 Vault" |
| `/fix` | 执行修复 | `/fix` 确认后执行 |
| `/new-agent` | 创建新人格 | `/new-agent 侦探人格` |
| `/sync-links` | 同步所有链接 | `/sync-links` |
| `/evolve` | 触发完整进化循环 | `/evolve` |
| `/report` | 生成任务报告 | `/report` |

---

## 命令实现

### `/scan` — 扫描 Vault

```markdown
触发：用户说"扫描"或"/scan"

执行：
1. 用 Glob/Bash 扫描所有.md 文件
2. 检查索引完整性
3. 检查链接有效性
4. 生成报告到 core/扫描报告_{日期}.md
```

### `/fix` — 执行修复

```markdown
触发：用户说"修复"或"/fix"

前置：需要先有扫描报告

执行：
1. 读取扫描报告
2. 列出待修复项
3. 用户确认
4. 逐项修复
5. 更新索引
```

### `/new-agent` — 创建新人格

```markdown
触发：用户说"新人格"或"/new-agent {名称}"

执行：
1. 询问人格职责和特征
2. 创建 agents/{名称}.md
3. 更新 agents/index.md
4. 更新 HOME.md
5. 记录到 MemoryRef
```

### `/sync-links` — 同步链接

```markdown
触发：用户说"同步链接"或"/sync-links"

执行：
1. 扫描所有目录
2. 检查每个 index.md
3. 补充缺失的链接
4. 删除孤立链接
5. 生成同步报告
```

### `/evolve` — 进化循环

```markdown
触发：用户说"进化"或"/evolve"

执行：
1. 扫描 Vault
2. 分析问题
3. 生成进化计划
4. 用户确认
5. 执行计划
6. 更新进化日志
```

---

## 使用方式

```bash
# 直接对话
"Kiro，扫描 Vault"
"帮我修复断链"
"创建一个侦探人格"

# 或用斜杠命令
/scan
/fix
/new-agent 侦探
/sync-links
/evolve
```

---

← [[HOME]] | [[core/有机体系统]]
