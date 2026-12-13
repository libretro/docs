---
title: "VXP (VxpEmu) – VRE / MRE core for RetroArch"
description: "RetroArch VxpEmu core (Vogins VRE / MediaTek MRE): controls and compatibility. VXP and AXF packages hold native ARM code and resources for feature-phone applications."
---

# VXP (VxpEmu)

## Background

VxpEmu is a Rust emulator for the VRE and MRE application platforms — the download-and-run ecosystems used on Vogins and MediaTek-based feature phones from 2009 into the early 2020s. Packages contain native ARM code, tag metadata, and resources; the core executes guest code with a pure-Rust ARMv5TE/Thumb interpreter and bridges the platform's `vm_` services.

Supported content is `.vxp` packages from the MRE and later VRE generations, and `.axf` ELF packages from VRE 1.x. The [project compatibility records](https://github.com/AloysHF/VxpEmu/blob/master/docs/Game-Compatibility.md) describe tested titles and remaining limitations.

The VxpEmu core has been authored by:

- VxpEmu contributors

The VxpEmu core is licensed under:

- [GPL-3.0-or-later](https://github.com/AloysHF/VxpEmu/blob/master/LICENSE)

A summary of the licenses behind RetroArch and its cores can be found [here](../development/licenses.md).

## BIOS

No BIOS or firmware files are required.

## Extensions

Content that can be loaded by the VxpEmu core has the following file extensions:

- .vxp
- .axf

No RetroArch content database is currently associated with this core.

## Features

Frontend-level settings or features that the VxpEmu core respects:

| Feature           | Supported |
|-------------------|:---------:|
| Restart           | ✔         |
| Saves             | ✔         |
| States            | ✔         |
| Rewind            | ✕         |
| Netplay           | ✕         |
| Core Options      | ✕         |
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

## Directories

The core reports the library name 'vxpemu'. Its core-info display name is 'VXP (VxpEmu)', and its installed core filename is `vxpemu_libretro.<ext>`.

## Usage

The VxpEmu core requires the full path to content, so content is loaded directly from disk rather than from memory; the loader uses the file extension to select the package layout.

A resolution hint in the content filename or its parent directory sets the emulated panel dimensions. The default is 240x320; hints such as 240x400 or 320x480 select the corresponding RGB565 panel size.

Video is output in the RGB565 pixel format. The core declares a 44.1 kHz frontend timing rate, but guest audio is not produced yet — mixed audio calls report playback unavailable so titles can keep rendering with sound disabled.

Save states are supported. A whole-machine snapshot is encoded with bincode, compressed with LZ4, and guarded by a versioned header plus a CRC32 checksum. A state is bound to the package it was saved with and is rejected if loaded into different content. This build writes save-state format version 5 and also reads version 4. Guest file writes persist separately under the content save directory; seed files placed there are loaded at boot.

## User 1 device types

The VxpEmu core supports the following device type(s) in the controls menu, bolded device types are the default for the specified user(s):

- **RetroPad** - Gamepad

## Joypad

| RetroPad Inputs                                | User 1 input descriptors |
|------------------------------------------------|--------------------------|
| ![](../image/retropad/retro_b.png)             | OK (confirm)             |
| ![](../image/retropad/retro_a.png)             | OK (confirm)             |
| ![](../image/retropad/retro_x.png)             | Right Soft Key           |
| ![](../image/retropad/retro_y.png)             | Left Soft Key            |
| ![](../image/retropad/retro_start.png)         | Digit 5                  |
| ![](../image/retropad/retro_select.png)        | Star                     |
| ![](../image/retropad/retro_dpad_up.png)       | D-Pad Up                 |
| ![](../image/retropad/retro_dpad_down.png)     | D-Pad Down               |
| ![](../image/retropad/retro_dpad_left.png)     | D-Pad Left               |
| ![](../image/retropad/retro_dpad_right.png)    | D-Pad Right              |

## Compatibility

Compatibility varies by package. A rendered startup screen or frame does not establish full gameplay. Online authentication, network services, and remote content are unavailable; see the project compatibility records for per-title status and limitations.

## External links

- [VxpEmu Repository](https://github.com/AloysHF/VxpEmu)
- [Libretro VxpEmu Core info file](https://github.com/libretro/libretro-super/blob/master/dist/info/vxpemu_libretro.info)
- [Report Libretro VxpEmu Core Issues Here](https://github.com/AloysHF/VxpEmu/issues)
