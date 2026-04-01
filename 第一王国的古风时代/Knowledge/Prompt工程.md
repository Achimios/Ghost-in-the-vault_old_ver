# Prompt 工程

> 给 AI 好的指令 = 10x 产出质量

---

## 差 vs 好

❌ "帮我写个WiFi代码"

✅ "在 ESP32 上用 ESP-IDF 写 WiFi STA 连接:
   - SSID/密码从 NVS 读取
   - 断线自动重连, 指数退避
   - 参考 src/wifi_setup.c 风格"

## 三层上下文

1. **PRD** → 做什么 (from [[AI工作流方法论|Projects/]])
2. **知识笔记** → 怎么做 (from Knowledge/)
3. **复盘记录** → 别踩什么坑 (from Reviews/)

三层叠加 → AI 产出质量远超一句话 prompt

## CLAUDE.md

在项目根目录创建 `CLAUDE.md`:
- 项目信息、代码规范、约束条件
- Claude Code 会自动读取!

## 相关
- [[第一王国的古风时代/Knowledge/Claude Code]]
- [[AI工作流方法论]]

---

#AI工具 #方法论
