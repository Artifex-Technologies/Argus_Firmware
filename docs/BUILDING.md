# Building, installing and checking Argus Firmware

The short version is the [README](../README.md).

## A release's files

- `flipper-z-f7-update-ARG-<version>.tgz` — the update package. Install it
  with qFlipper or [Argus App](https://github.com/Artifex-Technologies/Argus_App):
  connect the Flipper, choose *Install from file*, pick the `.tgz`.
- `flipper-z-f7-full-ARG-<version>.dfu` — the raw firmware image, for
  recovery through DFU mode only. It holds no SD-card resources, so prefer
  the `.tgz`.
- `SHA256SUMS` — check your download with `sha256sum -c SHA256SUMS`.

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

Release artifacts land in `dist/f7-C/`, debug in `dist/f7-D/`. The first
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
name while it is being worked on: every build reads `ARG-1.5.1r2` until `r3`
is tagged. A new upstream release restarts at `r1` (`ARG-1.5.2r1`). To tell
two builds of the same revision apart, use `firmware.commit.hash`.

## Staying in sync with upstream

`upstream` is configured fetch-only, so this fork never pushes to Flipper
Devices' repositories.

```shell
git remote add upstream https://github.com/flipperdevices/flipperzero-firmware.git
git remote set-url --push upstream no_push
git fetch upstream --tags
git merge 1.5.1          # merge official release tags, not upstream/dev
```

Merging release tags keeps the firmware API identical to the stock release,
so apps from the official catalog keep installing.

This repository's own history was restarted. Upstream's fork point
(`7f0b6e1c`) is recorded as an ancestor, so merges are ordinary three-way
merges. Use `git log --first-parent` to see only Argus commits. After merging
a new upstream release, update `UPSTREAM_VERSION` in `scripts/version.py` by
hand.

## How it is tested

Every push builds the release update package with `fbt` in the `Argus build` workflow and checks
that the update package and the firmware image came out under the right version name. Flipper's own unit-test and
updater workflows need their self-hosted runners and a real Flipper, so they stay manual. `ARG-1.5.1r2` was installed on a real Flipper and checked over the
serial console, which read:

```
firmware.version     : ARG-1.5.1r2
firmware.origin.fork : Argus
firmware.api         : 88.2      (same as upstream, so official catalog apps install)
radio.alive          : true
enclave.valid        : true
```

Every push to `main` is also built by GitHub Actions
([`argus_build.yml`](../.github/workflows/argus_build.yml)); the run's
artifact holds the same files for that commit.

## Documentation

- [DESIGN.md](DESIGN.md) — architecture decisions and hardware constraints
- [CLAUDE.md](../CLAUDE.md) — build, rules and the pitfalls that cost real time
- [CONTRACTS.md](CONTRACTS.md) — what the desktop app and other projects rely on
- [Flipper Build Tool](../documentation/fbt.md) — building, flashing, debugging
- [Applications](../documentation/AppsOnSDCard.md),
  [Application Manifest](../documentation/AppManifests.md) — developing apps
- [Hardware combos and Un-bricking](../documentation/KeyCombo.md) — recovery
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
