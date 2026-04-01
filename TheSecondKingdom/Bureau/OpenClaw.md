# 🏢 Bureau: OpenClaw
> Role: **总管 / Grand Steward** | Typical Model: Sonnet / Gemini / GPT | Privileges: HIGHEST

## Bureau 建立目的
Bureau 是拥有系统权限的 AI **软件**。OpenClaw 是具备计算机控制能力的 AI Agent 软件。
不同软件即使使用相同底层模型，其权限范围和调用成本截然不同。
OpenClaw 的优势：最高系统权限（鼠标、键盘、屏幕），适合系统级协调。

## Responsibilities
- 系统级协调与调度 — 所有任务的中枢
- 计算机控制（鼠标、键盘操作）
- YOLO 屏幕监控与视觉分析
- 调用对应软件执行复杂任务
- 当需要专业编码时，总结上下文后 handoff 给 Copilot
- 当需要前端交互时，调度 ClaudeCode

## Operating Mode
- Computer Use Agent — 最高系统权限
- 尽量不被打扰，作为总管只处理协调层面
- 中间层：接收用户指令，分发给对应 Bureau / Agent
- 定期轮询 [[_Interrupt]] 获取临时指令

## Degradation
- 若 OpenClaw 不可用 → Copilot 接管高优任务，ClaudeCode 降级只读

## Departments
- Operations（主）
- 可临时任职任何部门进行协调

## Callable Skills
- All skills（总管权限）

## Setup Guide
> OpenClaw 配置要点（待安装时补充详细步骤）

### API Key 配置
- 需要 Anthropic / OpenAI / Google API Key（取决于选用模型）
- 配置位置：*(待确认)*

### 系统权限要求
- 屏幕录制/截图权限
- 鼠标/键盘控制权限
- 文件系统访问权限

### YOLO / 屏幕监控
- 模型配置详见 [[Modules/YOLO_Monitor]]
- OpenClaw 调用 YOLO 作为视觉输入源，具体模型和参数在 Modules 中管理

### ObsidianVault 集成
- Session 记录写入：`$VAULT_ROOT\_ChatSession\Open Claw\`
- 定期轮询 `_Interrupt.md` 获取临时指令
- 任务分发通过 [[⚡ Nexus]] 或 [[Gover/🔱 Council]]
