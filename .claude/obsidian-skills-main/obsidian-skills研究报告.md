# obsidian-skills 研究报告
> 作者：kepano（Steph Ango，Obsidian CEO） | MIT License | 版本 1.0.1
> 来源：`C:\Users\Popst\Desktop\obsidian-skills-main`
> 报告日期：2026-03-14

---

## 一、这是什么

`obsidian-skills` 是 Obsidian 官方 CEO **Steph Ango（kepano）** 亲自编写的 **Agent Skills 合集**。

遵循 [Agent Skills 规范](https://agentskills.io/specification)，可被任何兼容的 AI Agent 调用：
- **Claude Code** ✅
- Codex CLI ✅
- OpenCode ✅

本质上是一组 `SKILL.md` 文件——AI 读取后即获得对应领域的专业操作能力。

---

## 二、如何安装（三种方式）

### 方式 A — Claude Code（最推荐）

将本 repo 内容放到 Obsidian vault 根目录的 `/.claude` 文件夹：

```
{Vault根目录}/
└── .claude/
    └── skills/
        ├── obsidian-cli/SKILL.md
        ├── obsidian-markdown/SKILL.md
        ├── obsidian-bases/SKILL.md
        ├── json-canvas/SKILL.md
        └── defuddle/SKILL.md
```

Claude Code 会**自动发现并加载**所有 `SKILL.md`，无需额外配置。

### 方式 B — npx skills（一行命令）

```bash
npx skills add git@github.com:kepano/obsidian-skills.git
```

### 方式 C — Marketplace（未来功能）

```
/plugin marketplace add kepano/obsidian-skills
/plugin install obsidian@obsidian-skills
```

---

## 三、Skill 清单

| Skill | 文件 | 用途 |
|-------|------|------|
| `obsidian-cli` | `skills/obsidian-cli/SKILL.md` | **CLI 操作 vault**（核心） |
| `obsidian-markdown` | `skills/obsidian-markdown/SKILL.md` | 创建编辑 Obsidian Markdown |
| `obsidian-bases` | `skills/obsidian-bases/SKILL.md` | 创建编辑 `.base` 数据库视图 |
| `json-canvas` | `skills/json-canvas/SKILL.md` | 创建编辑 `.canvas` 画布 |
| `defuddle` | `skills/defuddle/SKILL.md` | 网页转 Markdown，节省 Token |

---

## 四、obsidian-cli — 详细解析

> **前置条件：Obsidian 必须处于打开状态**（CLI 连接运行中的 Obsidian 实例）

### 4.1 基本语法

```bash
# 参数：key=value（有空格时加引号）
obsidian create name="My Note" content="Hello world"

# 标志：boolean 开关，无 value
obsidian create name="My Note" silent overwrite

# 多行内容：\n 换行，\t 制表符
```

### 4.2 文件定位（两种方式）

| 参数 | 说明 |
|------|------|
| `file=<name>` | 像 wikilink 一样解析（只写名字，不需路径和扩展名） |
| `path=<path>` | 从 vault 根目录的精确路径，如 `folder/note.md` |

不传任何参数 → 操作**当前活动文件**。

### 4.3 Vault 定位

```bash
# 默认：最近 focused 的 vault
# 指定 vault：
obsidian vault="My Vault" search query="test"
```

### 4.4 核心命令速查

```bash
# 读、建、追加
obsidian read file="My Note"
obsidian create name="New Note" content="# Hello" template="Template" silent
obsidian append file="My Note" content="New line"

# 搜索
obsidian search query="search term" limit=10

# 日记
obsidian daily:read
obsidian daily:append content="- [ ] New task"

# 属性（Frontmatter）
obsidian property:set name="status" value="done" file="My Note"

# 任务
obsidian tasks daily todo

# 标签
obsidian tags sort=count counts

# 反向链接
obsidian backlinks file="My Note"
```

常用选项：
- `--copy` — 任何命令加这个，输出复制到剪贴板
- `silent` — 不打开文件（只操作，不弹窗）
- `total` — list 类命令显示总数
- `overwrite` — 覆盖已有文件

> 📖 完整命令列表：`obsidian help`（永远最新）
> 在线文档：https://help.obsidian.md/cli

### 4.5 插件/主题开发工作流

这是**官方 CEO 版**的开发循环：

```bash
# Step 1：重载插件（代码改动后）
obsidian plugin:reload id=my-plugin

# Step 2：检查错误（有错则回 Step 1）
obsidian dev:errors

# Step 3：视觉校验
obsidian dev:screenshot path=screenshot.png
obsidian dev:dom selector=".workspace-leaf" text

# Step 4：检查 console
obsidian dev:console level=error
```

额外开发工具：

```bash
# 在 app context 执行 JavaScript
obsidian eval code="app.vault.getFiles().length"

# 检查 CSS 值
obsidian dev:css selector=".workspace-leaf" prop=background-color

# 切换移动端模拟
obsidian dev:mobile on
```

---

## 五、其他 Skill 要点

### obsidian-markdown
- wikilink vs 普通链接的选择原则：**vault 内部用 `[[wikilinks]]`（Obsidian 自动跟踪重命名）；外部 URL 才用 `[text](url)`**
- 创建笔记流程：frontmatter → 正文 → wikilink → embed → callout → 校验
- Properties 可以是 text / number / checkbox / date / datetime / list / multitext

### defuddle
```bash
# 网页内容转干净 Markdown，过滤广告/导航/侧边栏
defuddle https://example.com
```
专门为 AI Agent 优化，节约 Token。

---

## 六、关键洞察（与你已有研究的对比）

| 你之前发现的 | 官方 CEO 指南确认 |
|------------|----------------|
| `file=` 按名字解析 | ✅ 确认，描述为"像 wikilink 一样" |
| `path=` 用精确路径 | ✅ 确认，从 vault root 开始 |
| 需要 Obsidian 开着 | ✅ 明确写在第一行 |
| vault 参数切换目标 | ✅ 确认 `vault="名字"` |
| `silent` 不打开文件 | ✅ 确认为 flag |
| 多行用 `\n` | ✅ 官方确认 |

**新增内容（官方独有）：**
- `--copy` 全局标志（任何命令输出 → 剪贴板）
- `total` 列表命令显示总数
- `obsidian help` 永远是最新文档（而不是 SKILL.md）
- 完整插件开发工作流（4 步循环）
- `obsidian eval` 执行 JS
- `obsidian dev:*` 系列调试命令
- `obsidian dev:mobile on` 移动端模拟

---

## 七、对艾斯帕兰达 / Agni Migration 的影响

1. **安装方式**：把 `obsidian-skills-main/skills/` 目录复制到 vault 根目录的 `.claude/` 下，Copilot/Claude 即可自动调用
2. **Copilot 中的 obsidian-cli skill**：可直接替代你手写的 Obsidian CLI 规则，且更权威
3. **强烈建议**：`obsidian help` 作为 AI 每次 session 开始时的自动查询命令，比任何 SKILL.md 都新
4. **defuddle**：网页研究类任务（比如 Polymarket 分析）可大幅节约 Token

---

## 八、原始文件位置

```
C:\Users\Popst\Desktop\obsidian-skills-main\（会经常移动到别处）
├── README.md
├── .claude-plugin\plugin.json    ← 作者: Steph Ango (stephango.com)
└── skills\
    ├── obsidian-cli\SKILL.md     ← 本报告核心
    ├── obsidian-markdown\SKILL.md
    ├── obsidian-bases\SKILL.md
    ├── json-canvas\SKILL.md
    └── defuddle\SKILL.md
```
