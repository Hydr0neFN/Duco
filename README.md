**English** · [繁體中文](README.zh-TW.md)

# Duco RF Gateway + Power Monitor

I wanted a Wemos D1 Mini to set the speed of the Duco Silent ventilation unit in my ceiling over its 868 MHz radio. It never got through pairing. The other job on the same board, turning the blinks of the electricity meter's LED into watts in Home Assistant, worked. The repo is archived and kept as a reference.

<p>
<img src="docs/img/gateway-board.jpg" width="360" alt="The gateway board hanging next to a light switch: a three-digit red display showing three dashes, a CC1101 radio with a coil antenna and a Wemos D1 Mini on perfboard">
<img src="docs/img/ducobox-open.jpg" width="270" alt="The Duco Silent unit opened in a ceiling cupboard, with its RF control board and a lit green LED">
</p>

*Left: the gateway, showing "- - -" (no load measured). Right: the unit it was meant to control. Its board is silkscreened `DUCO_RFB_BASIC-2V3`.*

## Where pairing stops

A Duco accessory joins in four radio messages. The gateway introduces itself with the hardware ID of a CO2 sensor and sends the first one. The Ducobox never answered it, so the other three never happened.

```mermaid
sequenceDiagram
    participant G as Gateway
    participant D as Ducobox
    loop first after 5 s, then every 30 s
        G->>D: join1 (ID of a CO2 sensor)
    end
    Note over G,D: it stops here, no reply
    D-->>G: join2 (network ID)
    G-->>D: join3
    D-->>G: join4 (device address)
    G-->>D: join4 ACK
```

*Solid arrow: sent. Dashed arrows: implemented in the driver, never seen.*

What I know:

- The radio receives the Ducobox. The driver logs incoming packets on serial, so frequency and modulation are right: 868.326 MHz, GFSK, 38.38 kBaud, variable length with CRC.
- Having the mainboard open and pressing the pairing button made no difference.

My guesses are timing (the Ducobox takes a join only while it is in pairing mode, and the gateway's first burst has to land in that window) or rotating keys. I proved neither. Without a join there is no way to send a command, and the decoded ventilation mode also needs one (the driver only reads mode messages addressed to its own address).

The real problem was too much heat in the room. I started this believing the unit has no persistent fan-level mode. Later research showed that its own panel has one, so the gateway was no longer needed and I stopped.

## The half that works

```mermaid
flowchart LR
    LED["Meter LED"] --> PT["Phototransistor on A0"]
    PT --> ESP["D1 Mini"]
    ESP --> SEG["3-digit display"]
    ESP -->|MQTT| HA["Home Assistant"]
```

- The meter gives 10 pulses per Wh, so power is `360 / seconds between pulses` watts. A pulse starts above 0.7 of full scale and ends below 0.3. After 120 s without one the reading is 0 W.
- The display shows `- - -` at zero, watts up to 999, kW with one decimal from 1000 W, `Er` from 10 kW, and `nAn` without WiFi.
- Home Assistant discovers 5 entities by itself. The topics are in [docs/mqtt-and-config.md](docs/mqtt-and-config.md).
- Firmware updates go over the air.

## Build and flash

```bash
cp include/secrets.example.h include/secrets.h   # WiFi and OTA password, not committed

pio run -e d1_mini -t upload                     # USB
pio device monitor -b 115200
pio run -e d1_mini_ota -t upload                 # over the air
```

For OTA, replace `YOUR_OTA_PASSWORD` in `platformio.ini` with the `OTA_PASSWORD` from `secrets.h`.

Before you use it on your own network or meter:

- The static IP, gateway and DNS are written into `connectWifi()` in `src/main.cpp`. The `STATIC_*` macros in `config.h` are not used. The OTA target IP is in `platformio.ini`, the MQTT broker in `config.h`.
- Check your meter's impulse constant. The formula in `src/main.cpp` is for 10 000 imp/kWh. The comment in `config.h` still says 1000.

## Repo layout

```
src/main.cpp        firmware
include/            config.h, secrets template
lib/Duco/           CC1101 driver and Duco protocol state machine
lib/DucoCC1101/     second copy of the driver
platformio.ini      d1_mini, d1_mini_ota
```

The two driver copies differ in one check. `lib/DucoCC1101/` accepts the join4 message without comparing the CO2 sensor ID, a hack for the BASIC-2v3 board. `lib/Duco/` still compares it. The join never got far enough for this to matter.

## Credits and license

The Duco RF driver and protocol come from [arnemauer/Ducobox-ESPEasy-Plugin](https://github.com/arnemauer/Ducobox-ESPEasy-Plugin). MIT License, see [LICENSE](LICENSE). Personal project.
