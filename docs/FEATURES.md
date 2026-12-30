# What Argus Firmware adds, in full

The short version is the [README](../README.md).

## What is built in

| Where | App | What it does |
| --- | --- | --- |
| Main menu | **Wii-style grid menu** | 3×2 tile grid, replacing the stock vertical list |
| Main menu | **BLE Kit** | Bluetooth advertising: an identity beacon, two Apple Continuity pairing-popup modes for device-awareness testing, and an AirTag advertisement emulator with trigger sounds. Advertising only, because this BLE stack has no scanning role. |
| Main menu | **RSSI** | Live sub-GHz signal meter with peak hold and a scrolling graph. Switches between the internal and an external CC1101, and logs CSV to `/ext/rf_monitor/`. |
| Main menu | **MFKey** | Recovers MIFARE Classic keys from nonces captured by NFC → Detect Reader. Recovered keys go to the user dictionary. |
| Main menu | **Radar** | Display for an HLK-LD2450 mmWave sensor: up to 3 people as dots with trails, a target list, and 3 m / 6 m zoom. Has a demo mode that runs without the sensor, and logs CSV to `/ext/ld2450/`. |
| GPIO → | **Wi-Fi Scanner (ESP32)** | Lists nearby networks through the Marauder devboard: signal, channel, encrypted or open, and connected devices. Passive. Logs CSV to `/ext/wifi_scan/`. |

Also included, installed to the SD card with each update (**Apps** menu):

| Folder | App | What it does |
| --- | --- | --- |
| Apps → Sub-GHz | **Sub-GHz Jammer Detect** | Watches 315/433/868/915 MHz and alerts on a sustained carrier (jamming) |
| Apps → Sub-GHz | **Cerberus** | Passive RF watchdog: flags jamming, burst floods and replay-like repetition |
| Apps → NFC | **NFC Canary** | Alarms when a reader energises the Flipper (skimming detection) |
| Apps → NFC | **Specter** | 13.56 MHz bug sweep: senses active NFC fields nearby |

All four only listen, and they are MIT-licensed by their authors (credited in
each app's folder).

The NFC system dictionary is also extended to 4,479 MIFARE Classic keys
(the union of Unleashed's and Momentum's), so more cards dump completely and
emulate.

Not shipped yet: the live Bluetooth streaming to LykanOS described above.
Today the Argus App pulls the apps' CSV capture files off the SD card over the
standard RPC storage link instead.

## Hardware notes

- **Wi-Fi devboard**: flash it with Marauder's *Flipper Zero WiFi Dev Board*
  build. Marauder v1.19 removed the `scanap` command, so older companion
  apps show an empty scan. The built-in Wi-Fi Scanner uses `scanall`.
- **LD2450**: wire 5V to pin 1, GND to pin 8, and TX/RX crossed to 13/14 or
  15/16. Choose the pins in Radar → Settings. The sensor ships with its own
  Bluetooth switched on, and Radar can turn it off.

## Goals

- **Instrumentation over novelty.** Get RF, NFC, 125 kHz RFID and BLE data
  off the device and into real tools — RF analyzers, Wireshark, and Sarina —
  rather than only viewing it on a 128×64 screen.
- **Capability in the firmware.** Features are built into the image rather
  than loaded as separate SD-card applications, so they are always present and
  can use internal APIs.
- **Stay current with upstream.** Flipper ships releases regularly; absorbing
  them must stay cheap. This is reconciled with the point above by *adding
  directories rather than editing upstream files* — see
  [DESIGN.md](DESIGN.md).

### Hardware

Supported directly by the Flipper: sub-GHz (CC1101), NFC, 125 kHz RFID, BLE,
infrared, iButton, GPIO.

Via external hardware on the GPIO header:

- **Wi-Fi**: the Flipper has no Wi-Fi radio. The official Wi-Fi devboard
  (ESP32-S2) running [ESP32 Marauder](https://github.com/justcallmekoko/ESP32Marauder)
  connects over UART (pins 13/14).
- **mmWave radar**: an HLK-LD2450 24 GHz sensor, over UART (pins 13/14 or
  15/16).
- **Extended sub-GHz range**: an external CC1101 module is supported by
  `applications/drivers/subghz/cc1101_ext` and selectable at runtime.

### Streaming

Telemetry is intended to reach LykanOS over **Bluetooth**. The RPC
layer is transport-agnostic, so the same protobuf session runs over USB or
BLE. The BLE serial link tops out somewhere around **5–30 KB/s**, which is
the governing design constraint: the device emits decoded events and decimated
samples, never raw radio data.

Features are tiered accordingly — **USB-only** for bulk capture retrieval,
file sync and high-rate sampling; **either transport** for control, device
info, decoded events and telemetry. A USB-only feature refuses a Bluetooth
session outright rather than degrading silently.

## With other programs

The device stays fully usable from **stock qFlipper** — that is a hard
requirement. Argus App is the primary client and adds capability on
top, but the official flash and update paths must keep working.
