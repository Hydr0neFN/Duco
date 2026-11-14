[English](README.md) · **繁體中文**

# Duco RF Gateway + Power Monitor

這是一份 ESP8266（Wemos D1 Mini）韌體，原本想用 Duco Silent 通風機的 868 MHz
RF 無線（CC1101 模組）加入並控制它；另一邊數電表上的脈衝 LED 來監控家庭用電，
再透過 MQTT 把資料送到 Home Assistant。家用專案，留著當參考。

<img width="1536" height="2048" alt="IMG_3045" src="removed-image" />

## 概況

| | |
|---|---|
| 問題 | 用 868 MHz RF 加入並控制 Duco Silent 通風機，同時用電表的脈衝 LED 監控家庭用電。 |
| 做了什麼 | ESP8266 韌體，搭配 CC1101 無線模組、光電電晶體電力量測、TM1637 顯示器，並接到 MQTT / Home Assistant。 |
| 結果 | 通風這一半沒成功：RF 配對/加入（join）與 Ducobox 的信號交換從未完成。電表 + MQTT 那一半運作正常。 |
| 技術 | PlatformIO、ESP8266 Arduino、CC1101、TM1637、PubSubClient、Home Assistant MQTT discovery。 |
| 狀態 | 已封存（archived）。留著當參考；暖氣控制後來用別的方法解決，這條路就停掉了。 |

## 負面結果

CC1101 監聽器可以穩定**收到** Duco 的風速/模式封包，但韌體一直沒能和 Ducobox
完成 RF **配對/加入（pairing/join）**信號交換，就算直接碰得到主機板、也按了配對
按鈕，還是不行。沒完成 join 就送不出指令。暖氣控制後來改用另一種做法（帶參數模式的
RF 開關）解決，這個專案就停了。

| Feature | State |
|---------|-------|
| CC1101 868 MHz 封包**監聽**（Duco 模式/風速） | ✅ 正常運作 |
| 電表脈衝計數 → 瓦特 / kWh | ✅ 正常運作 |
| MQTT 發布 + Home Assistant 自動探索 | ✅ 正常運作 |
| TM1637 即時瓦數顯示 | ✅ 正常運作 |
| OTA 重新燒錄 | ✅ 正常運作 |
| Duco RF **加入 / 配對**（用來*發送*指令） | ❌ 從未完成 |

## 運作方式

<img width="2160" height="3840" alt="5A009B2B-4272-4DF9-BD02-02433DA3A89B" src="removed-image" />

```
meter pulse LED ──▶ phototransistor ──▶ A0 (ADC) ──▶ watts / kWh
                                                      │
Ducobox ──868 MHz──▶ CC1101 ──▶ ESP8266 (D1 Mini) ──┬─▶ MQTT ──▶ Home Assistant
                        ▲                            │
                     join (never acked)              └─▶ TM1637 display
```

- **CC1101 / Duco RF。** 無線電調在 **868.326 MHz**、GFSK、38.38 kBaud，封包長度
  可變、帶 CRC，這就是 Duco 的無線參數。訊息佇列有 3 個收件匣/寄件匣槽位，並帶 ACK
  重送（300 ms 視窗，最多重送 3 次），對應 Duco 的通訊協定。驅動與通訊協定狀態機在
  `lib/Duco/`（改編自
  [arnemauer/Ducobox-ESPEasy-Plugin](https://github.com/arnemauer/Ducobox-ESPEasy-Plugin)）。
- **加入嘗試。** 開機後（等過 `AUTO_JOIN_DELAY_S`）或收到 `duco/join` MQTT 主題時，
  韌體會跑一次多階段的 join 信號交換，之後每隔 `AUTO_JOIN_RETRY_S` 再送一次。
  Ducobox 從頭到尾都沒回應這個 join。
- **電表。** 光電電晶體訊號從 A0 讀進來，用遲滯（hysteresis）判斷（上升 > 滿量程的
  0.7，下降 < 滿量程的 0.3）。LED 每閃一次就是一個電表脈衝；即時瓦數 =
  `3600 / interval_seconds`（1 imp/Wh 的電表）。120 秒沒脈衝就回報 0 W。
- **顯示器。** TM1637 顯示即時瓦數（超過 9999 W 改用 kW），閒置時顯示破折號，WiFi
  斷線顯示 `nAn`。
- **MQTT / Home Assistant。** 發布與訂閱主題（見下方），也會推送 Home Assistant
  MQTT discovery 設定，讓 5 個 entity 自動出現。

## 過程

**症狀。** 就算碰得到主機板，join 每次都不成功。

**量測。** 監聽器收 Ducobox 的封包收得很好，所以 RX、調變、頻率都是對的。

**原因（推測）。** join 信號交換其實實作得很完整（多階段，含 ACK 重送）。問題可能出在：
Ducobox 只在*它自己*進入配對模式時才接受 join，而那個時間視窗要剛好對上閘道送出的
join burst（`AUTO_JOIN_DELAY_S`，預設 5 秒）—— 這個時序一直沒對到過。

**處理。** Duco 這邊沒有解。要送指令就得先完成 join，所以控制功能一直做不到。後來
RF 開關的參數模式變通做法就解決了真正的目標（房間散熱），專案就擱下了。

**還懸著的。** 配對時序、以及成功 join 一次，都還沒做到。MQTT 主題與設定見
[docs/mqtt-and-config.zh-TW.md](docs/mqtt-and-config.zh-TW.md)。

## 建置 / 執行

PlatformIO：

```bash
# USB
pio run -e d1_mini -t upload
pio device monitor -b 115200

# OTA (set --auth in platformio.ini to your OTA password first)
pio run -e d1_mini_ota -t upload
```

> `platformio.ini` 裡的 OTA 密碼是佔位符（`YOUR_OTA_PASSWORD`）。要設成跟
> `secrets.h` 裡的 `OTA_PASSWORD` 一樣，OTA 才驗得過。

WiFi 與 OTA 憑證放在 `include/secrets.h`，這個檔不進版本控制：

```bash
cp include/secrets.example.h include/secrets.h
```

## 目錄結構

```
src/main.cpp        firmware entry point
include/            config.h, secrets template
lib/Duco/           CC1101 driver + Duco protocol state machine
lib/DucoCC1101/     duplicate copy of lib/Duco/
platformio.ini      PlatformIO environments (d1_mini, d1_mini_ota)
```

## 限制與未完成事項

- Duco 的 join / 配對在這裡從未完成，所以韌體沒送過通風指令。
- `lib/Duco/` 與 `lib/DucoCC1101/` 是同一個驅動的重複副本。
- 靜態 IP `<static-ip>` 與 MQTT broker `<broker-ip>` 是寫死給私人區域網路用的
  —— 換到自己的網路請改掉。
- `config.h` 的註解寫「1 imp/Wh」；請確認自己電表的脈衝常數，不一樣就改瓦數公式。
- OTA 密碼在 `secrets.h`（韌體）與 `platformio.ini`（上傳工具）兩邊要一致。

## 致謝

Duco RF 驅動/通訊協定改編自
[arnemauer/Ducobox-ESPEasy-Plugin](https://github.com/arnemauer/Ducobox-ESPEasy-Plugin)。

## 授權

LICENSE 檔案寫的是 MIT License。個人/參考專案。
