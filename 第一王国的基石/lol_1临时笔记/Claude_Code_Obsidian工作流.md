# Claude Code + Obsidian 工作流

> 基于 Greg Isenberg × Internet Vin 的访谈核心观点
> 用 AI Agent 做执行, 用 Obsidian 做思考 — 构建个人知识飞轮

---

## 一、访谈核心主张

### 1.1 一句话总结

```
"你的笔记就是你的软件。
 Obsidian 是你的大脑, Claude Code 是你的双手。
 先想清楚, 写成 markdown, 然后让 AI 去执行。"
```

### 1.2 为什么是 Obsidian + Claude Code?

```
Obsidian 的特殊性:
  → 纯本地 markdown 文件 (不是云端数据库!)
  → 意味着 AI Agent 可以直接读写你的笔记!
  → Claude Code 可以: cd ~/ObsidianVault && 读/写/搜索所有 .md
  → 你的笔记不再是 "死" 的文字 → 变成 AI 可操作的 "活" 知识库

对比其他笔记工具:
  Notion     → 数据在云端, API 受限, AI 不能直接 cd 进去
  OneNote    → 私有格式, AI 读不了
  Obsidian   → 纯 .md 文件夹, 任何工具都能读写 ✅
```

### 1.3 Vin 的核心认知

```
认知 1: "Markdown 是人类和 AI 的通用语言"
  → 你写 markdown, AI 也写 markdown
  → 你的计划、笔记、规格 → 都是 .md
  → AI 的输出、报告、代码说明 → 也是 .md
  → Obsidian 变成了人机协作的交汇点

认知 2: "在你让 AI 写一行代码之前, 先写完 PRD"
  → PRD = Product Requirements Document (产品需求文档)
  → 用 Obsidian 写清楚: 做什么、为什么、怎么做、接口规范
  → 然后把 PRD.md 喂给 Claude Code → 它按规格执行
  → 比直接说 "帮我写个xxx" 好 100 倍

认知 3: "第二大脑不是存档柜, 是启动盘"
  → 笔记不只是 "记录过去"
  → 笔记是 "启动未来行动" 的弹药
  → 每条笔记都应该能被未来的你 (或你的 AI) 利用
```

---

## 二、完整工作流: 从想法到产品

### 2.1 五阶段循环

```
┌────────────┐
│  1. CAPTURE │  ← 随时捕捉想法/问题/灵感
│   (捕捉)    │     Obsidian Daily Note / Inbox
└──────┬─────┘
       ▼
┌────────────┐
│  2. THINK   │  ← 深度思考, 写成结构化笔记
│   (思考)    │     Obsidian 永久笔记 / MOC
└──────┬─────┘
       ▼
┌────────────┐
│  3. PLAN    │  ← 写 PRD / 技术方案 / Task List
│   (计划)    │     Obsidian 项目笔记 (.md)
└──────┬─────┘
       ▼
┌────────────┐
│  4. EXECUTE │  ← 把 .md 计划喂给 Claude Code
│   (执行)    │     AI Agent 读计划 → 写代码
└──────┬─────┘
       ▼
┌────────────┐
│  5. REVIEW  │  ← 审查结果, 学到的写回 Obsidian
│   (复盘)    │     经验沉淀成新的永久笔记
└──────┬─────┘
       │
       └──────▶ 回到 1, 形成飞轮 🔄
```

### 2.2 每个阶段详解

#### Stage 1: CAPTURE — 捕捉

```
工具: Obsidian Daily Note (日记)
位置: /Daily/2026-03-08.md

做什么:
  → 遇到 bug → 立刻写下来
  → 看到好文章 → 摘录核心观点
  → 突然有想法 → 不管多粗糙, 先写下来
  → 和 AI 对话中学到的 → 复制关键段落

格式 (越简单越好):
  ## 随手记
  - mLRS 的 MAVLink 解析用的 fastmavlink, 逐字节状态机
  - 想法: ESP-NOW 延迟可能比 WiFi UDP 低, 值得试试
  - Bug: TCP 模式下偶尔丢包, 怀疑是 Nagle 算法
```

#### Stage 2: THINK — 思考

```
工具: Obsidian 永久笔记
位置: /Knowledge/xxx.md

做什么:
  → 把零散的 Daily Note 整理成结构化知识
  → 建立联系: [[链接]] 到相关笔记
  → 形成自己的理解, 不是照搬

示例:
  # ESP-NOW vs WiFi UDP 对比
  
  来源: [[2026-03-08]] 的随手记
  
  ## 核心区别
  | 维度 | ESP-NOW | WiFi UDP |
  |------|---------|----------|
  | 延迟 | <1ms | 5-50ms |
  | 需要路由器 | 不需要 | 需要 |
  | 最大载荷 | 250 bytes | 1472 bytes |
  | 距离 | 短 (~200m) | 取决于AP |
  
  ## 我的判断
  透传模块场景下, WiFi UDP 更实用, 因为...
  
  相关: [[ESP32_Transmission_5Modes_V3]] [[mLRS通信原理]]
```

#### Stage 3: PLAN — 计划

```
工具: Obsidian 项目笔记
位置: /Projects/ESP32-5Mode-V4-Plan.md

这是关键步骤 — 写清楚再让 AI 执行!

示例 PRD:
  # ESP32 五模透传 V4 升级计划
  
  ## 目标
  在现有 TCP/UDP/BLE/SPP 四模式基础上, 增加 ESP-NOW 模式
  
  ## 约束
  - MCU: ESP32, PlatformIO, Arduino 框架
  - RAM 预算: 新模式不超过 10KB 额外 RAM
  - 兼容现有 buf_rules 数据流架构
  - 新模式的 .cpp/.h 文件结构参考 air_udp.cpp
  
  ## 接口规范
  ```cpp
  void espnow_init();
  void espnow_loop();
  int espnow_send(const uint8_t* data, size_t len);
  int espnow_receive(uint8_t* buf, size_t maxlen);
  ```
  
  ## 任务拆解
  - [ ] 创建 air_espnow.cpp / .h
  - [ ] 在 modules_run.cpp 注册新模式
  - [ ] 在 data_config 添加模式枚举
  - [ ] 在 web 页面添加 ESP-NOW 选项
  - [ ] 测试: 两块 ESP32 对传
```

#### Stage 4: EXECUTE — 执行

```
工具: Claude Code (或 OpenClaw / VS Code Copilot Agent)

做什么:
  → 打开终端, 进入项目目录
  → 把 PRD 喂给 Claude Code

示例终端对话:

  你: 读一下 /Obsidian/Projects/ESP32-5Mode-V4-Plan.md,
      然后读项目里的 src/air_udp.cpp 和 src/modules_run.cpp,
      按计划开始实现第一个任务: 创建 air_espnow.cpp 和 .h

  Claude Code:
    → 读取 PRD → 理解需求
    → 读取现有代码 → 理解架构
    → 生成 air_espnow.cpp / .h
    → 写入文件

  你: 编译试试: pio run -e esp32dev

  Claude Code:
    → 执行编译
    → 有报错? → 自动修复 → 再编译
    → 直到编译通过

  你: 继续下一个任务: 在 modules_run.cpp 注册新模式

  (循环直到计划完成)
```

#### Stage 5: REVIEW — 复盘

```
工具: 回到 Obsidian

做什么:
  → 记录这次开发过程中学到的东西
  → 记录遇到的坑 (下次避免, AI 也能读到)
  → 更新项目状态
  → 链接到相关知识笔记

示例:
  # 复盘: ESP-NOW 模式开发
  
  ## 学到的
  - ESP-NOW 需要 WiFi 初始化但不需要连接 AP
  - espnow_send 是异步的, 需要回调确认
  - 和 WiFi STA 模式可以共存但信道必须一致
  
  ## 踩的坑
  - ESP-NOW 的 peer 地址必须先 add 再 send (否则静默失败!)
  - 广播地址 FF:FF:FF:FF:FF:FF 不需要 add peer
  
  ## AI 做得好的 / 不好的
  - ✅ 代码结构模仿 air_udp.cpp 很到位
  - ❌ 忘了在 ISR 回调里不能用 Serial.print → 我review时发现了
  - → 下次在 PRD 里加一条: "ESP 回调函数里不要用 Serial"
  
  相关: [[ESP-NOW学习笔记]] [[AI编程踩坑记录]]
```

---

## 三、Obsidian 知识库结构建议

### 3.1 文件夹结构

```
ObsidianVault/
├── Daily/                     ← 每日随手记 (捕捉)
│   ├── 2026-03-08.md
│   └── ...
├── Inbox/                     ← 未整理的素材
│   └── 待处理的想法.md
├── Knowledge/                 ← 永久知识笔记 (思考)
│   ├── ESP-NOW_vs_WiFi_UDP.md
│   ├── PID控制直觉.md
│   ├── CRSF协议解析.md
│   └── ...
├── Projects/                  ← 项目计划 + PRD (计划)
│   ├── ESP32-5Mode-V4-Plan.md
│   ├── mLRS-BetaFPV-Target.md
│   └── ...
├── Reviews/                   ← 复盘笔记 (复盘)
│   ├── 复盘-ESP-NOW开发.md
│   └── ...
├── Templates/                 ← 模板
│   ├── daily-template.md
│   ├── project-prd-template.md
│   └── review-template.md
└── MOC/                       ← Map of Content (索引)
    ├── 嵌入式开发导航.md
    ├── AI工作流导航.md
    └── 学习路线导航.md
```

### 3.2 MOC (Map of Content) — 你的知识导航

```markdown
# 嵌入式开发导航

## 通信协议
- [[CRSF协议解析]]
- [[MAVLink协议概述]]
- [[ESP-NOW_vs_WiFi_UDP]]

## 硬件平台
- [[ESP32系列芯片对比]]
- [[SX1280_LoRa射频模块]]
- [[PA_LNA功放原理]]

## 框架
- [[Arduino_vs_ESP-IDF选择]]
- [[PlatformIO多环境配置]]

## 项目
- [[ESP32_Transmission_5Modes_V3]]
- [[mLRS-BetaFPV-Target]]
```

---

## 四、Claude Code 直接操作 Obsidian 的实用技巧

### 4.1 让 Claude Code 读你的笔记

```bash
# 在终端里, Claude Code 可以直接访问 Obsidian Vault
# (因为 Obsidian 就是普通文件夹!)

claude> 读一下 ~/ObsidianVault/Knowledge/CRSF协议解析.md
        然后帮我在 ESP32 项目里实现一个 CRSF 解析器

# Claude Code 会:
# 1. 读取你的笔记 → 理解你已经掌握的知识
# 2. 用你笔记里的框架/术语写代码
# 3. 产出和你知识体系一致的代码
```

### 4.2 让 Claude Code 帮你整理笔记

```bash
claude> 读一下 ~/ObsidianVault/Daily/ 目录下最近 7 天的日记,
        找出所有关于 "LoRa" 或 "mLRS" 的条目,
        整理成一个新的永久笔记: Knowledge/本周LoRa学习总结.md
        用 [[链接]] 格式关联到已有的知识笔记

# AI 帮你做知识整理的 "体力活"!
```

### 4.3 让 Claude Code 基于笔记生成代码

```bash
claude> 读 Projects/ESP32-5Mode-V4-Plan.md (PRD)
        读 Knowledge/ESP-NOW_vs_WiFi_UDP.md (背景知识)
        读 Reviews/复盘-TCP模式开发.md (踩坑经验)
        然后开始实现 ESP-NOW 模式, 注意避免复盘里记录的坑

# 三层上下文叠加:
# PRD (做什么) + 知识 (怎么做) + 经验 (别踩什么坑)
# → 产出质量远高于一句话 prompt
```

### 4.4 CLAUDE.md — 项目级 AI 指令

```
在项目根目录创建 CLAUDE.md (Claude Code 会自动读取):

# CLAUDE.md

## 项目信息
- ESP32 五模透传模块
- PlatformIO + Arduino 框架
- 支持: WiFi TCP/UDP, BLE, SPP, ESP-NOW

## 代码规范
- 每个通信模式: air_xxx.cpp + air_xxx.h
- 全局缓冲区在 buf_rules.cpp
- 模式注册在 modules_run.cpp
- 配置保存在 data_config.cpp (NVS)

## 约束
- 不用 std::string (用 char[])
- 不用 malloc (用静态分配)
- ISR 回调里不能用 Serial / delay
- RAM 预算: 单模式 < 10KB

## 调试
- 编译: pio run -e esp32dev
- 烧录: pio run -e esp32dev -t upload
- 串口: pio device monitor -b 115200

## 我的知识库
- 笔记在: ~/ObsidianVault/Knowledge/
- 项目计划在: ~/ObsidianVault/Projects/
```

---

## 五、思维方法论精华

### 5.1 "写作即思考" (Writing is Thinking)

```
Vin 的观点:
  "不要在脑子里想方案 → 写出来!"
  "写不出来 = 没想清楚"
  "写出来了 → AI 能读 → AI 能执行"
  → 写作不是文档化, 写作是思考本身

实践:
  → 遇到技术难题? 打开 Obsidian, 写出来:
    "问题是什么? 我已知什么? 选项有哪些? 各自优缺点?"
  → 写完之后你会发现: 答案已经出来了
  → 如果还是不确定 → 把你写的喂给 AI → AI 帮你补盲点
```

### 5.2 "先规格, 后代码" (Spec First, Code Second)

```
传统: 想一想 → 直接写代码 → 改改改
AI 时代: 想清楚 → 写成 markdown 规格 → AI 一次生成

为什么这样更好:
  1. 规格文档本身就是思考过程 → 减少返工
  2. AI 有了规格 → 产出质量指数提升
  3. 规格可以复用 → 下次类似项目直接改
  4. 规格就是文档 → 不需要额外写文档
```

### 5.3 "知识复利" (Knowledge Compound Interest)

```
你今天写的一条笔记:
  "ESP-NOW 的 peer 地址必须先 add 再 send, 否则静默失败"

明天:
  → 你忘了? → 搜 Obsidian → 立刻找到

下周:
  → AI 读到这条 → 自动避免这个坑

明年:
  → 你有 1000 条这样的笔记 → 你的 AI 比别人的 AI 更懂你
  → 因为它有你独一无二的知识库作为上下文

这就是知识复利:
  每一条笔记都在为未来的你 (和你的 AI) 创造价值
  → 写的越多 → AI 越懂你 → 产出越好 → 学到更多 → 写更多
  → 飞轮转起来! 🔄
```

### 5.4 "AI 放大器, 不是替代器"

```
Greg Isenberg 的话:
  "AI 不会让懒人变强, AI 会让强者更强"
  "如果你不思考, AI 只是帮你更快地做出垃圾"
  "如果你深度思考, AI 帮你把一天的产出变成一周的"

你的方程:
  产出 = 你的思考深度 × AI 的执行速度

  思考深度 = 0 → 产出 = 0 (再快也是垃圾)
  思考深度 = 10 → 产出 = 10 × 100 = 1000 🚀
```

---

## 六、一张图总结

```
┌──────────────────────────────────────────────────┐
│          Claude Code + Obsidian 工作流             │
│                                                    │
│   Obsidian (你的大脑)         Claude Code (你的手) │
│   ┌──────────────┐           ┌────────────────┐   │
│   │ 📝 捕捉想法  │           │ 📂 读取笔记    │   │
│   │ 🤔 深度思考  │  ──.md──▶ │ ⚡ 执行计划    │   │
│   │ 📋 写 PRD   │           │ 🔧 写代码      │   │
│   │ 🔗 链接知识  │  ◀──.md── │ 📊 生成报告    │   │
│   │ 📖 复盘沉淀  │           │ 🐛 调试修复    │   │
│   └──────────────┘           └────────────────┘   │
│          │                          │              │
│          └────────────┬─────────────┘              │
│                       │                            │
│                ┌──────┴──────┐                     │
│                │  Markdown   │                     │
│                │ = 通用接口   │                     │
│                │ 人读得懂     │                     │
│                │ AI 读得懂    │                     │
│                └─────────────┘                     │
└──────────────────────────────────────────────────┘

核心: 你负责 THINK, AI 负责 DO
桥梁: Markdown — 人和 AI 的共同语言
飞轮: 笔记越多 → AI 越懂你 → 产出越好 → 知识越多 → 🔄
```

---
