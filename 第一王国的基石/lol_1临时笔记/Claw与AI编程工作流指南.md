# Claw / OpenClaw 与 AI+ 编程工作流完整指南

> 从工具认知到方法论, 构建你的 AI 增强型开发体系

---

## 一、什么是 Claw / OpenClaw?

### 1.1 一句话定义

```
Claw (OpenClaw) = 开源版 "Claude Code"
  → 终端里运行的 AI 编程代理
  → 能读写文件、跑命令、搜代码、管理 Git
  → 核心区别: 开源 + 模型无关 (不绑定 Claude)
```

### 1.2 名字由来

```
Claude → Claw (爪子)
  → 社区对 Claude Code 的开源致敬
  → "Open" 前缀 = 开源精神 (类似 OpenAI 最初的理念)
```

### 1.3 它能做什么?

```
┌─────────────────────────────────────────────┐
│              Claw / OpenClaw                │
│                                             │
│  你在终端里用自然语言下指令:                   │
│  > "帮我在 src/main.cpp 里加一个WiFi重连逻辑"  │
│                                             │
│  Claw 自动:                                  │
│  1. 读取 src/main.cpp 理解现有代码             │
│  2. 搜索项目里的 WiFi 相关文件                 │
│  3. 写出新代码并直接编辑文件                   │
│  4. 跑编译命令验证是否通过                     │
│  5. 如果报错 → 自动读错误 → 自动修复           │
│  6. 生成 git commit                          │
└─────────────────────────────────────────────┘
```

---

## 二、Claude Code vs OpenClaw — 为什么两个都需要?

### 2.1 Claude Code 是什么?

```
Claude Code = Anthropic 官方出品的终端 AI 编程代理
  → 2025 年发布
  → 只能用 Claude 模型 (Sonnet / Opus)
  → 商业产品, 按 API token 计费
  → 深度集成 Anthropic 的安全机制
```

### 2.2 核心对比

| 维度 | Claude Code | OpenClaw |
|------|-------------|----------|
| **开发者** | Anthropic 官方 | 开源社区 |
| **模型** | 仅 Claude | 任意 LLM (Claude, GPT, Gemini, Llama, DeepSeek, 本地模型…) |
| **费用** | API 按量付费 (Claude Sonnet ~$3/M input) | 取决于你用的模型; 本地模型 = 免费 |
| **代码** | 闭源 | 开源 (可审计、可修改) |
| **隐私** | 数据发到 Anthropic 服务器 | 可完全本地运行 (用 Ollama + 本地模型) |
| **定制性** | 有限 (官方配置项) | 完全可定制 (加 tools, 改 prompt, 写插件) |
| **稳定性** | 高 (商业级) | 社区维护, 取决于版本 |
| **模型质量** | Claude 编程能力一流 | 取决于你选的模型 |
| **安全护栏** | Anthropic 内置 | 需要自己配置 |

### 2.3 为什么有了 Claude Code, 还需要 OpenClaw?

```
原因 1: 模型自由 🔓
  → Claude Code 绑定 Claude → 如果 Anthropic 涨价/限流/宕机?
  → OpenClaw 可以随时切换: 今天用 Claude, 明天用 GPT-5, 后天用本地 Llama
  → 不把鸡蛋放一个篮子里

原因 2: 成本控制 💰
  → Claude Code 高频使用 → 每月几十到上百美元 API 费
  → OpenClaw + 本地模型 (如 DeepSeek/Qwen 通过 Ollama) → 电费而已
  → 或者用 OpenClaw + 便宜的 API (DeepSeek API 极便宜)

原因 3: 隐私 / 离线 🔒
  → 公司代码不能上传到 Anthropic 服务器?
  → OpenClaw + 本地 Ollama → 数据不出你的电脑
  → 飞机上没网? 本地模型照样跑

原因 4: 可定制性 🛠️
  → 想加一个 "自动烧录 ESP32" 的工具? Claude Code 做不到
  → OpenClaw 开源 → 自己写一个 tool → 注册进去 → 搞定
  → 想改 system prompt? 想加项目专属规则? 全部可以

原因 5: 学习与理解 🧠
  → Claude Code 是黑盒 → 你不知道它内部怎么决策
  → OpenClaw 源码可读 → 你可以学习 "AI Agent 是怎么构建的"
  → 对于想理解 AI 工程的你 → 这是活教材

原因 6: 社区生态 🌐
  → 开源 = 社区贡献插件 / 工具 / prompt 模板
  → 有人写了 PlatformIO 集成? 直接装
  → 有人写了 MAVLink 解析工具? 直接用
```

### 2.4 什么时候用哪个?

```
用 Claude Code 的场景:
  ✅ 复杂大项目 (需要最强模型能力)
  ✅ 需要最稳定的体验
  ✅ 你有 Anthropic API 预算
  ✅ 安全敏感场景 (Claude 的拒绝机制更成熟)

用 OpenClaw 的场景:
  ✅ 想省钱 (配合 DeepSeek / 本地模型)
  ✅ 公司不允许代码上云
  ✅ 离线环境
  ✅ 想深度定制 (加自定义 tools)
  ✅ 想学习 AI Agent 架构
  ✅ 想用多个模型取长补短

两个都用的策略 (推荐):
  → 重要任务 / 复杂重构 → Claude Code (最强模型)
  → 日常小改 / 快速问答 → OpenClaw + 便宜模型
  → 私密代码 → OpenClaw + 本地模型
  → 学习研究 → OpenClaw 看源码
```

---

## 三、终端型 AI 编程代理的完整生态

### 3.1 全景图

```
                    AI 编程代理生态
                         │
         ┌───────────────┼───────────────┐
         │               │               │
    终端型 (CLI)      IDE 集成型       独立 IDE
         │               │               │
  ┌──────┼──────┐   ┌────┼────┐         │
  │      │      │   │    │    │         │
Claude  Open  Aider Cline Copilot    Cursor
 Code   Claw        (VSC) (VSC/等)   Windsurf
                                     Trae
```

### 3.2 各工具定位

| 工具 | 类型 | 模型 | 特点 |
|------|------|------|------|
| **Claude Code** | 终端 CLI | Claude only | 最强 Claude 集成, 官方出品 |
| **OpenClaw** | 终端 CLI | 任意 | 开源, 模型无关, 可定制 |
| **Aider** | 终端 CLI | 任意 | 老牌开源, git 集成极好 |
| **Cline** | VS Code 扩展 | 任意 | 图形界面, 文件 diff 预览 |
| **GitHub Copilot** | IDE 扩展 | GPT/Claude | 自动补全 + Chat + Agent |
| **Cursor** | 独立 IDE | 多模型 | AI-first IDE, Composer 模式 |
| **Windsurf** | 独立 IDE | 多模型 | Cascade 流式编辑 |

### 3.3 组合建议 (你的场景)

```
你的硬件/嵌入式开发场景:
  
  主力: VS Code + GitHub Copilot (你现在就在用)
    → 日常编码自动补全 + Chat 问答
    → Agent 模式做多文件改动
  
  重活: Claude Code 或 OpenClaw (终端)
    → 大规模代码理解 / 重构
    → 自动编译+调试循环
    → 项目级别的 "帮我把这个模块从 Arduino 迁移到 ESP-IDF"
  
  知识管理: Obsidian (见下一篇笔记)
    → 笔记、计划、学习记录
    → 和 AI Agent 联动的知识库
```

---

## 四、AI+ 工作流方法论

### 4.1 核心原则: 人是导演, AI 是演员

```
❌ 错误心态: "AI 帮我写代码, 我等着就行"
✅ 正确心态: "AI 是我的超能力, 但方向由我决定"

你的角色:
  🎯 定义目标 (做什么、为什么)
  🏗️ 设计架构 (怎么分模块、接口是什么)
  🔍 审查品味 (AI 出的东西好不好、优不优雅)
  📝 记录知识 (学到的东西沉淀成笔记)

AI 的角色:
  ⚡ 快速实现 (把你的设计变成代码)
  🔎 搜索理解 (读大量代码/文档)
  🐛 调试修复 (看报错、试方案)
  📖 知识翻译 (把复杂概念翻译成你能懂的)
```

### 4.2 四步循环: Think → Plan → Execute → Review

```
┌─────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  THINK  │ ──▶ │   PLAN   │ ──▶ │ EXECUTE  │ ──▶ │  REVIEW  │
│  (你)   │     │  (你+AI) │     │   (AI)   │     │  (你)    │
│         │     │          │     │          │     │          │
│ 想清楚  │     │ 写计划   │     │ AI 执行  │     │ 审查结果 │
│ 要什么  │     │ 拆任务   │     │ 写代码   │     │ 学到什么 │
│ 为什么  │     │ 定标准   │     │ 跑测试   │     │ 记笔记  │
└─────────┘     └──────────┘     └──────────┘     └──────────┘
      ↑                                                 │
      └─────────────── 循环 ◀──────────────────────────┘
```

### 4.3 Prompt 工程: 给 AI 好的指令

```
❌ 差的 prompt:
  "帮我写个 WiFi 连接的代码"

✅ 好的 prompt:
  "在 ESP32 上用 ESP-IDF 框架写 WiFi STA 模式连接:
   - SSID 和密码从 NVS 读取
   - 断线自动重连, 退避间隔指数增长 (1s, 2s, 4s... 最大 30s)
   - 连接成功后发一个 event 通知其他任务
   - 参考项目里 wifi_setup.c 的风格
   - 不要用 Arduino, 纯 ESP-IDF API"

✅✅ 更好的 prompt (带上下文):
  "看一下 src/wifi_setup.c 和 src/app_config.h,
   理解现有的 WiFi 连接逻辑和配置结构,
   然后在此基础上增加断线自动重连功能:
   - 退避策略: 指数增长, 最大 30s
   - 重连尝试次数记录到日志
   - 不改变现有接口, 只在内部实现"
```

### 4.4 让 AI 替你做繁重的 "体力活"

```
适合交给 AI 的:                     适合自己做的:
─────────────────────────          ─────────────────────────
✅ 读 1000 行陌生代码并总结          ❌ 不要让 AI 替你设计架构
✅ 写重复性的样板代码                   (架构是你的核心判断)
✅ 写单元测试                       ❌ 不要不看就合并 AI 的代码
✅ 格式化 / 重命名 / 迁移              (审查是你的责任)
✅ 解释报错信息                     ❌ 不要让 AI 替你学习
✅ 生成文档 / 注释                     (理解过程不可跳过)
✅ 搜索 + 对比技术方案               ❌ 不要盲信 AI 的 "自信" 输出
✅ 把你的想法翻译成代码                (它会一本正经地胡说)
```

### 4.5 上下文管理: AI 工作流的关键

```
AI 的能力 ∝ 你给它的上下文质量

方法 1: 项目级指令文件
  → .cursorrules / .github/copilot-instructions.md / CLAUDE.md
  → 告诉 AI: 项目用什么框架、代码风格、命名规范
  → 例:
    "本项目是 ESP32 PlatformIO 项目
     使用 ESP-IDF 框架, 非 Arduino
     变量命名: snake_case
     文件命名: module_name.c / module_name.h
     每个模块一个 .c + .h 对
     不使用动态内存分配 (嵌入式约束)"

方法 2: 对话中喂上下文
  → "先读一下这几个文件: src/main.c, src/air_udp.c, include/app_config.h"
  → "这个项目的整体结构是: ..."
  → 越具体, AI 产出越好

方法 3: 知识库联动 (进阶)
  → 把你的 Obsidian 笔记喂给 AI (见下一篇笔记)
  → AI 读你的学习笔记 → 用你能理解的方式解释新概念
  → AI 读你的 bug 记录 → 避免重复踩坑
```

---

## 五、嵌入式开发专属 AI 工作流

### 5.1 你的技术栈 + AI 工具链

```
┌─ 硬件 ─────────────────────────────────────┐
│  ESP32, ESP8285, STM32                      │
│  SX1280/SX1276 (LoRa), PA/LNA              │
└─────────────────────────────────────────────┘
         ↕
┌─ 框架 ─────────────────────────────────────┐
│  Arduino, ESP-IDF, PlatformIO              │
│  CRSF, MAVLink, UART, SPI                 │
└─────────────────────────────────────────────┘
         ↕
┌─ AI 工具链 ────────────────────────────────┐
│  VS Code + Copilot Agent  ← 日常编码       │
│  Claude Code / OpenClaw   ← 重活/终端      │
│  Obsidian + AI            ← 知识管理       │
│  浏览器 + Claude/ChatGPT  ← 深度问答       │
└─────────────────────────────────────────────┘
```

### 5.2 嵌入式场景的 AI 注意事项

```
⚠️ AI 对嵌入式的常见错误:
  1. 用 malloc/new → 嵌入式不建议动态内存!
  2. 用 std::string → ESP8266 上 RAM 不够!
  3. 忽略 ISR 规则 → ISR 里不能用 Serial.print!
  4. 忽略时序 → DMA/中断/轮询的选择不能随便
  5. x86 思维 → 以为内存无限, CPU 够快

✅ 应对方法:
  → 在项目指令文件里写清约束
  → 每次 prompt 提醒: "这是 ESP8285, RAM 只有 80KB"
  → AI 生成代码后 → 先审查资源使用 → 再测试
  → 让 AI 解释 "为什么这样写" → 检验它是否理解嵌入式约束
```

### 5.3 典型工作场景示例

```
场景: 给 ESP32 透传模块加一个新的通信模式

Step 1 — Think (你):
  "我要加一个 ESP-NOW 模式, 点对点低延迟"
  "它需要和现有的 TCP/UDP/BLE/SPP 四个模式并列"
  "用同样的 buf_rules 数据流架构"

Step 2 — Plan (你+AI):
  问 AI: "读一下 src/air_tcp.cpp 和 src/modules_run.cpp,
         告诉我现有模块是怎么注册和调度的,
         加一个新模式需要改哪些文件"
  
  AI 回答 → 你批判性地审查 → 形成计划

Step 3 — Execute (AI):
  "按这个计划, 创建 src/air_espnow.cpp 和 src/air_espnow.h,
   参考 air_udp.cpp 的结构, 实现 ESP-NOW 通信模式,
   并在 modules_run.cpp 里注册新模式"

Step 4 — Review (你):
  编译 → 报错 → 喂给 AI 修复 → 再编译
  烧录到板子 → 测试 → 发现问题 → 让 AI 调试
  最终工作了 → 写笔记记录学到的知识
```

---

## 六、工具安装速查

### 6.1 Claude Code

```powershell
# 需要 Node.js 18+
npm install -g @anthropic-ai/claude-code

# 设置 API Key
set ANTHROPIC_API_KEY=sk-ant-xxxxx

# 在项目目录里启动
cd your-project
claude

# 开始对话
> 读一下这个项目的结构, 告诉我它是做什么的
```

### 6.2 OpenClaw (开源替代)

```powershell
# 具体安装方式取决于项目最新版本, 大致流程:
# 1. 克隆仓库
git clone https://github.com/openclaw/openclaw.git

# 2. 安装依赖
cd openclaw
pip install -e .   # 或 npm install

# 3. 配置模型 (可用多种后端)
# config.yaml:
#   model: anthropic/claude-sonnet   ← 用 Claude
#   model: openai/gpt-4o            ← 用 GPT  
#   model: ollama/deepseek-coder    ← 用本地模型 (免费!)

# 4. 启动
claw   # 或 openclaw
```

### 6.3 Ollama (本地模型, 配合 OpenClaw)

```powershell
# 安装 Ollama (本地 LLM 运行器)
# https://ollama.com 下载安装

# 拉取编程模型
ollama pull deepseek-coder-v2:16b    # 16B 参数, 需 12GB+ 显存
ollama pull qwen2.5-coder:7b         # 7B 参数, 需 6GB+ 显存
ollama pull codellama:13b             # 13B, Meta 出品

# Ollama 跑起来后, OpenClaw 配置指向 localhost:11434
```

---

## 七、总结: 你的 AI+ 工作流全景

```
┌─────────────────────────────────────────────────────────┐
│                    你的 AI+ 工作流                       │
│                                                         │
│  ┌─────────┐  ┌───────────┐  ┌──────────┐  ┌────────┐ │
│  │ Obsidian │  │  VS Code  │  │ Terminal │  │ GitHub │ │
│  │ (思考)   │  │  (编码)   │  │  (重活)  │  │ (协作) │ │
│  │         │  │           │  │          │  │        │ │
│  │ 笔记    │  │ Copilot   │  │ Claude   │  │ Issues │ │
│  │ 计划    │  │ Agent     │  │ Code /   │  │ PR     │ │
│  │ 知识库  │  │ Cline     │  │ OpenClaw │  │ CI/CD  │ │
│  └────┬────┘  └─────┬─────┘  └────┬─────┘  └───┬────┘ │
│       │             │             │             │      │
│       └─────────────┴──────┬──────┴─────────────┘      │
│                            │                            │
│                     ┌──────┴──────┐                     │
│                     │   你 (导演)  │                     │
│                     │  方向 + 品味  │                     │
│                     │  审查 + 学习  │                     │
│                     └─────────────┘                     │
└─────────────────────────────────────────────────────────┘
```

---
