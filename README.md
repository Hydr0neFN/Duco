**English** · [繁體中文](README.zh-TW.md)

# Duco RF Gateway + Power Monitor

An ESP8266 (Wemos D1 Mini) firmware that tries to join and control a Duco
Silent ventilation unit over its 868 MHz RF link (CC1101 radio), counts the
pulse LED on the electricity meter to monitor household power, and reports
everything to Home Assistant over MQTT. This is a home project, kept as a
reference.

<img width="1536" height="2048" alt="IMG_3045" src="removed-image" />

## At a glance

| | |
|---|---|
| Problem | Join and control a Duco Silent ventilation unit over 868 MHz RF; monitor household power from the meter's pulse LED. |
| What I built | ESP8266 firmware with a CC1101 radio, a phototransistor power sensor, a TM1637 display and MQTT / Home Assistant integration. |
| Result | The ventilation half did not work: the RF join / pairing handshake with the Ducobox never completed. The power-meter + MQTT half works. |
| Stack | PlatformIO, ESP8266 Arduino, CC1101, TM1637, PubSubClient, Home Assistant MQTT discovery. |
| Status | Archived. Kept as a reference; heating control was solved another way, so this line of work was dropped. |

## Negative result

The CC1101 sniffer reliably *receives* Duco speed/mode packets, but the
firmware never managed to complete the RF **pairing/join** handshake with the
Ducobox, even with physical access to the mainboard and the pairing button
pressed. Without a join, the firmware cannot send commands. Heating control was
solved a different way (an RF switch with a parameter mode), so this line of
work was dropped.

| Feature | State |
|---------|-------|
| CC1101 868 MHz packet **sniffing** (Duco mode/speed) | ✅ works |
| Power-meter pulse counting → watts / kWh | ✅ works |
| MQTT publish + Home Assistant auto-discovery | ✅ works |
| TM1637 live-wattage display | ✅ works |
| OTA reflash | ✅ works |
| Duco RF **join / pairing** (to *send* commands) | ❌ never completed |

## How it works

<img width="2160" height="3840" alt="5A009B2B-4272-4DF9-BD02-02433DA3A89B" src="removed-image" />

```
meter pulse LED ──▶ phototransistor ──▶ A0 (ADC) ──▶ watts / kWh
                                                      │
Ducobox ──868 MHz──▶ CC1101 ──▶ ESP8266 (D1 Mini) ──┬─▶ MQTT ──▶ Home Assistant
                        ▲                            │
                     join (never acked)              └─▶ TM1637 display
```

- **CC1101 / Duco RF.** Radio tuned to **868.326 MHz**, GFSK, 38.38 kBaud,
  variable-length packets with CRC — the Duco air parameters. A 3-slot
  inbox/outbox message queue with ACK retry (300 ms window, up to 3 retries)
  mirrors the Duco protocol. The driver and protocol state machine live in
  `lib/Duco/` (based on
  [arnemauer/Ducobox-ESPEasy-Plugin](https://github.com/arnemauer/Ducobox-ESPEasy-Plugin)).
- **Join attempt.** On boot (after `AUTO_JOIN_DELAY_S`) or on the `duco/join`
  MQTT topic, the firmware runs a multi-stage join handshake and re-sends it
  every `AUTO_JOIN_RETRY_S`. The Ducobox never acknowledged the join.
- **Power meter.** The phototransistor signal is read on A0 with hysteresis
  (rising > 0.7, falling < 0.3 of full scale). Each LED pulse is one meter
  impulse; instantaneous watts = `3600 / interval_seconds` (1 imp/Wh meter). No
  pulse for 120 s reports 0 W.
- **Display.** Live watts on the TM1637 (kW abbreviation past 9999 W), a dash
  pattern when idle, `nAn` when WiFi is down.
- **MQTT / Home Assistant.** Publishes and subscribes (see below), and pushes
  Home Assistant MQTT-discovery configs so 5 entities appear automatically.

## Engineering story

**Symptom.** The join failed every time with physical access to the mainboard.

**Measurement.** The sniffer receives the Ducobox packets well, so RX,
modulation and frequency are correct.

**Cause.** The join handshake is fully implemented (multi-stage, with ACK retry).
The likely gap: the Ducobox only accepts a join while *it* is in pairing mode,
and that window has to line up with the gateway's join burst
(`AUTO_JOIN_DELAY_S`, default 5 s) — timing that was never reliably hit.

**Fix.** None for Duco. Sending commands needs a completed join, so control
stayed out of reach. The project was shelved once an RF-switch parameter-mode
workaround solved the actual goal (de-heating the room).

**What stays open.** The pairing timing and a successful join were never
reached. See [docs/mqtt-and-config.md](docs/mqtt-and-config.md) for topics and
setup.

## Build / run

PlatformIO:

```bash
# USB
pio run -e d1_mini -t upload
pio device monitor -b 115200

# OTA (set --auth in platformio.ini to your OTA password first)
pio run -e d1_mini_ota -t upload
```

> The OTA password in `platformio.ini` is a placeholder (`YOUR_OTA_PASSWORD`).
> Set it to match `OTA_PASSWORD` in `secrets.h` for OTA to authenticate.

WiFi + OTA credentials live in `include/secrets.h`, which is not committed:

```bash
cp include/secrets.example.h include/secrets.h
```

## Repo layout

```
src/main.cpp        firmware entry point
include/            config.h, secrets template
lib/Duco/           CC1101 driver + Duco protocol state machine
lib/DucoCC1101/     duplicate copy of lib/Duco/
platformio.ini      PlatformIO environments (d1_mini, d1_mini_ota)
```

## Limits and open items

- The Duco join / pairing never completed here, so the firmware never sent
  ventilation commands.
- `lib/Duco/` and `lib/DucoCC1101/` are duplicate copies of the same driver.
- Static IP `<static-ip>` and MQTT broker `<broker-ip>` are hardcoded for a
  private LAN — change them for your network.
- `config.h` comment says "1 imp/Wh"; confirm your meter's impulse constant and
  adjust the watt formula if it differs.
- OTA password must match between `secrets.h` (firmware) and `platformio.ini`
  (uploader).

## Credits

Duco RF driver/protocol adapted from
[arnemauer/Ducobox-ESPEasy-Plugin](https://github.com/arnemauer/Ducobox-ESPEasy-Plugin).

## License

The LICENSE file says MIT License. Personal/reference project.
