**English** · [繁體中文](mqtt-and-config.zh-TW.md)

# MQTT topics, configuration and hardware

Setup details for the Duco RF Gateway + Power Monitor. See [README](../README.md)
for the project overview and status.

## MQTT topics

**Published**

| Topic | Payload | Cadence |
|-------|---------|---------|
| `power/watts` | instantaneous watts | ~5 s |
| `power/total_kwh` | cumulative energy | ~60 s |
| `duco/mode` | current ventilation mode | on change |
| `duco/joined` | join state + addr/networkId (retained) | on join |

**Subscribed**

| Topic | Action |
|-------|--------|
| `duco/set` | set ventilation mode |
| `duco/join` | trigger an RF join attempt |
| `display/set` | turn the TM1637 on/off |

Home Assistant discovery (`homeassistant/*`) registers: Ventilation Mode
(select), Duco Status (binary_sensor), Power Usage (sensor), Total Energy
(sensor), Display Power (switch) — 5 entities.

## Configuration

- **`include/config.h`** — pins, power-meter thresholds, Duco device address /
  network ID, radio TX power, MQTT host/port, static IP.
- **`include/secrets.h`** — WiFi + OTA credentials. **Not committed.** Copy the
  template and fill in your own:

  ```bash
  cp include/secrets.example.h include/secrets.h
  ```

First-boot Duco fields: leave `DUCO_DEVICE_ADDRESS = 0`; on a successful join the
firmware prints + publishes the assigned address and network ID, which you then
paste into `config.h` and reflash. (In practice the join never succeeded here.)

## Hardware

| Item | Detail |
|------|--------|
| MCU | Wemos D1 Mini (ESP8266 @ 160 MHz) |
| Radio | CC1101 868 MHz transceiver (SPI) |
| Display | TM1637 4-digit 7-segment |
| Power sense | Phototransistor over the meter's impulse LED, into A0 (ADC) |

### Pin map (D1 Mini)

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
