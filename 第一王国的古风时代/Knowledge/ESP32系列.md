# ESP32 系列

> 双核 Xtensa LX6, 240MHz, WiFi + BLE

---

## 基本参数
- CPU: 双核 240MHz (可以一核跑通信, 一核跑逻辑)
- RAM: 520KB SRAM
- Flash: 外挂, 通常 4MB
- WiFi: 802.11 b/g/n
- BLE: 4.2 / 5.0 (取决于型号)

## 变体
| 型号 | 核心 | WiFi | BLE | 特殊 |
|------|------|------|-----|------|
| ESP32 | 双核 LX6 | ✅ | ✅ | 经典款 |
| ESP32-S3 | 双核 LX7 | ✅ | ✅ | USB OTG, AI 加速 |
| ESP32-C3 | 单核 RISC-V | ✅ | ✅ | 低成本, RISC-V |

## UART 注意
- ❌ ESP UART 没有真正的 DMA (有 UHCI 但很少用)
- ✅ 中断驱动 + 环形缓冲区, 240MHz 够快

## 相关
- [[LoRa与mLRS]]
- [[五模透传 V3]]
- [[通信协议]]

---

#嵌入式 #ESP32
