[English](mqtt-and-config.md) · **繁體中文**

# MQTT 主題、設定與硬體

Duco RF Gateway + Power Monitor 的設定細節。專案概況與狀態請看 [README](../README.zh-TW.md)。

## MQTT 主題

**發布**

| Topic | Payload | Cadence |
|-------|---------|---------|
| `power/watts` | 即時瓦數 | ~5 秒 |
| `power/total_kwh` | 累計用電量 | ~60 秒 |
| `duco/mode` | 目前通風模式 | 數值變更時 |
| `duco/joined` | 加入狀態 + addr/networkId（retained） | 加入時 |

**訂閱**

| Topic | Action |
|-------|--------|
| `duco/set` | 設定通風模式 |
| `duco/join` | 觸發一次 RF 加入嘗試 |
| `display/set` | 開啟/關閉 TM1637 |

Home Assistant discovery（`homeassistant/*`）會註冊：Ventilation Mode
（select）、Duco Status（binary_sensor）、Power Usage（sensor）、Total Energy
（sensor）、Display Power（switch），共 5 個 entity。

## 設定

- **`include/config.h`** — 腳位、電表閾值、Duco 裝置位址 / 網路 ID、無線電發射功率、
  MQTT 主機/port、靜態 IP。
- **`include/secrets.h`** — WiFi 與 OTA 憑證。**不進版本控制。** 複製範本再填自己的：

  ```bash
  cp include/secrets.example.h include/secrets.h
  ```

首次開機的 Duco 欄位：`DUCO_DEVICE_ADDRESS = 0` 留著不動；join 成功時，韌體會印出並發布
配到的位址與網路 ID，把它貼進 `config.h` 再重燒。（實際上這裡的 join 從沒成功過。）

## 硬體

| Item | Detail |
|------|--------|
| MCU | Wemos D1 Mini (ESP8266 @ 160 MHz) |
| 無線電 | CC1101 868 MHz 收發器 (SPI) |
| 顯示器 | TM1637 4 位數 7 段顯示器 |
| 電力量測 | 放在電表脈衝 LED 上方的光電電晶體，接到 A0 (ADC) |

### 腳位 (D1 Mini)

| Signal | GPIO | D-pin |
|--------|------|-------|
| SPI MOSI | 13 | D7 |
| SPI MISO | 12 | D6 |
| SPI SCLK | 14 | D5 |
| CC1101 CSN | 15 | D8 |
| CC1101 GDO0 (packet-ready IRQ) | 4 | D2 |
| CC1101 GDO2 (status) | 5 | D1 |
| TM1637 CLK | 0 | D3 |
| TM1637 DIO | 2 | D4 |
| Phototransistor (ADC) | A0 | — |
