# CLI-Anything 研究报告
> 项目：[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | 12,400+ stars | MIT | Python
> 来源：香港大学 Data Intelligence Lab
> 报告日期：2026-03-14

---

## 一句话

**一条命令，让 AI Agent 自动为任何有源码的软件生成完整 CLI 接口。**

```
/cli-anything ./gimp
```

7 阶段全自动流水线：分析 → 设计 → 实现 → 测试计划 → 写测试 → 文档 → 发布

---

## 为什么 CLI？

- LLM 天然理解文本命令，不需要截图/像素定位
- `--help` 自描述，Agent 自动发现能力
- `--json` 结构化输出，Agent 直接消费
- 比 GUI 自动化（RPA）**稳定 100 倍**——不依赖分辨率、不怕窗口遮挡

---

## 已覆盖软件（11 个, 1508 测试全通过）

| 软件 | 领域 | CLI 命令 | 后端 | 测试数 |
|------|------|----------|------|--------|
| GIMP | 图像编辑 | `cli-anything-gimp` | Pillow + GEGL/Script-Fu | 107 |
| Blender | 3D 建模渲染 | `cli-anything-blender` | bpy | 208 |
| Inkscape | 矢量图形 | `cli-anything-inkscape` | SVG/XML | 202 |
| Audacity | 音频制作 | `cli-anything-audacity` | wave + sox | 161 |
| LibreOffice | 办公套件 | `cli-anything-libreoffice` | ODF + headless LO | 158 |
| OBS Studio | 直播录制 | `cli-anything-obs-studio` | obs-websocket | 153 |
| Kdenlive | 视频编辑 | `cli-anything-kdenlive` | MLT XML + melt | 155 |
| Shotcut | 视频编辑 | `cli-anything-shotcut` | MLT XML + melt | 154 |
| Zoom | 视频会议 | `cli-anything-zoom` | REST API | 22 |
| Draw.io | 图表绘制 | `cli-anything-drawio` | mxGraph XML | 138 |
| AnyGen | AI 内容生成 | `cli-anything-anygen` | REST API | 50 |

---

## 安装方式

### Claude Code（主要平台）

```bash
# Step 1: 添加 Marketplace
/plugin marketplace add HKUDS/CLI-Anything

# Step 2: 安装插件
/plugin install cli-anything

# Step 3: 为任何软件生成 CLI
/cli-anything ./gimp
```

> Windows 注意：Claude Code 通过 `bash` 运行命令。需安装 Git for Windows（含 bash + cygpath）或使用 WSL。

### 使用已生成的 CLI

```bash
cd gimp/agent-harness && pip install -e .
cli-anything-gimp --help
cli-anything-gimp --json project new --width 1920 --height 1080
cli-anything-gimp   # 进入 REPL 交互模式
```

---

## 插件命令

| 命令 | 用途 |
|------|------|
| `/cli-anything <路径>` | 完整 7 阶段构建 |
| `/cli-anything:refine <路径> [focus]` | 扩展已有覆盖范围 |
| `/cli-anything:test <路径>` | 运行测试 |
| `/cli-anything:validate <路径>` | 验证标准合规性 |

---

## 核心设计

- **真实软件集成**：生成合法项目文件（ODF/MLT/SVG），调用**真实后端**渲染，不是玩具替代品
- **双模式**：REPL 交互 + 子命令脚本，统一 `repl_skin.py` 界面
- **Agent-Native**：全局 `--json` flag，`--help` 自动发现，`which` 命令定位
- **零配置安装**：`pip install -e .` → 直接上 PATH

---

## 对我们的价值

| 场景 | 收益 |
|------|------|
| **OpenClaw 控键鼠** | 替代 RPA，CLI 比截图方案稳定 |
| **自写 Python 工具** | 一键生成 CLI，Agent 可调用 |
| **Blender/GIMP 创作** | Agent 直接操作，不需打开 GUI |
| **Obsidian** | 已有官方 CLI，不需要 cli-anything |

**结论：等 ClaudeCode + OpenClaw 就绪后，这是必装 plugin。现阶段 star 收藏。**

---

## 局限性

- 需要强模型（Opus 4.6 / Sonnet 4.6 / GPT-5.4）才能可靠生成
- 需要源码（编译后的二进制质量下降）
- 单次 `/cli-anything` 可能不完整，需 `/refine` 迭代

---

## Roadmap

- 更多软件类别（CAD、DAW、IDE、EDA、科学工具）
- Agent 任务完成率基准测试
- 社区贡献 CLI harness
- 为闭源软件 + Web API 打包支持
- 生成 `SKILL.md` 配套 Agent 调度
