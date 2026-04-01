## Bureau 建立目的
Bureau 是拥有系统权限的 AI **软件**，它们是具备计算机控制能力的 AI Agent 软件。
不同软件即使使用相同底层模型，其权限范围和调用成本截然不同。
为了实现我的 **Token经济学**。
因此将职责分为多层，目前为

Claude Code运行Qwen3.5-Plus，通过Python等软件连接通讯软件如微信WeChat，接收前端指令

OpenClaw运行Claude Sonnet 4.6，拥有电脑控制最高权限，负责全局调度，可让其他Bureau接手控制。通过Python脚本、Yolo视觉识别等，控制键鼠操作，识别屏幕信息（在3D软件、游戏等缺少接口的软件中依然能控制）

Copilot运行Opus4.6或Sonnet4.6，负责复杂编码任务（架构设计、重构、多文件变更），大型文件管理与项目组织

多个Bureau通过Obsidian协调调度，在 [[⚡ Nexus]], [[🔱 Council]] [[📋 Dispatch]] 的圆桌会议上实时发言协作