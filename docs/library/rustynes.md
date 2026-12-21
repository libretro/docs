---
title: "RustyNES – Nintendo NES / Famicom core for RetroArch"
description: "RetroArch RustyNES core (Nintendo NES / Famicom): controls. RustyNES is a cycle-accurate Nintendo Entertainment System (NES) and Famicom emulator written entirely in pure Rust."
---

# Nintendo - NES / Famicom (RustyNES)

## Background

RustyNES is a cycle-accurate Nintendo Entertainment System (NES) and Famicom emulator written entirely in pure Rust. It targets the highest accuracy bar (comparable to Mesen and higan) by running from one master clock, splitting every CPU cycle into two halves and bringing the PPU up to date at each, rather than relying on per-game hacks. The emulation core uses no threads and no standard-library timing (it builds as `no_std`), so its output depends only on the ROM and the input.

It is extremely portable and deterministic, making it a reliable choice for netplay, TAS, and accurate emulation enthusiasts.

### Author/License

The RustyNES core has been authored by

- DoubleGate

The RustyNES core is licensed under

- GPL-3.0-only

Since v3.8.0 the core as a whole is GPL-3.0-only, because it includes mappers ported from a GPL-3.0-only emulator; the NOTICE names them.

The core also contains third-party code under the MIT and ISC licences. The licence text and the third-party notices are embedded in the core library itself (the `rustynes_license_text` and `rustynes_notice_text` symbols), and are published in the RustyNES repository as [LICENSE](https://github.com/doublegate/RustyNES/blob/main/LICENSE) and [NOTICE](https://github.com/doublegate/RustyNES/blob/main/NOTICE).

A summary of the licenses behind RetroArch and its cores can be found [here](../development/licenses.md).

## Extensions

Content that can be loaded by the RustyNES core have the following file extensions:

- .nes
- .fds
- .unf
- .unif

## Databases

RetroArch database(s) that are associated with the RustyNES core:

- [Nintendo - Nintendo Entertainment System](https://github.com/libretro/libretro-database/blob/master/rdb/Nintendo%20-%20Nintendo%20Entertainment%20System.rdb)
- [Nintendo - Family Computer Disk System](https://github.com/libretro/libretro-database/blob/master/rdb/Nintendo%20-%20Family%20Computer%20Disk%20System.rdb)

## Features

Frontend-level settings or features that the RustyNES core respects.

| Feature           | Supported |
|-------------------|:---------:|
| Restart           | ✔         |
| Screenshots       | ✔         |
| Saves             | ✔         |
| States            | ✔         |
| Rewind            | ✔         |
| Netplay           | ✔         |
| Core Options      | ✔         |
| [Memory Monitoring (achievements)](../guides/memorymonitoring.md) | ✔         |
| RetroArch Cheats  | ✔         |
| Native Cheats     | ✔         |
| Controls          | ✔         |
| Remapping         | ✔         |
| Multi-Mouse       | ✕         |
| Rumble            | ✕         |
| Sensors           | ✕         |
| Camera            | ✕         |
| Location          | ✕         |
| Subsystem         | ✕         |
| [Softpatching](../guides/softpatching.md) | ✔         |
| Disk Control      | ✔         |
| Username          | ✕         |
| Language          | ✕         |
| Crop Overscan     | ✕         |
| Active Touchpad   | ✕         |

## Directories

The RustyNES core's directory name is 'RustyNES'.

### BIOS

No BIOS file is required for cartridge (.nes) content. Famicom Disk System
(.fds) content requires `disksys.rom` in the frontend's system directory to
boot (the core itself will still load without it, since it's marked optional at
the frontend level, but no FDS game will run).

The EPSM expansion-audio module's drums play from the sound chip's own sample
ROM, which is optional: without it, an EPSM game runs with all its other sound
and silent drums. The core also accepts the same data under the name
`ymf288_adpcm_rom.bin`. For netplay, every player needs the same EPSM ROM, or
none.

| Filename             | Description                                                      | md5sum                           |
|:--------------------:|:----------------------------------------------------------------:|:--------------------------------:|
| disksys.rom          | Family Computer Disk System BIOS - required to boot .fds content | ca30b50f880eb660a320674ed365ef7a |
| ym2608_adpcm_rom.bin | EPSM rhythm samples - optional                                   | 8740932cda05e518a9955f1d08d6786f |

## Joypad

![](../image/controller/nes.png)

| User 1 - 4 input descriptors | RetroPad Inputs                           |
|------------------------------|-------------------------------------------|
| B                            | ![](../image/retropad/retro_b.png)        |
| A                            | ![](../image/retropad/retro_a.png)        |
| Select                       | ![](../image/retropad/retro_select.png)   |
| Start                        | ![](../image/retropad/retro_start.png)    |
| D-Pad Up                     | ![](../image/retropad/retro_dpad_up.png)  |
| D-Pad Down                   | ![](../image/retropad/retro_dpad_down.png)|
| D-Pad Left                   | ![](../image/retropad/retro_dpad_left.png)|
| D-Pad Right                  | ![](../image/retropad/retro_dpad_right.png)|
