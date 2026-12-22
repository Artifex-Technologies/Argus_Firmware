# Argus firmware: design and the reasons behind it

Why things are built the way they are. The rules a session needs every time are in [CLAUDE.md](../CLAUDE.md); this is the
longer reasoning, the measurements and the worked examples behind them.

## Capability lives in the firmware — but additively

The maintainer's decision is that capability belongs **in the firmware image**,
not in separately-loaded FAPs on the SD card. Built-in apps are always
present, start faster, and can use internal APIs that external apps cannot.
That is a product decision; do not relitigate it.

The rebaseability requirement is still real — upstream ships releases
regularly and this fork must absorb them — so the two are reconciled by
*where* code goes, not by keeping the firmware thin:

**Add directories; do not edit upstream files.** New code belongs in its own
directory under `applications/` with its own `application.fam`. A new
directory can never produce a merge conflict. Registering it costs one line in
an app-set list, and app sets are declared with
`apptype=FlipperAppType.METAPACKAGE` manifests plus `FIRMWARE_APPS` in
`fbt_options.py` — both tiny, easily-reconciled conflict surfaces.

**Touching `furi/`, `targets/`, or existing `applications/` subtrees is the
expensive path.** Every line changed there is a future hand-resolved conflict,
possibly under pressure when a security fix lands upstream. When such a patch
is genuinely unavoidable, keep it as a **small, isolated, well-commented
commit** rather than folding it into a larger change, so it can be re-applied
or dropped independently. The Qt fix in `Argus_App` (`d8dd8d4`) is the
pattern: one concern, one commit, explains *why*.

### The flash budget, and SD-card apps built from this repo

"Capability in the image" has a hard physical limit. Measured 2026-12-22 on
the release build (`scripts/fwsize.py free <firmware.elf>`): the firmware is
814 KB and the BLE copro stack starts at `0x080D7000` (860 KB), so **real
headroom is only 46 KB** (63 KB before upstream's development branch was
merged). The build's `.free_flash` figure (210 KB) ignores the copro region
and overstates it. That is room for one or two more mid-size built-in apps,
not a toolset. Upstream's CI fails a build with less than 8 KB left.

So the bulk of capability ships as **`EXTERNAL` apps (FAPs) built from this
repo**, not loaded ad hoc. fbt files them under `/ext/apps/<fap_category>/`
in the update package's resources, and `flash_usb_full` or qFlipper
installs them with every update. Because they are built against this tree's
SDK, they always match the firmware's API. Keep the API compatible with the
stock release (same major version, nothing removed), so the official catalog
and the iOS app keep working alongside them.

Rules for importing third-party apps from the fork firmwares:
- **Defensive, analysis and own-device tools only.** No jammers, BLE spam
  or crash payloads, Wi-Fi deauth or captive portals, brute-forcers, relay
  attacks, fuzzers, or mousejacking. That is the same line BLE Kit draws.
  Bulk imports of attack-adjacent tooling were tried and abandoned
  (2026-10-24). Work in small, clearly defensive batches.
- **Check before importing:** licence (MIT/BSD/GPL-compatible; keep the
  notice), that it does not transmit if it claims to be passive, and that
  every symbol the `.fap` imports is in `targets/f7/api_symbols.csv` (`nm -u`
  against the `+` entries).
- **Commit the authors' code unmodified first, then Argus fixes as a
  separate commit,** so our changes stay reviewable and re-appliable when
  the upstream app updates. Record the source repo, commit and licence in
  the import commit.
- Where two forks carry the same kind of app, take the most stable one as
  the base and fold in the useful features from the others. Do not ship
  duplicates.

Imported so far, under `applications_user/`: `subghz_jammer_detect`,
`cerberus`, `nfc_canary`, `specter` (passive detectors, MIT).

## The main menu

The Argus main menu is a Wii-style 3x2 tile grid, implemented in
`applications/services/gui/modules/menu_wii.c`. It is a **new module**, not a
patch to the stock `menu.c`, which is left untouched and continues to merge
cleanly from upstream.

This was possible because `menu_alloc()` has exactly one caller —
`applications/services/loader/loader_menu.c`, the main menu — and the module's
API is only six functions. Everything else in the firmware uses `submenu_*`, a
different module. So `menu_wii.*` mirrors that six-function API and
`loader_menu.c` changes by nine lines (an include, a struct field type, and
the call sites).

Momentum implements its nine menu styles by rewriting `menu.c` from 279 lines
to 1037 and coupling it to `momentum_settings`. Porting that wholesale would
have put a 4.6x-rewritten core file permanently in conflict with upstream. The
Wii rendering and navigation logic here is adapted from that implementation
(also GPLv3), but only the Wii case, and with no settings dependency.

Deliberate omissions, both to avoid patching a second core file: labels are
centre-aligned and clipped rather than scrolled, since
`elements_scrollable_text_line_centered` is a Momentum addition to
`elements.c`; and there is no 12/24-hour clock header.

Up and Down toggle between the two rows of a column; Left and Right step by
column. Navigation is guarded against a single-item grid, where the row-toggle
arithmetic would otherwise underflow `size_t`.

## Porting from the reference firmwares

Unleashed, Momentum and RogueMaster are kept locally (outside this repo) as
reference. The snippet below dates from the Windows era; use `grep` on Linux. **Port deliberately, feature by feature — do not bulk-import.** The
standard is that this firmware works near-flawlessly, and every imported core
patch is a place where an upstream merge can break it.

Evaluate a feature before committing to it. Find its symbol, then count how
much of it lands in core:

```powershell
# additive surface (new files) vs core surface (edits to upstream files)
Select-String -Path "$REF\lib\<feature>\*" -Pattern "<symbol>" -List
foreach ($f in @("furi\flipper.c","applications\services\gui\canvas.c")) {
  (Select-String -Path "$REF\$f" -Pattern "<symbol>").Count
}
```

### Worked example: Momentum asset packs (the DSi theme)

Measured, so the tradeoff is concrete:

- **The DSi theme itself is data, not code** — an asset pack of images living
  on the SD card. It is not in the Momentum source tree at all.
- The **engine** is mostly additive: `lib/momentum/asset_packs.*` (~9 KB).
- But it **couples to Momentum's own settings system**
  (`lib/momentum/settings.*`, ~10 KB) and to `core/dangerous_defines.h`, a
  Momentum addition for mutating `const` icon structs at runtime.
- And it patches four core files: `furi/flipper.c` (5 lines),
  `applications/services/gui/canvas.c` (7, in the icon/font lookup hot path),
  `icon_animation.c` (2), `applications/services/loader/loader.c` (11).

So "use the DSi theme" has two very different implementations:

1. **Bake the assets in as the default look** — replace the source images
   under `assets/`. Zero core patches, zero runtime cost, but the theme is
   fixed at build time.
2. **Port the pack engine** — themes become swappable at runtime, at the cost
   of ~25 lines across four core files, plus decoupling from Momentum's
   settings, plus reviewing `dangerous_defines`.

**The distributed pack format decides this, and it favours option 2.**
Inspecting Momentum's shipped `resources.tar.gz`, packs contain only compiled
assets — `.bm` animation frames, `.bmx` static icons, `.u8f` fonts, plus
`meta.txt`/`manifest.txt`. There are **no PNG sources**, and
`scripts/asset_packer.py` is one-way (`convert_bm`, `convert_bmx`, `pack_*`
all go PNG → packed); no unpacker exists.

The firmware build compiles PNGs into the image, so option 1 requires either
the pack author's original PNG sources or a `.bm`/`.bmx` → PNG decoder written
and verified from scratch. Option 2 consumes the shipped format directly.

Choose option 1 only when PNG sources are actually in hand. Otherwise option 2
is the honest route, and it still delivers a fixed house look by shipping the
chosen pack and defaulting to it.

Note also that packs override **icons, animations and fonts** — which is
exactly why the core hooks land in `canvas.c` (icon *and* font lookup) and
`icon_animation.c`. Any port has to cover all three or the theme will be
visibly half-applied.

`upstream` is configured fetch-only (push URL is the literal `no_push`).
Do not push to flipperdevices repos — this is our own public fork.

```bash
git fetch upstream --tags
git merge upstream/dev     # or a release tag. Merge, don't rebase: it keeps the history honest
```

**Merged so far: the 1.5.1 release, then `upstream/dev` up to `17eb22ca`**
(2026-12-16, 36 commits since 1.5.1 branched off). From 2026-10-24 to
2026-12-22 only release tags were merged, because official catalog apps are
built against the release's API version (`Version` in
`targets/f7/api_symbols.csv`) and `dev` runs ahead of it: 1.5.1 is API 88.2,
`dev` is now 88.5. Upstream's crash and memory fixes land on `dev` first. The
price is that some installed apps break without a word: the loader only
compares the major version, and the catalog offers the same 568 apps, all
built for 88.2, for both versions (asked 2026-12-22). `UPSTREAM_VERSION` stays
the newest release merged.

Before merging `dev`, look at two things:

- **`targets/f7/api_symbols.csv`.** A new major version (89.x) stops every
  installed app and the catalog's builds from loading. Wait for the release then.
- **Structs and enum values that apps compile in.** The API version does not
  show that either changed, so an app built before still loads and then goes
  wrong. Between 88.2 and 88.5:
  - `NfcProtocol` got two protocols before its end markers, so
    `NfcProtocolInvalid` went from 13 to 15. **The catalog's NFC Magic (1.15)
    compares with 13 and crashes the Flipper** when it wipes or writes a Gen2
    or plain MIFARE Classic card. Of the catalog's 43 NFC apps only one other
    compares with it, and that one is safe. `LFRFIDProtocolMax` moved too (24
    to 26); the catalog's RFID apps were not looked at.
  - Fields moved in `GapConfig` (`gap.h`) and in `FelicaSystem`, `FelicaArea`
    and `FelicaService` (`felica.h`): an app that brings its own Bluetooth
    profile or reads FeliCa Standard data needs a build made for 88.5.

  The apps in our update package are built for this firmware: install the
  package, not the firmware alone. Compare the types of the two release builds
  (the `.elf` files' debug information) before the next such merge.

Releases fork from `dev`, so merges of either stay three-way. 1.5.1 merged with
zero conflicts, `dev` with one: a workflow change that 1.5.1 already carried.

### Ecosystem survey: what the reference firmwares actually add

Before porting anything, a real diff was taken (not a skim) of each reference
firmware's `applications/` tree against ours:

| Firmware | Apps added over stock |
| --- | --- |
| Momentum | 4 (`ccid_test`, `findmy`, `input_settings_app`, `momentum_app`) |
| Unleashed | 14 (`find_my_flipper`, `gps`, `mfkey`, `menu_styles`, …) |
| RogueMaster | 768 |

Momentum and Unleashed barely add apps of their own — their weight is in core
patches (menu styles, settings, asset packs), already covered above.
RogueMaster's 768 confirms what its README bundle already suggested: mostly
games, single-purpose novelty tools, and apps needing hardware this project
doesn't have. Treat RogueMaster as a reference to search, not a set to import.

**Key finding: none of the three make the Flipper's own radio do BLE
scanning.** Both `findmy` (Momentum) and `find_my_flipper` (Unleashed) are
**emulators** — they broadcast as an AirTag/SmartTag via `extra_beacon`, using
data captured *externally* (an Android phone or ESP32 running someone else's
scanner). They never make the Flipper itself scan. RogueMaster's `ble_scanner`
is not a scanner either — it's a text parser for an **ESP32 Marauder
board's** `scanbt` UART output, matched against Apple OUI prefixes. Every
author independently hit the same wall documented above (no observer/central
role in this BLE stack) and every one of them worked around it by offloading
to external hardware. Real AirTag *detection* (as opposed to emulation) needs a radio that can
scan, such as an ESP32 module on GPIO, not this firmware's BLE stack.

## Bluetooth: BLE Toolkit

`applications_user/ble_toolkit/` is the first Bluetooth-capable app in the
main menu — stock firmware ships a BT service and a Settings page but no
user-facing Bluetooth app at all. Fully additive: one new app directory plus
the one-line app-set registration the policy above already accounts for
(`applications/main/application.fam`, `provides=[...]`), same shape as the
Wii menu's `loader_menu.c` touch.

Built entirely on `furi_hal_bt_extra_beacon_*` (advertising/broadcast only —
see the BLE stack limitation above; this app cannot and does not scan). Four
modes, one shared run screen:

- **Argus Beacon** — a plain identity beacon under company ID `0xFFFF`,
  which the Bluetooth SIG reserves for manufacturer testing. Deliberately not
  impersonating a real vendor.
- **Proximity Pair Popup** and **Nearby Action Popup** — Apple Continuity
  protocol messages (type `0x07` and `0x0F`) that trigger the native
  "AirPods found" / device-setup popups on nearby iOS devices. Every open
  BLE-spam tool implements some form of this; the protocol values are public
  (furiousMAC/continuity, ECTO-1A/AppleJuice).
- **AirTag Emulator** — the same Proximity Pair mechanism, fixed to the AirTag
  model code and "new AirTag" prefix.

**Deliberately not ported:** RogueMaster's `ble_spam` also implements a
`ContinuityTypeCustomCrash` payload — an undocumented frame shape reported to
crash iOS. That is a DoS technique, out of scope, and not present anywhere in
this app.

Modes other than the plain beacon rebuild their payload every 2 seconds while
active (`BLE_TOOLKIT_TICK_PERIOD_MS`), because real devices vary their
advertisement fields between transmissions — a fixed payload is trivially
filtered by anything actually paying attention.

**Known limitation: no AirTag *detection*.** That needs the BLE observer/central
role, which this firmware's stack does not have (see "Hardware reality"). The
additive way to build it is a UART parser for an external ESP32 module's own
scan output, the shape of RogueMaster's `ble_scanner`.

## Radar: locating people with an LD2450

`applications_user/ld2450_radar/` drives an **HLK-LD2450** 24 GHz mmWave
radar over GPIO UART. It shows up to three tracked targets with X/Y position
and speed across a ~120° cone out to ~6 m. That makes it the answer to "show
where someone is", which nothing inside the Flipper can do.

**Why not Wi-Fi sensing (CSI).** This was evaluated and rejected
(2026-10-24). A single ESP32 link (board ↔ router) can sense presence,
motion and breathing, but it has one antenna and one path, so it cannot give
a bearing or a distance. A radar view built on it would be invented data.
Real Wi-Fi localisation needs several ESP32 nodes doing radio tomography:
coarse, calibration-heavy, and only worth it if through-wall sensing becomes
a requirement.

The protocol driver (`ld2450.c/.h`) is pure C with no Furi dependencies and
is host-tested. Reuse it rather than re-parsing the protocol in another app.
The sensor can sit on LPUART (pins 15/16), leaving USART (13/14) for the
Wi-Fi devboard. The sensor ships with its own BLE enabled and open to the
vendor's phone app; the app can switch that off.

## Hardware reality — what the device does not have

Capability requests need to be checked against the silicon before being
planned. The Flipper Zero contains:

- **Sub-GHz** — CC1101, roughly 300–928 MHz, region-restricted by
  `hardware_region` in OTP. Good for the RF work.
- **NFC** — ST25R3916, 13.56 MHz.
- **125 kHz RFID** — separate analog front end.
- **BLE** — STM32WB55 with ST's coprocessor stack. The default stack is
  `ble_light` (see `fbt_options.py`); `ble_full` may not fit in a debug build.
  AirTag detection is BLE scanning, so it lives or dies by what the copro
  stack exposes.
- **Infrared**, **iButton/1-Wire**, **GPIO**.

**There is no WiFi radio in the Flipper itself.** WiFi work runs on the
external ESP32 devboard over GPIO UART. The maintainer has the devboard, so
this is in scope — but note the split: scanning and capture happen in *the
module's* firmware, and this repo's job is the host side of that link.

The plumbing already exists upstream and should be used rather than rebuilt:

- **`applications/services/expansion`** — the expansion module protocol. A
  module on a GPIO UART can open an RPC session on the Flipper. Enabled per
  port via `applications/settings/expansion_settings_app`.
- **`applications/main/gpio`** — includes the USB-UART bridge, the simplest
  way to get module traffic to a host.
- **`applications/debug/uart_echo`**, `applications/debug/expansion_test` —
  working references for both paths.

**External sub-GHz radio is also already supported, and is in use.** The
maintainer's extended RF hardware is a **CC1101 module**, so
`applications/drivers/subghz/cc1101_ext` is the driver that matters —
selectable as a radio device (`radio_device_cc1101_ext`). Sub-GHz work should
treat the external radio as a first-class target, not an afterthought: build
it in, and let the radio device be selected rather than assumed.

## Streaming data off the device

This matters for the Linux-side tooling (RF Analyzer, Wireshark, Sarina).

The RPC surface in `assets/protobuf/` is **storage, system, gui, gpio,
application, desktop, property**. There is deliberately **no `subghz.proto`,
`nfc.proto`, or `rfid.proto`** — upstream exposes no native way to stream
radio data to a host.

The supported extension point is `DataExchangeRequest` in
`application.proto`: arbitrary bidirectional `bytes` between a running Flipper
app and the host. Build streaming on that, inside an external app, rather than
inventing new top-level RPC messages — new protos would fork the wire protocol
and break stock qFlipper compatibility.

**RPC is transport-agnostic**, which is what makes this work: the same
protobuf session runs over USB CDC *or* over the BLE serial service
(`targets/f7/ble_glue/profiles/serial_profile.c`). `DataExchange` therefore
works unchanged whether the client is plugged in or connected over Bluetooth.
Write the on-device side once; the transport is the host's choice.

### The BLE budget is the hard limit

The intended path is **BLE to a laptop running Chymaera OS**, so these
numbers govern the whole streaming design:

| Constant | Value | Where |
| --- | --- | --- |
| Bytes per GATT notification | 243 | `BLE_SVC_SERIAL_CHAR_VALUE_LEN_MAX` |
| Max per TX call | 486 | `BLE_SVC_SERIAL_DATA_LEN_MAX` |
| Connection interval | 7.5 ms – 45 ms | `CONNECTION_INTERVAL_MIN/MAX` in `serial_profile.c` |

That puts the ceiling somewhere around **5–30 KB/s** depending on the
negotiated interval and how many packets land per connection event. Treat that
as an order of magnitude to be **measured, not a number to design against** —
and note it is *roughly an order of magnitude worse than USB CDC*. Moving to
Bluetooth tightened this constraint; it did not relax it.

What fits comfortably: RSSI sample streams, decoded sub-GHz events, BLE
advertisement records (AirTag detection), WiFi scan tables from the devboard,
periodic telemetry. What does not fit: raw IQ at any useful sample rate, full
802.11 traffic capture, anything resembling a live spectrum waterfall.

**Design the reduction on-device.** The Flipper should emit decoded events or
decimated samples, not raw radio data for the host to sift. Where fidelity
genuinely matters, capture to SD and pull the file over RPC storage afterwards
— not real-time, but it sidesteps the budget entirely.

Streaming is **one-way in practice** (device → laptop), which simplifies
framing, but one-way traffic gets no more bandwidth than bidirectional.

Prefer `DataExchange` over seizing the BLE serial channel with a custom
framing: the serial service *is* the RPC transport, so bypassing it costs
compatibility with stock qFlipper and Argus App alike.

### Transport tiering

Features declare which transports they support, rather than every feature
pretending both are equivalent:

| Tier | Transports | For |
| --- | --- | --- |
| **USB-only** | USB CDC | bulk capture retrieval, SD/file sync, firmware update, high-rate or raw sampling, anything above the BLE budget |
| **Either** | USB CDC or BLE | control and commands, device info, decoded events, RSSI streams, scan tables, periodic telemetry |

The rule of thumb: if it would take more than a few seconds at ~10 KB/s, it is
USB-only.

**A USB-only feature must refuse a BLE session explicitly**, with an error the
client can present — never start and then crawl or time out. Silent
degradation over Bluetooth is the failure mode this tiering exists to prevent,
and it is far more confusing to diagnose than an outright refusal. Clients
should be able to learn a feature's tier *before* invoking it, so the UI can
grey out what the current transport cannot do.

## Why some apps are blocked while USB is connected

The STM32 has **one USB peripheral, presenting one device class at a time**.
`targets/furi_hal_include/furi_hal_usb.h` exports exactly four configurations:
`usb_cdc_single`, `usb_cdc_dual`, `usb_hid`, `usb_hid_u2f`.

When an RPC session opens over USB serial, `rpc_cli.c` calls
`furi_hal_usb_lock()`. Only two apps check that lock —
`applications/main/bad_usb/bad_usb_app.c` and `applications/main/u2f/u2f_app.c`
— because they are the only ones that need to *become a different USB device*
(HID and HID-U2F respectively). Switching class mid-session would drop the
host's connection, so the lock refuses instead.

**This does not restrict streaming.** Streaming rides the CDC class, which is
the class already active. Nothing to work around.

**For a dedicated data channel, use `usb_cdc_dual`.** It gives two independent
CDC channels: the CLI/RPC keeps channel 0 (`VCP_IF_NUM` in `cli_vcp.c`) while
a second channel carries bulk data, addressed with
`furi_hal_cdc_send(if_num, buf, len)`. Both are published API
(`targets/f7/api_symbols.csv`), and `applications/main/gpio/usb_uart_bridge.c`
is a working reference. This is the right shape for USB streaming: control and
data separated, no core patch.

To run BadUSB or U2F while still controlling the device, connect over **BLE**
instead — RPC is transport-agnostic, so the USB side stays free for HID.

A composite CDC+HID configuration would let both coexist on USB, but it means
a new `FuriHalUsbInterface` with hand-written descriptors in
`targets/f7/furi_hal/` — core territory, easy to get subtly wrong, and it
would need re-validating against every upstream USB change. Not worth it
unless BadUSB-while-streaming becomes a real requirement.

## Where first-party code lives

**`applications_user/`.** Confirmed by the maintainer, and it costs nothing:
apps there can still be compiled *into* the firmware image by adding them to an
app set, so the capability-in-the-image decision holds. It also keeps
first-party code out of upstream directories entirely, which makes the merge
risk classification trivial.

The exception is module-style code that must sit in an upstream directory for
its include path to resolve — `menu_wii.c` under
`applications/services/gui/modules/` is the current example. That is still an
additive new file; classify it by whether the path exists upstream, not by its directory
(`git cat-file -e upstream/dev:<path>`).
