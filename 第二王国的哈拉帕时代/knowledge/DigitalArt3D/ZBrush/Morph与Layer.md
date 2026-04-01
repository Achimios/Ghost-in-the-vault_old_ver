# ZBrush — Morph 与 Layer

来源: \ + 
---

## Morph 基础

- **储存Morph** → 平滑模型 → 启用Layer并开记录 → 切换Morph → 关闭记录 → 复制图层
- Morph不是储存，而是一个开关，在两边切换，两边的修改都会被不断记录

## History Recall 笔刷

- Ctrl点击某个Undo历史 → 储存Morph → 然后用笔刷回溯历史

---

## Layer 笔刷逻辑

Layer笔刷单纯是对多个后续笔刷修改的poly之间，检测相对于已morph的原poly的normal的height取MAX：
- Alt反向 → 对比abs(val)的max然后应用val
- 取MIN也是可用的反向功能

### 理想功能（目前缺失）

储存原Morph后不取max，需要：
1. 只要前Stroke修改过的地方，就不受后Stroke影响
2. 后Stroke直接覆盖前Stroke刷过的地方，作用于原Morph

进阶需求：Between Strokes Edge Feather，独立作用于过渡 late Stroke 和 former Stroke

---

## Mask 配合 Morph

- 目前只能用 ColorMask，同时开启 Zadd 和 RGB
- byGroup时任意Stroke模式都行
- byColor只对Drag有效（Dots和FreeHand每个dot重新计算 — BUG）
- 即使原先已有Color Paint，后续Zadd笔刷也必须同时开启RGB（BUG）

---

## 工业流程（Remesh + Project）

1. 先Remesh获得低模
2. Project细节到平滑高模
3. 在低模做整体调整（Mask、Move等）
4. 2024新功能：自动新建低面代理（不重映射细节）

### 加深细节 2种方法

**方法①** 拉高对比度：
- 低面数时加深大细节用逆向平滑
- subD后各Level用 Contrast笔刷
- Delta无限制，Target有限制保险，逆Target + Smooth 平滑无敌

**方法②** Morph + Layer：
- 储存Morph → 平滑模型 → 启用Layer开记录 → 切换Morph → 关闭记录 → 复制图层
- Remesh后subD后启用图层再Project同理（每个subD level可独立图层）

---

## 组合技

> morph, layer, morph笔刷，layer笔刷，history笔刷，都能搭配起来

- 通过subD level创建 cavity map
- 通过高低模创建 displacement map
- Blur Mask：用polypaint涂抹，再Mask By Color
- 不同Layer不同paint，可用于不同mask或group
- 直接同时调整曲线和开启Blur到99，多Apply几次

---

← [[knowledge/DigitalArt3D/ZBrush/笔刷系统]] | [[knowledge/DigitalArt3D/index]] | [[knowledge/DigitalArt3D/ZBrush/Spotlight|Spotlight →]]
