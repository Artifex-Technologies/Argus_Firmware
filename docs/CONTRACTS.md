# Contracts

What other projects may rely on from Argus firmware. One section per contract. A change that another project must follow
goes through that project's owner first; the wire format is never changed on our side alone.

## The RPC wire format (`assets/protobuf/`)

The protobuf RPC over USB CDC or the BLE serial service, tracking `flipperdevices/flipperzero-protobuf` as a submodule:
storage, system, gui, gpio, application, desktop, property. There is no `subghz`, `nfc` or `rfid` proto, and none is added:
a new top-level message would break stock qFlipper. Data that a running app streams to the host goes through
`DataExchangeRequest` (`application.proto`, bidirectional bytes), the same over USB and BLE.
Used by: Argus_App (the Qt app and the Rust port in `argus-tools/crates/flipper-rpc`), stock qFlipper, Sarina (through
Argus_App's API).

## The firmware API version and exported symbols (`targets/f7/api_symbols.csv`)

API 88.5: the stock release's 88.2 (1.5.1) plus what upstream's development branch added up to `17eb22ca`. Nothing is removed
and we add nothing of our own, so official catalog apps (the iOS app installs from there too) still load. Loading is not
working: some need a build made for 88.5, and the catalog's NFC Magic crashes until it has one ([DESIGN.md](DESIGN.md) says
why and which). The releases up to `ARG-1.5.1r3` have 88.2.
Used by: Argus_App's app compatibility check (its `argus-tools/data/`, generated from this file with
`sh argus-tools/data/gen_api_symbols.sh targets/f7/api_symbols.csv`); when the version or the symbols change, Argus_App
regenerates it.

## The update package

`flipper-z-f7-update-<tag>.tgz` with its `update.fuf` manifest, and the full `flipper-z-f7-full-<tag>.dfu`, with `SHA256SUMS`,
on GitHub releases tagged `ARG-<upstream>r<N>`. qFlipper's "Install from file" and Argus_App's update from a file take the
`.tgz`. Used by: Argus_App, qFlipper.

## `device_info` and the version string

Over serial (with the desktop app closed): `firmware_version` is `ARG-<upstream>r<N>` (for example `ARG-1.5.1r2`; no `+N`
suffix, a build in development keeps its revision; `<upstream>` is the newest Flipper release merged, also when commits of its
development branch are merged on top), `firmware_commit` tells builds apart, `firmware_origin_fork` is `Argus`,
`firmware_origin_git` is this repository. Used by: Sarina's `chymaera-device-info` check, Argus_App (it warns before official
firmware replaces a fork, from `firmware.origin.fork`).

## Capture files on the SD card

What first-party apps write for the desktop to pull (Argus_App's `capture.pull` / `pull-all` reads them over RPC storage):

| Folder | File | Written by |
| --- | --- | --- |
| `/ext/rf_monitor/` | `rssi_<tick>.csv` | RF Monitor |
| `/ext/wifi_scan/` | `scan_<tick>.csv` | Wi-Fi Scanner (GPIO > Wi-Fi Scanner, through the ESP32 Marauder board) |
| `/ext/ld2450/` | `radar_<tick>.csv`, header `tick_ms,target,x_mm,y_mm,speed_cm_s,resolution_mm` (one row per present target per frame, target 1-3, integers; `y` out from the sensor, positive speed moving away) | Radar |
| `/ext/nfc/` | `.mfkey32.log`, `.nested.log` (reader nonces), `assets/mf_classic_dict_user.nfc` (recovered keys) | NFC's Detect Reader, MFKey |

## The link to the host

- **USB:** VID `0483`, PID `5740` (udev rules: `installer-assets/udev/42-flipperzero.rules` in Argus_App). `usb_cdc_dual` gives a
  second CDC channel for bulk data beside the CLI/RPC on channel 0.
- **BLE:** the Flipper is a peripheral with a serial service carrying the same RPC; pairing shows a PIN on the device screen
  that must be confirmed (bonding on). Budget: 243 bytes per notification, about 5-30 KB/s: decoded events and small streams
  only, never raw IQ or full captures.
- **Transport tiers:** a USB-only feature refuses a BLE session with an explicit error, never a slow crawl.
Used by: Argus_App, Sarina (its ingest assumes the BLE budget as a hard cap).
