# Claude Code

> 终端里运行的 AI 编程代理 — Anthropic 官方出品

---

## 是什么

在终端里用自然语言指挥 AI:
- 读写文件、搜索代码
- 执行命令、编译调试
- 管理 Git
- 理解整个项目上下文

## 快速使用

```bash
# 进入项目目录
cd D:\BaiduSyncdisk\Arduino\PIO_ESP_prj\ESP32_Transmission_5Modes_V3

# 启动
claude

# 开始对话
> 读一下这个项目, 告诉我它的架构
```

## 配合 Obsidian

```bash
claude> 读 D:\ObsidianVault\Projects\xxx-Plan.md
        然后按计划实现功能
```

## 相关
- [[AI工作流方法论]]
- [[Obsidian工作流]]
- [[Prompt工程]]

---

#AI工具


## ⚡ Claude Code 网络修复 [核心]

- **痛点**：CLI 默认绕过系统代理，直连导致 `ERR_BAD_REQUEST`。
    
- **临时方案 (CMD)**：手动注入环境变量至当前进程。
    
    DOS
    
    ```
    set HTTP_PROXY=http://127.0.0.1:7890
    set HTTPS_PROXY=http://127.0.0.1:7890
    ```
    
- **持久方案 (TUN)**：开启 Clash 虚拟网卡模式，接管系统全局底层网络栈，无需配置变量。
    
- **硬约束**：❗️节点严禁选 **HK/CN/RU**（触发 403）；Azure Cloud Shell 属远程终端，不建议用于操作本地 Obsidian 库。
    
- **端口确认**：⚠️请确认 Clash 界面显示的 `Mixed Port` 是否真的是 `7890`。
---

## ☁️ 什么是 Azure Cloud Shell？

既然你提到了它，这里是黑斯廷斯式的快速科普：

> 🗡️ **黑斯廷斯**： "简单来说，那就是一个运行在微软云端浏览器里的‘现成电脑’。"

- **定义**：它是一个通过浏览器访问的交互式终端，预装了各种开发工具（如 Azure CLI, Terraform, Node.js）。
    
- **为何有人用它调 AI**：因为它运行在 **Azure 的海外数据中心**。
    
    - **自带“梯子”**：它的网络环境本身就在海外，完全不存在连接 Anthropic 的障碍。
        
    - **缺点**：如果你想操作本地 `D:\ObsidianVault\` 里的文件，CloudShell 会很麻烦，因为它读不到你的硬盘。
        
- **结论**：对你目前的 **Claude Code + 本地 Obsidian** 工作流 来说，Azure Cloud Shell 并不是最优解。**本地代理（方案一/二）才是正道。**
    


