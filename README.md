<h1 align="center">Argus Firmware</h1>

<p align="center">Firmware for the <a href="https://flipper.net">Flipper Zero</a>, built on the official one, that measures more<br>
and hands its data to real tools.</p>

<p align="center">
  <a href="#install-it">Install it</a> ·
  <a href="docs/FEATURES.md">Everything it adds</a> ·
  <a href="docs/BUILDING.md">Build it</a> ·
  <a href="https://github.com/Artifex-Technologies/Argus_App">The desktop app</a>
</p>

<p align="center">
  <a href="https://github.com/Artifex-Technologies/Argus_Firmware/actions/workflows/argus_build.yml"><img src="https://github.com/Artifex-Technologies/Argus_Firmware/actions/workflows/argus_build.yml/badge.svg" alt="Argus build"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-blue.svg" alt="License"></a>
</p>

<p align="center"><img src="docs/pictures/menu.png" width="860" alt="Argus Firmware's main menu, a grid of tiles, shown by the Argus desktop app"></p>

**Apps from the official catalog go on working,** and so does qFlipper. The way back to the official firmware is always open. It is
for devices and systems you are allowed to test.

> Argus is unofficial: not affiliated with, endorsed by, or supported by Flipper Devices Inc. Please report bugs here, not to them.

## What it adds

| App | What it does |
| --- | --- |
| Grid menu | Tiles instead of the long list |
| RSSI | A live meter for the strength of sub-GHz signals, with a log |
| MFKey | Recovers MIFARE Classic keys from what *Detect Reader* recorded |
| BLE Kit | Bluetooth beacons, to see how devices nearby react |
| Radar | Shows up to three people from an HLK-LD2450 radar sensor |
| Wi-Fi Scanner | Lists networks nearby, with the Wi-Fi devboard |
| Jammer Detect, Cerberus, NFC Canary, Specter | Only listen: they warn of jamming, replays, and hidden readers |

Radar needs its sensor, and the Wi-Fi Scanner needs the devboard with Marauder on it:
[how to connect them](docs/FEATURES.md#hardware-notes).

## Install it

1. Take the newest `flipper-z-f7-update-ARG-….tgz` from the [Releases page](https://github.com/Artifex-Technologies/Argus_Firmware/releases),
   and check it with `sha256sum -c --ignore-missing SHA256SUMS`.
2. Connect the Flipper and open qFlipper or [Argus](https://github.com/Artifex-Technologies/Argus_App).
3. Choose *Install from file* and pick the `.tgz`.

Your level, settings, and pairings stay, in both directions. To go back, install the official release from qFlipper or
[lab.flipper.net](https://lab.flipper.net).

## Good to know

- `ARG-1.5.1r3` means the third Argus release on top of Flipper's 1.5.1.
- Data reaches the computer through the card's files. Live streaming over Bluetooth is not built yet.
- The `.dfu` file is for a Flipper that no longer starts. For everything else take the `.tgz`.

## More

| | |
| --- | --- |
| Other ways to install, versions, following upstream | [Building](docs/BUILDING.md) |
| Why it is made this way | [Design](docs/DESIGN.md) |
| For other programs | [Contracts](docs/CONTRACTS.md) |
| A Flipper that does not start | [Recovery](documentation/KeyCombo.md) |

<details>
<summary><b>The Artifex Ecosystem</b></summary>

| Component | Role |
| --- | --- |
| **Argus Firmware** | this repo — runs on the Flipper Zero |
| **[Argus App](https://github.com/Artifex-Technologies/Argus_App)** | desktop control app (qFlipper fork, Qt 6) |
| **[LykanOS](https://github.com/Artifex-Technologies/LykanOS)** | Arch-based security distro hosting the app and Sarina |
| **[Sarina](https://github.com/Artifex-Technologies/Sarina)** | local-model agent that reads captures through Argus App's control API |

</details>

## Credit

This is a fork of the [official Flipper Zero firmware](https://github.com/flipperdevices/flipperzero-firmware) under the
[GNU GPLv3](LICENSE). All credit for the platform, the system, and the application framework goes to
[Flipper Devices](https://flipper.net). Flipper Zero is a trademark of Flipper Devices Inc.; it is used here only to say which device
this firmware runs on.
