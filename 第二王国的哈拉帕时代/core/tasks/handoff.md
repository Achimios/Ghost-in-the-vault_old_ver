# 🔄 任务交接记录

> 跨 AI 协作的正式交接文档

---

## 交接协议

### Claude → Copilot

当 Claude 遇到以下情况时，交接给 Copilot：
- 大型代码项目（>500 行）
- 复杂数学计算
- Blender/Python API 深度集成
- PIO 项目架构

### Copilot → Claude

当 Copilot 完成以下任务时，交接给 Claude：
- 代码生成完成 → Claude (明日香) 审查
- 需要文件整理 → Claude (TARS) 执行
- 需要文档沉淀 → Claude (泰戈尔) 记录

---

## 交接记录

### #001 - 模板

```
日期：YYYY-MM-DD
从：Claude (达芬奇)
到：Copilot (Opus)

【任务】
编写 Blender 批量导出脚本

【需求】
- 导出格式：FBX + GLTF
- 保持材质球
- LOD 支持

【技术规格】
- Blender 4.x
- Python 3.10+

【验收标准】
[ ] 脚本运行无错误
[ ] 导出文件完整
[ ] 保留 UV 布局

---
[Copilot 确认] 接收时间：_______
[Claude 审查] 审查结果：_______
```

---

## 当前状态

| 交接 ID | 状态 | 负责人 |
|--------|------|--------|
| - | 无 | - |
