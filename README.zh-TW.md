[English](README.md) · **繁體中文**

# Duco RF Gateway + Power Monitor

我想讓一片 Wemos D1 Mini 透過 868 MHz 無線電，控制天花板裡那台 Duco Silent 通風機的風速，結果配對一直沒成功。同一片板子上的另一個功能倒是能用：數電表 LED 的閃爍，換算成瓦數送進 Home Assistant。這個 repo 已經封存，留著當參考。

<p>
<img src="docs/img/gateway-board.jpg" width="360" alt="掛在電燈開關旁的閘道板：3 位數紅色顯示器顯示三條橫線，萬用板上有帶線圈天線的 CC1101 無線模組和 Wemos D1 Mini">
<img src="docs/img/ducobox-open.jpg" width="270" alt="天花板櫃子裡打開外殼的 Duco Silent 通風機，看得到 RF 控制板和亮著的綠色 LED">
</p>

*左：閘道板，顯示「- - -」（沒量到用電）。右：原本要控制的通風機，控制板上印著 `DUCO_RFB_BASIC-2V3`。*

## 配對卡在哪裡

Duco 的周邊裝置要交換四個無線封包，才能加入網路。閘道拿 CO2 感測器的硬體 ID 自我介紹，送出第一個，Ducobox 從來沒回，所以後面三個封包也就沒下文。

```mermaid
sequenceDiagram
    participant G as 閘道
    participant D as Ducobox
    loop 開機 5 秒後送第一次，之後每 30 秒
        G->>D: join1（自稱 CO2 感測器）
    end
    Note over G,D: 停在這裡，沒有回應
    D-->>G: join2（網路 ID）
    G-->>D: join3
    D-->>G: join4（裝置位址）
    G-->>D: join4 ACK
```

*實線：有送出。虛線：驅動裡寫好了，但從沒走到。*

確定的事：

- 無線電收得到 Ducobox。驅動會把收到的封包印在序列埠，可見頻率和調變都對：868.326 MHz、GFSK、38.38 kBaud、可變長度加 CRC。
- 把主機板打開、按下配對鈕，結果一樣。

我猜問題出在時機（Ducobox 只在配對模式下接受 join，閘道的第一波封包得剛好落在那段時間裡），或是金鑰會輪換。兩個都沒有證實。沒完成 join 就送不出指令，通風模式也一樣讀不到（驅動只讀寄給自己位址的模式訊息）。

我真正傷腦筋的是房間太熱。開始做的時候，我以為這台主機沒有可以固定風量段位的模式；後來查資料才發現它自己的面板就有，閘道用不到了，這個專案就停在這裡。

## 能用的那一半

```mermaid
flowchart LR
    LED["電表 LED"] --> PT["A0 上的光電晶體"]
    PT --> ESP["D1 Mini"]
    ESP --> SEG["三位數顯示器"]
    ESP -->|MQTT| HA["Home Assistant"]
```

- 這顆電表每 Wh 閃 10 下，所以功率是 `360 / 兩次脈衝間隔秒數` 瓦。讀值超過滿量程的 0.7 倍算脈衝開始，低於 0.3 倍算結束。120 秒沒有脈衝就歸 0 W。
- 顯示器：0 W 顯示 `- - -`，999 W 以下顯示瓦數，1000 W 起改顯示 kW（一位小數），10 kW 以上顯示 `Er`，WiFi 斷線顯示 `nAn`。
- Home Assistant 會自動探索到 5 個實體。MQTT 主題列在 [docs/mqtt-and-config.zh-TW.md](docs/mqtt-and-config.zh-TW.md)。
- 韌體可以 OTA 更新。

## 建置與燒錄

```bash
cp include/secrets.example.h include/secrets.h   # WiFi 與 OTA 密碼，不進版控

pio run -e d1_mini -t upload                     # USB
pio device monitor -b 115200
pio run -e d1_mini_ota -t upload                 # OTA
```

要用 OTA，先把 `platformio.ini` 裡的 `YOUR_OTA_PASSWORD` 換成 `secrets.h` 的 `OTA_PASSWORD`。

搬到自己的網路或電表之前：

- 靜態 IP、閘道和 DNS 直接寫在 `src/main.cpp` 的 `connectWifi()` 裡，`config.h` 那幾個 `STATIC_*` 巨集沒有用到。OTA 目標 IP 在 `platformio.ini`，MQTT broker 在 `config.h`。
- 確認自己電表的脈衝常數。`src/main.cpp` 的公式是照 10 000 imp/kWh 寫的，`config.h` 的註解還停在 1000。

## 目錄結構

```
src/main.cpp        韌體
include/            config.h、secrets 範本
lib/Duco/           CC1101 驅動與 Duco 協定狀態機
lib/DucoCC1101/     驅動的第二份副本
platformio.ini      d1_mini、d1_mini_ota
```

兩份驅動只差一個檢查。`lib/DucoCC1101/` 收到 join4 時不比對 CO2 感測器 ID，是為了 BASIC-2v3 板子加的 hack；`lib/Duco/` 照樣比對。反正 join 從沒走到那一步。

## 致謝與授權

Duco 的 RF 驅動和通訊協定來自 [arnemauer/Ducobox-ESPEasy-Plugin](https://github.com/arnemauer/Ducobox-ESPEasy-Plugin)。MIT License，見 [LICENSE](LICENSE)。個人專案。
