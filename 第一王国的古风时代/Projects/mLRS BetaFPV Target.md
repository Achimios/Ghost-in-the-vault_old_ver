# mLRS BetaFPV Target

> BetaFPV Nano 2.4G RX 的 mLRS 自定义固件 target

---

## 硬件
- MCU: ESP8285
- RF: SX1281 (2.4GHz LoRa)
- PA: RFX2401C (增益 12dB, 集成 LNA)
- 最大功率: ~50mW (17dBm)

## 创建的文件
1. HAL: `rx-hal-betafpv-nano-2400-esp8285.h`
2. 分发: `esp-hal.h` 添加 ifdef
3. 构建: `platformio.ini` 添加 env

## 学到的
- HAL 抽象层设计模式
- SX1280 + PA 信号链路
- PlatformIO 多环境构建
- FHSS/TDD 通信原理

## 结论
技术上用 `rx-generic-2400-pa` 也行, 但过程中学到的知识 >> 刷固件本身!

## 相关
- [[LoRa与mLRS]]
- [[ESP32系列]]

---

#项目
