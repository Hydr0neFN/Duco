[English](mqtt-and-config.md) · **繁體中文**

# MQTT 主題、設定與硬體

Duco RF Gateway + Power Monitor 的設定細節。專案總覽與現況見 [README](../README.zh-TW.md)。

## MQTT 主題

**發布**

| 主題 | 內容 | 時機 |
|---|---|---|
| `power/watts` | 即時瓦數 | 每 5 秒 |
| `power/total_kwh` | 開機以來的累計電量，retained | 每 60 秒 |
| `duco/status` | `online` / `offline` (last will), retained | 連線、斷線時 |
| `duco/mode` | 通風模式，retained。join 成功前一直是預設值 `auto` | 每收到一個無線封包 |
| `duco/joined` | `addr=... nid=...`，retained | join 成功時（這裡沒發生過） |
| `display/state` | `ON` / `OFF`, retained | 連線時與切換時 |

**訂閱**

| 主題 | 動作 |
|---|---|
| `duco/set` | `auto`, `low`, `medium`, `high` |
| `duco/join` | 送 `start` 就發一次 join 封包 |
| `display/set` | `ON` 開顯示器，其他內容都是關 |

Home Assistant discovery（`homeassistant/*`）會註冊 5 個實體：Ventilation Mode（select）、Duco Status（binary_sensor）、Power Usage（sensor）、Total Energy（sensor）、Display Power（switch）。重開機後 Total Energy 從 0 重新累計。

## 設定

- **`include/config.h`**：腳位、電表門檻值、Duco 裝置位址與網路 ID、無線發射功率、MQTT 主機與埠號。
- **`src/main.cpp`**的 `connectWifi()`：靜態 IP、閘道、DNS。`config.h` 裡的 `STATIC_*` 巨集沒有用到。
- **`include/secrets.h`**：WiFi 與 OTA 密碼，不進版控。從範本複製：

  ```bash
  cp include/secrets.example.h include/secrets.h
  ```

第一次開機前，`DUCO_DEVICE_ADDRESS` 維持 `0`，先不要改。join 成功後韌體會印出並發布配到的位址和網路 ID，貼進 `config.h` 再重燒。（這裡的 join 從沒成功過。）

## 硬體

| 項目 | 內容 |
|------|--------|
| MCU | Wemos D1 Mini (ESP8266 @ 160 MHz) |
| 無線電 | CC1101 868 MHz 收發器（SPI），發射功率 `0xC1`（10.3 dBm） |
| 顯示器 | 3 位數 7 段顯示模組，用 TM1637 函式庫驅動 |
| 電力量測 | 貼在電表脈衝 LED 上的光電晶體，接到 A0（ADC） |

### 腳位（D1 Mini）

| 訊號 | GPIO | D-pin |
|--------|------|-------|
| SPI MOSI | 13 | D7 |
| SPI MISO | 12 | D6 |
| SPI SCLK | 14 | D5 |
| CC1101 CSN | 15 | D8 |
| CC1101 GDO0 (packet-ready IRQ) | 4 | D2 |
| CC1101 GDO2 (status) | 5 | D1 |
| TM1637 CLK | 0 | D3 |
| TM1637 DIO | 2 | D4 |
| 光電晶體（ADC） | A0 | — |
