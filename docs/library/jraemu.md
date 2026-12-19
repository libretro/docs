---
title: "JRA (JraEmu) – MTK apple/JRA core for RetroArch"
description: "RetroArch JraEmu core (MediaTek apple/JRA): controls and compatibility. JRA packages hold ARM/Thumb code and resources for MediaTek feature-phone applications."
---

# JRA (JraEmu)

## Background

JraEmu is a Rust emulator for the **apple/JRA application platform** shipped on MediaTek (MTK) feature phones around 2010–2012. Applications are distributed as `.jra` ZIP packages and install into a `c:\apple\` directory on the handset. Each package carries an `.aif` TLV manifest, `.sig` signature metadata, an encrypted ARM/Thumb native entry (`apple_data`) and often a second-stage `app.eda` module, with graphics and fonts stored as PNG, `AEDL` containers, `ansic.bin` bitmap fonts and `apg/` chunks. The core decodes these containers and runs guest code with a pure-Rust ARMv5/Thumb interpreter and high-level emulation of the platform services.

Supported content is `.jra` packages and `.zip` archives using the JRA layout. The [project compatibility records](https://github.com/AloysHF/JraEmu/blob/master/docs/Game-Compatibility.md) describe tested titles and remaining limitations.

> **Version 0.1.0 note:** the libretro core loads package metadata and presents the frame buffer only; `retro_run` does not yet boot the native runtime, input forwarding is not wired, and audio is silent. The standalone emulator and headless tools run the verified titles today.

The JraEmu core has been authored by:

- Aloys

The JraEmu core is licensed under:

- [BSD-3-Clause](https://github.com/AloysHF/JraEmu/blob/master/LICENSE)

A summary of the licenses behind RetroArch and its cores can be found [here](../development/licenses.md).

## BIOS

No BIOS or firmware files are required.

## Extensions

Content that can be loaded by the JraEmu core has the following file extensions:

- .jra
- .zip

No RetroArch content database is currently associated with this core.

## Features

Frontend-level settings or features that the JraEmu core respects:

| Feature           | Supported |
|-------------------|:---------:|
| Restart           | ✔         |
| Saves             | ✕         |
| States            | ✔         |
| Rewind            | ✕         |
| Netplay           | ✕         |
| Core Options      | ✕         |
| [Memory Monitoring (achievements)](../guides/memorymonitoring.md) | ✕         |
| RetroArch Cheats  | ✕         |
| Native Cheats     | ✕         |
| Controls          | ✕         |
| Remapping         | ✕         |
| Multi-Mouse       | ✕         |
| Rumble            | ✕         |
| Sensors           | ✕         |
| Camera            | ✕         |
| Location          | ✕         |
| Subsystem         | ✕         |
| [Softpatching](../guides/softpatching.md) | ✕         |
| Disk Control      | ✕         |
| Username          | ✕         |
| Language          | ✕         |
| Crop Overscan     | ✕         |
| LEDs              | ✕         |

## Directories

The core reports the library name 'JraEmu'. Its core-info display name is 'JRA (JraEmu)', and its installed core filename is `jraemu_libretro.<ext>`.

## Usage

The JraEmu core requires the full path to content, so content is loaded directly from disk rather than from memory. The package must contain the `.aif` manifest and entry files; the core opens `.jra` and `.zip` content directly instead of extracting it.

Applications present a 240x320 portrait screen at 30 Hz by default. Video is rendered internally as RGB565 and presented to the frontend as an XRGB8888 frame buffer. Audio output is not implemented yet and the core produces no sound.

Save states use the versioned, checksummed `JRASTAT` envelope shared with the standalone core. In this build they only cover the pre-boot machine header, because `retro_run` does not yet start the native runtime. Guest file persistence and libretro SRAM saves are not exposed.

## User 1 device types

The JraEmu core supports the following device type(s) in the controls menu, bolded device types are the default for the specified user(s):

- **RetroPad** - Gamepad

## Joypad

The mapping below is the intended RetroPad layout; keypad state is not read by `retro_run` in version 0.1.0 and input descriptors are not registered yet.

| RetroPad Inputs                                | User 1 input descriptors |
|------------------------------------------------|--------------------------|
| ![](../image/retropad/retro_a.png)             | OK (confirm)             |
| ![](../image/retropad/retro_b.png)             | Right Soft Key           |
| ![](../image/retropad/retro_x.png)             | Left Soft Key            |
| ![](../image/retropad/retro_y.png)             | Hash (#)                 |
| ![](../image/retropad/retro_start.png)         | OK (confirm)             |
| ![](../image/retropad/retro_select.png)        | Star (*)                 |
| ![](../image/retropad/retro_l1.png)            | Digits layer             |
| ![](../image/retropad/retro_r1.png)            | Digits layer             |
| ![](../image/retropad/retro_dpad_up.png)       | D-Pad Up                 |
| ![](../image/retropad/retro_dpad_down.png)     | D-Pad Down               |
| ![](../image/retropad/retro_dpad_left.png)     | D-Pad Left               |
| ![](../image/retropad/retro_dpad_right.png)    | D-Pad Right              |

## Compatibility

The current 0.1.0 libretro core loads package metadata and presents a blank frame buffer; playable compatibility in RetroArch is pending native runtime integration. The standalone emulator boots and renders a set of verified system applications and games with scripted keypad input; see the project compatibility records for the tested titles, input schedules and known limitations. Audio, network services, and multi-applet switching are unavailable in the emulator; a rendered startup screen or frame does not establish full gameplay.

## External links

- [JraEmu Repository](https://github.com/AloysHF/JraEmu)
- [Libretro JraEmu Core info file](https://github.com/libretro/libretro-super/blob/master/dist/info/jraemu_libretro.info)
- [Report Libretro JraEmu Core Issues Here](https://github.com/AloysHF/JraEmu/issues)
