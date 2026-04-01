# LoRa 与 mLRS

> SX1280 2.4GHz LoRa + FHSS + TDD = 低延迟遥控链路

---

## 核心概念

- **LoRa**: 长距离低功耗无线调制技术 (Semtech)
- **mLRS**: 基于 LoRa 的 TDD 双向遥控链路固件
- **FHSS**: 跳频扩频, 抗干扰
- **TDD**: 时分双工, 一个频率交替收发

## 硬件

- **SX1280/SX1281**: 2.4GHz LoRa 射频芯片
- **PA + LNA**: BetaFPV Nano 用 RFX2401C (12dB PA, 集成 LNA)
- **MCU**: ESP8285 (接收机) 或 ESP32 (发射机)

## 相关
- [[ESP32系列]]
- [[通信协议]]
- [[mLRS BetaFPV Target]]

---

#嵌入式 #LoRa
