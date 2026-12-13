# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This is the **OTA release channel** for the 「工位搭子」 desk device (ESP32-S3 + SCD40 CO2 + LD2410C radar + 2.8" touch screen). It holds no source code: only compiled firmware binaries and a manifest. The repo must stay **public**, because devices download from it without credentials.

The firmware source is not here. The working copy is in Jason's Mac iCloud folder 「硬件玩具/01_桌面空气检测久坐提醒」. A mirror (which can lag behind) is at `/mnt/project-files/01/firmware_v2/` (PlatformIO, `src/main.cpp` plus header-only modules in `include/`).

## How devices consume this repo

`include/remote_update.h` in the firmware checks 2 minutes after Wi-Fi connects, then once a day at about 03:xx (the minute is spread by MAC). It tries these base URLs in order and moves to the next one when a URL fails or reports a build that isn't newer:

1. `https://cdn.jsdelivr.net/gh/guanlan1469/dazi-firmware@main/` (fails on the real board)
2. `https://fastly.jsdelivr.net/gh/guanlan1469/dazi-firmware@main/` (the one that works in China)
3. `https://raw.githubusercontent.com/guanlan1469/dazi-firmware/main/`

`version.txt` has exactly two lines:

```
<build number, integer>
<bin filename in repo root>
```

A device updates only when the remote build is **greater than** its compiled `FIRMWARE_BUILD`. The bin is fetched from `<base><filename>` and flashed with `HTTPUpdate`. The new image marks itself valid after 60 s. Rollback is best effort, so a broken release can brick remote units until they get a USB flash.

## Publishing a release

1. In the source, bump `FIRMWARE_VERSION` (e.g. `"v2.28"`) and `FIRMWARE_BUILD` (integer) in `include/user_config.h`. The build number must exceed the one in `version.txt`.
2. Build on the Mac: `pio run -e esp32-s3-n16r8`. The output goes to `~/.pio-01-v2/build/esp32-s3-n16r8/firmware.bin`, outside iCloud. Local flashing over USB or LAN OTA (`pio run -e ota -t upload`, which needs `DESK01_OTA_PASS`) is separate from this repo.
3. Copy the bin here as `firmware_b<BUILD>.bin`, update `version.txt`, and delete the previous bin (`git mv` keeps history readable). Check the md5 against the Mac build, because file syncs between the cloud session and the Mac have delivered stale copies before.
4. Commit with a message like `v2.8 (build 28)` and push to `main`.
5. Purge the jsDelivr cache, or devices keep seeing the old manifest:
   `https://purge.jsdelivr.net/gh/guanlan1469/dazi-firmware@main/version.txt` (and the new bin path if it was reused).

Pushing to `main` releases to every deployed device within a day. Only do it when Jason explicitly asks for an OTA release. Day-to-day builds are flashed over USB and are not published here, so `version.txt` often lags behind the firmware on Jason's desk.

## Conventions

- Bin naming: `firmware_b<BUILD>.bin`. The manifest's second line must match the filename exactly (it gets trimmed, and it's case-sensitive).
- Bins are about 3–4 MB. Keep only the current release in the tree, plus at most one previous one.
- User-facing strings never mention internal project numbers like "01".
