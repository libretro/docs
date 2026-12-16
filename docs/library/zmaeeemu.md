---
title: "ZmaeeEmu – ZMAEE core for RetroArch"
description: "RetroArch ZmaeeEmu core (ZMAEE / 掌盟互娱): core options, controls and compatibility. ZMAEE .app packages hold ARM/Thumb code and resources for feature-phone applets."
---

# ZMAEE (ZmaeeEmu)

## Background

ZmaeeEmu is a Rust emulator for ZMAEE (掌盟互娱) feature-phone applets. An `.app` package has a fixed 392-byte header followed by ARM/Thumb code and guest data; the core executes that code and bridges the platform services the applets expect. Companion resources (icons, fonts, resource packs and shared platform data) live beside the applet and are resolved relative to its path.

Supported content is unpacked `.app` packages from the ZMAEE platform. The [project compatibility records](https://github.com/AloysHF/ZmaeeEmu/blob/master/docs/Game-Compatibility.md) describe tested titles and remaining limitations.

The ZmaeeEmu core has been authored by:

- Aloys

The ZmaeeEmu core is licensed under:

- [BSD-3-Clause](https://github.com/AloysHF/ZmaeeEmu/blob/master/LICENSE)

A summary of the licenses behind RetroArch and its cores can be found [here](../development/licenses.md).

## BIOS

No BIOS or firmware files are required. Keep the applet's companion files and directories in their original unpacked layout so guest file requests resolve.

## Extensions

Content that can be loaded by the ZmaeeEmu core has the following file extension:

- .app

No RetroArch content database is currently associated with this core.

## Features

Frontend-level settings or features that the ZmaeeEmu core respects:

| Feature           | Supported |
|-------------------|:---------:|
| Restart           | ✔         |
| Saves             | ✕         |
| States            | ✕         |
| Rewind            | ✕         |
| Netplay           | ✕         |
| Core Options      | ✔         |
| [Memory Monitoring (achievements)](../guides/memorymonitoring.md) | ✕         |
| RetroArch Cheats  | ✕         |
| Native Cheats     | ✕         |
| Controls          | ✔         |
| Remapping         | ✔         |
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

"Saves" above means RetroArch save-RAM via `RETRO_MEMORY_SAVE_RAM`. The core does persist its own guest file writes under the frontend save directory; that is separate from the libretro saves feature.

## Directories

The core reports the library name 'ZmaeeEmu'. Its core-info display name is 'ZMAEE (ZmaeeEmu)', and its installed core filename is `zmaeeemu_libretro.<ext>`.

## Usage

The ZmaeeEmu core requires the full path to content and does not extract archives: applets read sibling resources relative to the `.app` file, so load an unpacked directory rather than a memory blob or a ZIP.

The core reports a 20 Hz frontend pacing rate (`FRAME_MS = 50`). Applets present a 240x320 portrait screen by default; the declared `[min, max]` range is respected up to a 1024x1024 raster cap. Video is output in the RGB565 pixel format. Audio output, save states, cheats and guest memory descriptors are not implemented; the frontend reports `sample_rate = 0.0` and `retro_serialize_size()` returns `0`.

Guest file writes are stored under `<frontend save directory>/zmaeeemu/<applet-id>/` when the frontend provides a save directory, otherwise under the platform temporary directory. `retro_reset` flushes pending writes and boots a fresh machine with the same screen size and save directory.

## Core options

The ZmaeeEmu core has the following option(s) that can be tweaked from the core options menu. The default setting is bolded.

- **CPU/HLE Debug Logging** (**disabled**|enabled)

	Forward debug-level core logs to the frontend log.

The option key is `zmaeeemu_debug_logging`.

## User 1 device types

The ZmaeeEmu core supports the following device type(s) in the controls menu, bolded device types are the default for the specified user(s):

- **RetroPad** - Gamepad

## Joypad

| RetroPad Inputs                                | User 1 input descriptors |
|------------------------------------------------|--------------------------|
| ![](../image/retropad/retro_dpad_up.png)       | D-Pad Up                 |
| ![](../image/retropad/retro_dpad_down.png)     | D-Pad Down               |
| ![](../image/retropad/retro_dpad_left.png)     | D-Pad Left               |
| ![](../image/retropad/retro_dpad_right.png)    | D-Pad Right              |
| ![](../image/retropad/retro_a.png)             | Centre key (OK)          |
| ![](../image/retropad/retro_b.png)             | Right soft key (Back)    |
| ![](../image/retropad/retro_y.png)             | Left soft key (Menu)     |
| ![](../image/retropad/retro_l1.png)            | Left soft key (Menu)     |
| ![](../image/retropad/retro_r1.png)            | Right soft key (Back)    |
| ![](../image/retropad/retro_start.png)         | Call key                 |
| ![](../image/retropad/retro_select.png)        | Right soft key (Back)    |

The registered **L2** descriptor reads "Digits via keyboard"; the numeric pad itself is driven by the keyboard, not by L2.

Keyboard input through `RETRO_DEVICE_KEYBOARD` supplies digits `0`–`9`, `*` and `#`, Enter / NumPad Enter (OK), and Backspace / Escape (right soft key). Enable RetroArch's Game Focus so keys reach the core. The pointer device on port 0 provides touch presses and drags.

## Compatibility

Compatibility varies by package and companion resources. A completed boot or captured frame does not establish full gameplay. Network-dependent flows are unavailable; see the project compatibility records for per-title status and limitations.

## External links

- [ZmaeeEmu Repository](https://github.com/AloysHF/ZmaeeEmu)
- [Libretro ZmaeeEmu Core info file](https://github.com/libretro/libretro-super/blob/master/dist/info/zmaeeemu_libretro.info)
- [Report Libretro ZmaeeEmu Core Issues Here](https://github.com/AloysHF/ZmaeeEmu/issues)
