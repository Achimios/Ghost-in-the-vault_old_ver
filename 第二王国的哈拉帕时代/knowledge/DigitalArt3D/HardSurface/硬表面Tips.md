# HardSurface — 硬表面 Tips

来源: Hard Surface/2.2 Zbrush 硬表面Tip.docx

---

## 插件与工具

- **Offset_Mesh 插件**: StorePosition之前要移动一下Gizmo，没法对齐角度，别管Rel那个没用
- ZB里各种功能按 Ctrl 查看说明和附加键（Alt等）功能，左上角也会说明
- ZModeler笔刷下：点击前/点击时，按下/按住 Shift、Ctrl、Alt、鼠标左右上下拖动等有不同功能

---

## Gizmo Deformer

- 各种相当于C4D修改器变形器的东西都在 Gizmo 里
-  = 加； = 减
- 旋转复制：先 Ctrl+Shift 拖出去再拖回来，然后就可以旋转了
- 试试 Grid Divide
- ArrayMesh 可以用 Transpose Line

---

## 平滑技巧

| 需求 | 方法 |
|---|---|
| 平滑遮罩/图案边缘 | Masking by features (only Group ON)，反选柔化；Polish by features 图案边缘区域 |
| 平滑特定区域 | Mask这个区域，Polish By Features |
| 平滑非闭合边缘(Border) | Masking by features(only Borders ON)，反选柔化；Polish by features |

> 反正平滑哪就Mask哪就对了，Mask锐角可以先用Group

---

## 阶段1 辅助 ZRemesh

- SliceCurve 协助 ZRemesher 布线
- 创造Sheet的硬边：先PanelLoop Double OFF Inner OFF出Sheet，然后独显Loop，Slice出Group，然后Polish By Groups
- 搭配Panel Loops：①Group Masked with Polish 比 ②EdgeLoop Masked 效果更好
- 或③Group Masked，然后 GroupsLoops

## 阶段1

- SliceCurve后先DynaMesh再合并创造平整切割面，或用Knife/Clip Curve修正
- 自带Macro和Drust Tools里都有遮罩倒角插件

---

## 阶段2 布线式

- ZB只有点模式，搭配Mask可以实现移动选定点、线、面
- 用ZModeler时搭配Mask，Mask区域不受指令影响（Insert Loop、Extrude、Slide等）
- 利用 Move Infinite 从正面方向调整大型
- Clip Curve 搭配 Mask 对齐线
- 善于利用 Dynamic SubD 状态下低模 Group 和 Mask 后特定区域 Polish By ? 来制造平滑曲面，搭配Clip修正
- Project Primitive

---

## 摄像机控制

- Set Camera Perpendicular
- Transpose Line - Ctrl点击那里

---

## 形状渐变

- Polish By Features/Groups
- Bridge焊接
- C4D里的Loft

## 布线变形

| 目标 | 方法 |
|---|---|
| 变圆/椭圆 | Polish By Features/Groups |
| 变任意形状 | 手动move，Snap to参考物 |
| Clip投射 | 六边形，curve搭配radial symmetry |
| Slice切割 | — |

## Gizmo 重置PR

- 对称编辑、精准Insert，同理回正

← [[knowledge/DigitalArt3D/HardSurface/形状方法]] | [[knowledge/DigitalArt3D/index]]
