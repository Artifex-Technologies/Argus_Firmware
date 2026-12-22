# CLAUDE.md — Argus_Firmware

## What this is

Argus Firmware is custom firmware for the **Flipper Zero**, forked from
the official [flipperzero-firmware](https://github.com/flipperdevices/flipperzero-firmware)
`dev` branch. It holds the newest release and what `dev` added since. It is part of the Artifex
ecosystem (called Chymaera in older notes below):

| Repo | Role |
| --- | --- |
| `Argus_Firmware` | this repo — runs on the Flipper hardware |
| `Argus_App` | fork of qFlipper; the desktop control app (Qt6/QML) |
| `LykanOS` | Arch-based security distro that hosts the app and Sarina (was Chymaera OS) |
| `Sarina` | local-model agent (Python) |

The repo is public and has outside users since 2026-11: releases are on
GitHub (see "Releases and CI" below). Never put a host name, network
address, serial number or other personal detail in commits or docs.

The device must stay usable from **stock qFlipper** — that is a hard
requirement, not a nice-to-have. Argus App is the primary client and
may add capability, but nothing may break the official update/flash path.

The design and the reasons behind it (capability in the image, the flash budget, the main menu, porting from the reference
firmwares, BLE Kit, the radar, what the hardware lacks, streaming and its BLE budget, USB classes):
[docs/DESIGN.md](docs/DESIGN.md).

## Build and test

The Flipper Build Tool (`fbt`, SCons) downloads its own ARM toolchain on first run. Cap every build (SCons takes `-j`):

```bash
systemd-run --user --scope -q -p MemoryMax=8G -p MemorySwapMax=0 nice -n 19 ./fbt -j4                 # firmware (debug by default)
systemd-run --user --scope -q -p MemoryMax=8G -p MemorySwapMax=0 nice -n 19 ./fbt -j4 updater_package # the update package
DIST_SUFFIX=ARG-1.5.1r2 ./fbt -j4 COMPACT=1 DEBUG=0 updater_package                                   # a release build
```

`./fbt flash_usb` and `flash_usb_full` push a build to a connected Flipper: never from a session (see Rules). Release
artifacts land in `dist/f7-C/`, debug in `dist/f7-DC/`; the `.tgz` is what qFlipper's "Install from file" accepts. Host tests
of pure-C drivers live next to them (for example `applications_user/ld2450_radar/test/`).

### Releases and CI

- **CI:** `.github/workflows/argus_build.yml` builds `COMPACT=1 DEBUG=0
  updater_package` on `ubuntu-latest` (fbt fetches its toolchain) for pushes
  to `main`, `ARG-*` tags and pull requests, and keeps the `.tgz`, the full
  `.dfu` and `SHA256SUMS` as an artifact. Actions are pinned by commit
  hash. The other workflows are upstream's; they need Flipper's
  self-hosted runners and stay `workflow_dispatch`-only.
- **Releasing:** tag `ARG-<upstream>r<N>` on `main` first (the version string
  comes from that tag), then build with `nice -n 15` and
  `DIST_SUFFIX=<tag>`, in a folder whose path holds no user name. Attach
  only `flipper-z-f7-update-<tag>.tgz`, `flipper-z-f7-full-<tag>.dfu` and
  `SHA256SUMS`. Never attach the `.elf` or the SDK zip (which holds the
  `.elf`): its debug info carries the build folder's path hundreds of
  times. The `.tgz`, `.dfu` and the built SD resources held no build path
  in the r2 scan. Before uploading, scan the assets (and the unpacked
  `.tgz`) for user names, `/home/`, host names and e-mail addresses; the
  update package's tar headers are already sanitised (owner `furippa`,
  time 0).
- Release notes say the firmware is unofficial and not affiliated with
  Flipper Devices.

After a push, watch the run for the full commit: `gh run list --commit <sha>`.

## Rules

- **The device.** Never flash, never run `fbt flash*`, and never write to my Flipper from a session or a test; nothing
  changes the device without my approval, and a first try on it happens with me watching. Never touch the OB (option byte)
  values in `update.fuf`: wrong values brick the device.
- **Privacy.** The repo is public with outside users. No personal detail in commits, code or docs: no names of people or
  devices (my Flipper's name), serial numbers, host names, network addresses, SSIDs or MAC addresses. Scan the staged diff
  before every push. Write docs in the first person as the owner, and "Sarina", not "her".
- **Stock qFlipper must keep working**: nothing may break the official update and flash path, and the wire format
  (`assets/protobuf/`) is never changed on our side alone; `DataExchange` is the extension point.
- **Add directories; do not edit upstream files.** First-party apps go in `applications_user/` (compiled into the image
  through an app set); a patch to `furi/`, `targets/` or an existing `applications/` subtree is a small, isolated,
  well-commented commit of its own.
- **Imports from other firmwares:** defensive, analysis and own-device tools only (no jammers, BLE spam or crash payloads,
  deauth or captive portals, brute-forcers, relay attacks, fuzzers, mousejacking); check the licence, that a passive tool does
  not transmit, and every imported symbol against `targets/f7/api_symbols.csv` (`nm -u`); commit the authors' code unmodified
  first (source repo, commit, licence in the message), then our fixes as a separate commit. No duplicates.
- **Upstream:** merge release tags or `upstream/dev` (`git fetch upstream --tags && git merge <tag>`), never rebase. Before
  `dev`, look for changed structs and enum values that apps compile in (docs/DESIGN.md): the API version does not show them.
  With a release, update `GitVersion.UPSTREAM_VERSION` in `scripts/version.py` by hand; `dev` has no number and leaves it.
  Tag a release from `dev` only after a try on my Flipper. `upstream` is fetch-only; never push to flipperdevices.
- **This repo's history was restarted on purpose. Never try to recover it** (below).
- Land work through pull requests: one per finished item, on a branch named after its ID, merged with a merge commit once CI is green (`gh pr merge --merge --delete-branch`); small doc fixes may go straight to main. Stage files by explicit path; `git pull --rebase` before pushing.

## Contracts

- What the firmware provides (the RPC wire format and `DataExchange`, the update package, `device_info` and the version
  string, the capture files on the SD card, the BLE and USB link) and who uses it: [docs/CONTRACTS.md](docs/CONTRACTS.md).
- Argus_App's Sarina control API and capture pull: Argus_App's docs/CONTRACTS.md.

## Open work

docs/plans/BACKLOG.md and docs/plans/LOG.md (private; ask the owner).

## Know-how

### Things that will bite you

**This repo's history was restarted on purpose. Never try to recover it.**
The original repository contained sensitive data, so it was deleted and
re-created without history (2026-10). To keep upstream merges working,
upstream's fork point `7f0b6e1c` (2026-09-04) was then recorded as an
ancestor with a `-s ours` merge (`3f3a3d1b`). That brings in only upstream's
public history, and upstream merges are ordinary three-way merges
again (a trial merge of 16 upstream commits had zero conflicts). Two
consequences:

- `git log` shows ~2,800 upstream commits. Use `--first-parent` to see ours.
- Anything that counts our commits must use `--first-parent`, or it will
  count upstream's too. (The version string used to append such a count and
  briefly showed `+2789`. It no longer counts commits at all; see below.)

**`applications_user/.gitignore` used to blanket-ignore everything.**
Upstream ships it as `*`, treating the directory as an untracked personal
sandbox — the opposite of the tracked, first-party-code role it has here (see
above). Building a whole app there and running `git add` silently staged
nothing; `git status` didn't even show the files as untracked, because
ignored files don't appear at all without `-A` or `--ignored`. Fixed by
narrowing the ignore to actual build junk, but any *older* clone or a fork
that re-vendors `applications_user/.gitignore` from upstream can reintroduce
this. If a new app under `applications_user/` isn't showing up in `git
status` after edits, check this file first.

**`git` must be on `PATH` for any build.** `scripts/version.py` and
`scripts/fbt/version.py` shell out to `git` to stamp the firmware. On Windows,
Git installs to `C:\Program Files\Git\cmd` but is not always on the PATH the
build inherits; the failure is an opaque `FileNotFoundError [WinError 2]`
from deep inside SCons, not a message about git.

**Every remote URL is compiled into the firmware.** `_get_git_origins()` reads
`git remote -v` and bakes the result into `firmware_origin_git`, visible in
`device_info`. A junk remote shows up in shipped firmware — this is why
`no_push` is filtered out there. Check `device_info` after changing remotes.

**The version string is composed, and one half of it is hardcoded.**
`firmware_version` reads `ARG-1.5.1r1`: the upstream release being
tracked, then our revision (`r1`, `r2`, ...). **There is no `+N` suffix, by
the maintainer's decision (2026-10-24).** A revision under development is
still that revision, so every build of r1 reads `r1` until `r2` is tagged.
Use `firmware.commit.hash` to tell builds apart.

The upstream half is the constant `GitVersion.UPSTREAM_VERSION` in
`scripts/version.py` and **must be updated by hand when merging an upstream release**. It
cannot be derived: Flipper cuts releases on a separate branch, so release tags
are not ancestors of `dev` (1.4.3 had 261 commits absent from it) and
`git describe` would report an ancient `0.30.0-rc` instead. Our half comes
from the nearest `ARG-<upstream>r*` tag, so tag releases. A new upstream release restarts at `r1` (`ARG-1.5.2r1`).

The commit hash is deliberately *not* in the version string — `device_info`
reports `firmware_commit` separately, and a 128px screen has better uses for
the space.

**Debug is the default.** `fbt_options.py` sets `DEBUG=1` (and `COMPACT=1`,
since upstream's development branch); a build meant for daily use wants
`COMPACT=1 DEBUG=0`. Debug binaries are larger and can
compete for flash with a fuller BLE stack.

**qFlipper holds the serial port.** Close the desktop app before `flash_usb`
or any CLI/`device_info` query, or `COM3` (or `/dev/ttyACM0`) is busy.

**Never touch the OB (option byte) values in `update.fuf`.** The file says so
in a comment, and it means it — wrong values brick the device.

**Do not judge a build by a piped exit code.** `./fbt ... | tail` reports
`tail`'s status, not the build's. Check for the artifact, or capture `$?`
before the pipe.

### Verifying what is actually on the device

The authoritative check, over serial with qFlipper closed:

```
device_info
```

```
firmware_commit      : <should match your HEAD>
firmware_origin_fork : Argus
firmware_origin_git  : https://github.com/Artifex-Technologies/Argus_Firmware.git
enclave_valid        : true          # must stay true
radio_alive          : true
```

`firmware_origin_fork` comes from `FIRMWARE_ORIGIN` in `fbt_options.py` and is
the quickest way to tell an Argus build from stock.
