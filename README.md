# Argus Firmware

[![Argus build](https://github.com/Artifex-Technologies/Argus_Firmware/actions/workflows/argus_build.yml/badge.svg)](https://github.com/Artifex-Technologies/Argus_Firmware/actions/workflows/argus_build.yml)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)

Custom [Flipper Zero](https://flipper.net) firmware, forked from the
[official flipperzero-firmware](https://github.com/flipperdevices/flipperzero-firmware).

> Fork of the official Flipper Zero firmware, licensed under the
> [GNU GPLv3](/LICENSE). All credit for the original platform, OS and
> application framework goes to [Flipper Devices](https://flipper.net).

> **Unofficial.** Argus is an independent project. It is not affiliated with,
> endorsed by or supported by Flipper Devices Inc. Do not report Argus bugs
> to Flipper Devices.

## Download

Prebuilt release packages are on the
[Releases page](https://github.com/Artifex-Technologies/Argus_Firmware/releases).
Each release has:

- `flipper-z-f7-update-ARG-<version>.tgz` — the update package. Install it
  with qFlipper or [Argus App](https://github.com/Artifex-Technologies/Argus_App):
  connect the Flipper, choose *Install from file*, pick the `.tgz`.
- `flipper-z-f7-full-ARG-<version>.dfu` — the raw firmware image, for
  recovery through DFU mode only. It holds no SD-card resources, so prefer
  the `.tgz`.
- `SHA256SUMS` — check your download with `sha256sum -c SHA256SUMS`.

Going back to stock firmware is always possible: install the official
release from qFlipper or [lab.flipper.net](https://lab.flipper.net).
Your settings, level and pairings survive both ways (see *Installing*).

**How it is tested.** Every push builds the release update package with `fbt` in the `Argus build` workflow and checks
that the update package and the firmware image came out under the right version name. Flipper's own unit-test and
updater workflows need their self-hosted runners and a real Flipper, so they stay manual. The release named in *Status*
below was installed on a real Flipper and checked over the serial console; that section shows what the check read.

Every push to `main` is also built by GitHub Actions
([`argus_build.yml`](/.github/workflows/argus_build.yml)); the run's
artifact holds the same files for that commit.

## Part of the Artifex ecosystem

| Component | Role |
| --- | --- |
| **Argus Firmware** | this repo — runs on the Flipper Zero |
| **[Argus App](https://github.com/Artifex-Technologies/Argus_App)** | desktop control app (qFlipper fork, Qt 6) |
| **[LykanOS](https://github.com/Artifex-Technologies/LykanOS)** | Arch-based security distro hosting the app and Sarina |
| **[Sarina](https://github.com/Artifex-Technologies/Sarina)** | local-model agent that reads captures through Argus App's control API |

The device stays fully usable from **stock qFlipper** — that is a hard
requirement. Argus App is the primary client and adds capability on
top, but the official flash and update paths must keep working.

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
  [docs/DESIGN.md](/docs/DESIGN.md).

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

## Status

The current release is **`ARG-1.5.1r3`**, based on Flipper's 1.5.1 release.
It builds cleanly and installs through qFlipper. The revision before it, checked
on hardware:

```
firmware.version     : ARG-1.5.1r2
firmware.origin.fork : Argus
firmware.api         : 88.2      (same as upstream, so official catalog apps install)
radio.alive          : true
enclave.valid        : true
```

`main` is ahead of the releases: it also holds Flipper's development branch up
to commit `17eb22ca` (2026-12-16, 36 commits since 1.5.1 branched off), which
brings the firmware API to 88.5. It builds, but it has not been installed on a
Flipper yet and is in no release. It still calls itself `ARG-1.5.1r3`, like the
release; `firmware.commit.hash` tells them apart.

### What's built in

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

### Hardware notes

- **Wi-Fi devboard**: flash it with Marauder's *Flipper Zero WiFi Dev Board*
  build. Marauder v1.19 removed the `scanap` command, so older companion
  apps show an empty scan. The built-in Wi-Fi Scanner uses `scanall`.
- **LD2450**: wire 5V to pin 1, GND to pin 8, and TX/RX crossed to 13/14 or
  15/16. Choose the pins in Radar → Settings. The sensor ships with its own
  Bluetooth switched on, and Radar can turn it off.

## Requirements

- Linux (x86_64) with Git, which is the primary development platform
- macOS 12+ with Command Line tools (x86_64, arm64)
- Windows 10+ with PowerShell and Git (x86_64)

The Flipper Build Tool (`fbt`) downloads the ARM toolchain automatically on
first run. `git` must be on `PATH`, because the build stamps its version from
git. On Windows a missing git shows up as an opaque `FileNotFoundError` from
inside SCons.

On Linux, your user needs access to the Flipper's serial port. Install the
udev rules from Argus App (`setup_rules.sh`).

## Cloning

```shell
git clone --recursive https://github.com/Artifex-Technologies/Argus_Firmware.git
```

## Building

```shell
./fbt                                                  # debug firmware
./fbt COMPACT=1 DEBUG=0 updater_package                # release update package
DIST_SUFFIX=ARG-1.5.1r2 ./fbt COMPACT=1 DEBUG=0 updater_package   # as the releases are named
```

Release artifacts land in `dist/f7-C/`, debug in `dist/f7-DC/`. The first
run downloads the toolchain into `toolchain/`.

## Installing

**Via the desktop app** — in qFlipper (or Argus App), choose
*Install from file* and select
`dist/f7-C/flipper-z-f7-update-<suffix>.tgz`.

**Over USB from a shell**: close the desktop app first, or the serial port is
busy.

```shell
./fbt COMPACT=1 DEBUG=0 flash_usb_full   # firmware + SD resources (recommended)
./fbt flash_usb                          # firmware only (faster, for iterating)
```

Prefer `flash_usb_full`. Some apps live on the SD card rather than in the
firmware image. The stock GPIO app is one of them, and that is where the Wi-Fi
Scanner entry is. A firmware-only flash leaves those apps at their old version.

**Your dolphin's level, XP and settings survive updates.** The updater backs
up internal storage before flashing and restores it afterwards. On current
firmware that storage also lives on the SD card, which a flash does not
touch. That holds for every path here except replacing or wiping the SD
card.

**From the SD card** — copy `dist/f7-C/f7-update-<suffix>/` to `/ext/update/`
on the card and run it from the Flipper's file browser.

**With an in-circuit debugger** — `./fbt flash`.

## Verifying an Argus build

With the desktop app closed, over the serial console:

```
info device
```

`firmware.origin.fork: Argus` distinguishes this from stock firmware.

### Version numbers

`ARG-1.5.1r2` reads as **ARG**, then the upstream Flipper release this is
based on (**1.5.1**), then our revision of it (**r2**). A revision keeps its
name while it is being worked on: every build reads `ARG-1.5.1r3` until `r4`
is tagged. A new upstream release restarts at `r1` (`ARG-1.5.2r1`). Commits
merged from Flipper's development branch have no release number, so they do not
change the name. To tell two builds of the same revision apart, use
`firmware.commit.hash`.

## Staying in sync with upstream

`upstream` is configured fetch-only, so this fork never pushes to Flipper
Devices' repositories.

```shell
git remote add upstream https://github.com/flipperdevices/flipperzero-firmware.git
git remote set-url --push upstream no_push
git fetch upstream --tags
git merge upstream/dev   # or a release tag
```

Merged so far: the 1.5.1 release, then the development branch up to `17eb22ca`.
The firmware API is therefore ahead of the stock release (88.5, stock is 88.2).
Upstream only added functions in between, so apps built for the stock release
still load, but a few go wrong until they are built again. **NFC Magic from the
official catalog crashes the Flipper on it.** Which ones, why, and what to check
before such a merge is in [docs/DESIGN.md](/docs/DESIGN.md).

This repository's own history was restarted. Upstream's fork point
(`7f0b6e1c`) is recorded as an ancestor, so merges are ordinary three-way
merges. Use `git log --first-parent` to see only Argus commits. After merging
a new upstream release, update `UPSTREAM_VERSION` in `scripts/version.py` by
hand.

## Documentation

- [docs/DESIGN.md](/docs/DESIGN.md) — architecture decisions and hardware constraints
- [CLAUDE.md](/CLAUDE.md) — build, rules and the pitfalls that cost real time
- [docs/CONTRACTS.md](/docs/CONTRACTS.md) — what the desktop app and other projects rely on
- [Flipper Build Tool](/documentation/fbt.md) — building, flashing, debugging
- [Applications](/documentation/AppsOnSDCard.md),
  [Application Manifest](/documentation/AppManifests.md) — developing apps
- [Hardware combos and Un-bricking](/documentation/KeyCombo.md) — recovery
- Upstream [Developer Documentation](https://developer.flipper.net/flipperzero/doxygen)
  still applies to most of the codebase

## Project structure

- `applications`        - Applications and services used in firmware
- `applications_user`   - Argus applications live here (`ble_toolkit`, `rf_monitor`, `mfkey`, `ld2450_radar`, `wifi_scanner`, and the imported detectors `subghz_jammer_detect`, `cerberus`, `nfc_canary`, `specter`)
- `assets`              - Assets used by applications and services
- `documentation`       - Documentation generation system configs and input files
- `furi`                - Furi Core: OS-level primitives and helpers
- `lib`                 - Our and 3rd party libraries, drivers, tools and etc...
- `site_scons`          - Build system configuration and modules
- `scripts`             - Supplementary scripts and various python libraries
- `targets`             - Firmware targets: platform specific code

## Notices

Flipper Zero is a trademark of Flipper Devices Inc.; it is used here only to
say which device this firmware runs on.
