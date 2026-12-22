**English** · [繁體中文](mqtt-and-config.zh-TW.md)

# MQTT topics, configuration and hardware

Setup details for the Duco RF Gateway + Power Monitor. See [README](../README.md) for the project overview and status.

## MQTT topics

**Published**

| Topic | Payload | When |
|---|---|---|
| `power/watts` | instantaneous watts | every 5 s |
| `power/total_kwh` | energy since boot, retained | every 60 s |
| `duco/status` | `online` / `offline` (last will), retained | on connect and disconnect |
| `duco/mode` | ventilation mode, retained. Stays at the default `auto` until a join succeeds | after each received radio packet |
| `duco/joined` | `addr=... nid=...`, retained | on a successful join (never seen here) |
| `display/state` | `ON` / `OFF`, retained | on connect and on change |

**Subscribed**

| Topic | Action |
|---|---|
| `duco/set` | `auto`, `low`, `medium`, `high` |
| `duco/join` | `start` sends a join packet |
| `display/set` | `ON` turns the display on, anything else turns it off |

Home Assistant discovery (`homeassistant/*`) registers 5 entities: Ventilation Mode (select), Duco Status (binary_sensor), Power Usage (sensor), Total Energy (sensor) and Display Power (switch). Total Energy starts again from 0 after a reboot.

## Configuration

- **`include/config.h`**: pins, power-meter thresholds, Duco device address and network ID, radio TX power, MQTT host and port.
- **`src/main.cpp`**, `connectWifi()`: static IP, gateway and DNS. The `STATIC_*` macros in `config.h` are not used.
- **`include/secrets.h`**: WiFi and OTA credentials, not committed. Copy the template:

  ```bash
  cp include/secrets.example.h include/secrets.h
  ```

On first boot leave `DUCO_DEVICE_ADDRESS = 0`. After a successful join the firmware prints and publishes the assigned address and network ID; you paste them into `config.h` and reflash. (The join never succeeded here.)

## Hardware

| Item | Detail |
|------|--------|
| MCU | Wemos D1 Mini (ESP8266 @ 160 MHz) |
| Radio | CC1101 868 MHz transceiver (SPI), transmit power `0xC1` (10.3 dBm) |
| Display | 3-digit 7-segment module driven through the TM1637 library |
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
