# BandidOS (`r8q`)

Downloads and update feed for **BandidOS 24.0**, a custom ROM based on LineageOS 24.0 (Android 17) for the Snapdragon Samsung Galaxy S20 FE (`r8q`: SM-G780G and SM-G781B).

- **[Download the latest version](https://github.com/bemerguy/bandidos-ota/releases/latest)**
- [Changelog](CHANGELOG.md)
- [Telegram group](https://t.me/bandidokernel)

## Install

1. Boot into TWRP or LineageOS Recovery.
2. Flash the `BandidOS-24.0-*-r8q.zip` file. Minimal GApps are included, so don't flash them separately.
3. Follow the installer's instructions:
   - **Over BandidOS:** it updates and keeps your data.
   - **Over another ROM:** it asks before wiping `/data`. Internal storage is kept.
   - **If `/data` is encrypted by OneUI or another ROM:** `/data` must be formatted. This erases everything, including photos and files, so back up first.
4. Reboot.

## Update

Go to Settings → System → BandidOS updates. The updater also checks for new versions every day.

If it shows "The update check failed", download the latest zip and install it once from recovery, over your current BandidOS. This was fixed in version 20261224-r3.

## Older version

[BandidOS 23.2](https://github.com/bemerguy/bandidos-ota/releases/tag/20261205) (LineageOS 23.2, Android 16) is still available but no longer updated.

## Source

- Kernel: [bandido-los-sm8250](https://github.com/bemerguy/bandido-los-sm8250)
- Base ROM: [LineageOS](https://github.com/LineageOS/android)

`r8q.json` is the file the updater reads.
