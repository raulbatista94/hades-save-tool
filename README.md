![Hades Save Tool](images/cover.jpg)

# Hades Save Tool

[![Release][img_release]][releases] [![Build][img_build]][releases] [![Downloads][img_downloads]][releases]
[![License][img_license]](LICENSE) ![PS5][img_ps5] ![Tested on firmware 14.00][img_firmware] ![14 languages][img_languages]
[![Support me on Ko-fi][img_kofi]][kofi]

A save manager for jailbroken PS5 consoles. It runs on the console itself, with a
controller, and is based on [Apollo Save Tool](https://github.com/bucanero/apollo-ps4) by Bucanero.

**[Download the newest version][latest]**

> **It changes your save files.** Keep your own copies of saves you care about.
> Hades keeps the original of every save it changes, but it has been tried on
> one console (firmware 14.00) and only a few games.

| | |
|---|---|
| ![Home screen](images/home.jpg) | ![List of saves with artwork](images/saves.jpg) |
| **Everything from one screen** | **Your saves, grouped by game** |
| ![A save with its options and cheats](images/save.jpg) | ![Trophies of a game](images/trophies.jpg) |
| **Resign, restore, export, apply cheats** | **Your trophies, view and copy only** |

*The app's real screens, drawn with invented games.*

## What it does

**Saves**
- Lists the saves on the console and on USB drives, with game artwork.
- Copies saves to USB, decrypted or as they are, and brings them back.
- Resigns saves to your account, also ones that come from another account.
- Copies a save to another region of the same game, like from the European to the US version. The other version must be installed or have a save. Without a save, Hades asks you to start it once; if its game is not installed, it lists your installed games so you can pick the region. Works for PS4 and PS5 games. Back up the target save first.
- Applies cheat patches. The online cheat collection is for PS4 games; for PS5 games you need your own patch files.
- Backs up every save before changing or deleting it, and restores it from the menu.

**More**
- Shows your PS5 trophies and copies them to USB. It never changes them.
- Shares your saves with a phone, computer or another console on your network.
- Uploads saves to your own FTP server, downloads files, and unpacks zip, 7z and rar.
- Opens PS1, PS2 and Dreamcast memory card images.
- Shows the console's users and their account IDs.
- Speaks 14 languages. The newest texts have not been checked by native speakers.

**Apart from region copies, PS4 saves are experimental.**

## Install

You need a jailbroken PS5 with an ELF loader on port 9021, and a homebrew mounter
such as ShadowMountPlus. No HEN daemon is required: Hades lifts its own sandbox
through the ELF loader. It still works with a HEN running (Aniketos, etaHEN,
OnionHEN or nexHEN), and uses it when there is one.

1. Download `HadesSaveTool.zip` from the [newest release][latest].
2. Unpack it into `/data/homebrew/`, so that you get `/data/homebrew/LAPY20004/`.
3. `eboot.bin` and `sce_module/libc.prx` must be executable (mode 755). FTP clients can set this.
4. Let your homebrew mounter scan for new apps, then open Hades from the home screen.

## Update

Hades tells you on the main menu when there is a new version, and △ installs it. You can also look yourself in
Settings, with "Check for Updates", or turn the check off there. Your saves and settings stay as they are.

## Folders

| What | Where |
|---|---|
| Decrypted saves on USB | `PS5/APOLLO/` and `PS4/APOLLO/` |
| Encrypted saves on USB | `PS5/SAVEDATA/` and `PS4/SAVEDATA/` |
| Copied trophies on USB | `PS5/EXPORT/TROPHY/` |
| Settings, log and backups on the console | `/data/apollo/` |

Backups are in `/data/apollo/backup/` and are never deleted automatically.

## Share saves on your network

In User Tools, Network Tools, choose "Share saves on your network" and open the
address on another device. There is no password: anyone on your network can
download your saves until you close that window. Nobody can change or delete them.

## Problems and ideas

[Open an issue](https://github.com/raulbatista94/hades-save-tool/issues) with your firmware, the game, and what you did.
Look through logs and pictures before you post them: they can contain your account ID.

## Support

Hades is free. If it helped you, you can [support its development on Ko-fi][kofi].

## Source code

This repository only holds the releases. Every release has the full source code of its version in
`HadesSaveTool-source.zip`; `docs/PS5.md` in it explains how to build Hades.

## Credits

- [Apollo Save Tool](https://github.com/bucanero/apollo-ps4) by Bucanero: the app this is based on.
- [Garlic SaveMgr](https://github.com/earthonion/garlic-savemgr): how PS5 saves are opened, written and created.
- [ps5-payload-sdk](https://github.com/ps5-payload-dev/sdk) by John Törnblom.
- [ps5-native-app-boilerplate](https://github.com/drakmor/ps5-native-app-boilerplate) and [PSXS5](https://github.com/SynoPiia/PSXS5): start-up code and packaging tools.
- Fonts: Inter, JetBrains Mono and Nanum Myeongjo. Icons: Lucide. Their licenses are in the download, in `assets/fonts/`.

Licensed under the [GNU GPL v3](LICENSE). Not connected with Sony.

[releases]: https://github.com/raulbatista94/hades-save-tool/releases
[latest]: https://github.com/raulbatista94/hades-save-tool/releases/latest
[kofi]: https://ko-fi.com/raulbatista
[img_release]: https://img.shields.io/github/v/release/raulbatista94/hades-save-tool?label=release&color=2ee59d
[img_build]: https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fraulbatista94%2Fhades-save-tool%2Fstatus%2Fbuild.json
[img_downloads]: https://img.shields.io/github/downloads/raulbatista94/hades-save-tool/total
[img_license]: https://img.shields.io/badge/license-GPL--3.0-blue
[img_ps5]: https://img.shields.io/badge/-PS5-003791?style=flat&logo=playstation
[img_firmware]: https://img.shields.io/badge/tested_on-14.00-555
[img_languages]: https://img.shields.io/badge/languages-14-555
[img_kofi]: https://img.shields.io/badge/Ko--fi-support_Hades-FF5E5B?logo=kofi&logoColor=white
