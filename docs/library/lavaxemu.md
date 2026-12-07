---
title: "LavaXEmu – LavaX core for RetroArch"
description: "RetroArch LavaXEmu core (LavaX): core options, controls and save-state compatibility. LavaX is a bytecode VM used by feature-phone .lav programs and .pac packages."
---

# LavaX (LavaXEmu)

## Background

LavaXEmu is a Rust emulator for the LavaX virtual machine, a bytecode runtime
used by feature-phone programs and games. `.lav` programs contain bytecode and
data; `.pac` packages bundle a program with companion resource files served
through a sandboxed virtual filesystem. The core executes the bytecode and
bridges the firmware services for display, input, files, time and memory.

Supported content is `.lav` programs and uncompressed `.pac` packages. Loading
a `.pac` launches its first LAV program with all embedded companion files
available; for a loose `.lav`, matching PAC files beside the program or in its
parent directory can supply missing resources when their embedded program
bytes match exactly. The
[project compatibility audit](https://github.com/AloysHF/LavaXEmu/blob/master/docs/Game-Corpus-Audit.md)
records tested titles and remaining limitations.

The LavaXEmu core has been authored by:

- LavaXEmu contributors

The LavaXEmu core is licensed under:

- [GPL-2.0-or-later](https://github.com/AloysHF/LavaXEmu/blob/master/LICENSE)

A summary of the licenses behind RetroArch and its cores can be found [here](../development/licenses.md).

## BIOS

No BIOS or firmware files are required.

## Extensions

Content that can be loaded by the LavaXEmu core has the following file extensions:

- .lav
- .pac

No RetroArch content database is currently associated with this core.

## Features

Frontend-level settings or features that the LavaXEmu core respects:

| Feature           | Supported |
|-------------------|:---------:|
| Restart           | ✔         |
| Saves             | ✕         |
| States            | ✔         |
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

## Directories

The core reports the library name 'lavaxemu_libretro'. Its core-info display name is 'LavaX (LavaXEmu)', and its installed core filename is `lavaxemu_libretro.<ext>`.

## Usage

The LavaXEmu core requires the full path to content, so content is loaded
directly from disk rather than from memory. Keep any companion `.pac` files
beside the program in their original layout; loose LAV files look up matching
resource packages in their own directory or the parent directory.

The core presents the program's native indexed-color screen (commonly 160×240)
at 60 Hz, converted to RGB565 for the frontend. Guest save data is written back
to the virtual filesystem next to the content; use RetroArch's save states for
snapshots of the full machine state.

## Core options

The LavaXEmu core has the following option(s) that can be tweaked from the core options menu. The default setting is bolded.

- **Monochrome color scheme** (**Classic (green LCD)**|White (black text))

	Color scheme used by monochrome programs. `White` shows black text on a white background; color programs are unaffected. The option applies immediately and survives save-state loads and resets.

## User 1 device types

The LavaXEmu core supports the following device type(s) in the controls menu, bolded device types are the default for the specified user(s):

- **RetroPad** - Gamepad

## Joypad

| RetroPad Inputs                                | User 1 input descriptors |
|------------------------------------------------|--------------------------|
| ![](../image/retropad/retro_dpad_up.png)       | D-Pad Up                 |
| ![](../image/retropad/retro_dpad_down.png)     | D-Pad Down               |
| ![](../image/retropad/retro_dpad_left.png)     | D-Pad Left               |
| ![](../image/retropad/retro_dpad_right.png)    | D-Pad Right              |
| ![](../image/retropad/retro_a.png)             | B                        |
| ![](../image/retropad/retro_b.png)             | N                        |
| ![](../image/retropad/retro_x.png)             | M                        |
| ![](../image/retropad/retro_y.png)             | G                        |
| ![](../image/retropad/retro_select.png)        | H                        |
| ![](../image/retropad/retro_start.png)         | J                        |
| ![](../image/retropad/retro_l1.png)            | Page Up                  |
| ![](../image/retropad/retro_r1.png)            | Page Down                |

Keyboard input is polled alongside the joypad. Letters, Enter, Escape, Space,
arrow keys, page keys and Shift use the same guest codes as the standalone
emulator; the numpad 8/2/4/6 keys send the device side keys 37/15/39/38. Enable
RetroArch's Game Focus so keys reach the core.

## Compatibility

Compatibility varies by program and companion resources. A successful boot or
captured frame does not establish full gameplay. See the project's
[workflow audit](https://github.com/AloysHF/LavaXEmu/blob/master/docs/Game-Corpus-Audit.md)
for per-title interaction and rendering results; online services and content
not present in the program or its packages are unavailable.

## External links

- [LavaXEmu Repository](https://github.com/AloysHF/LavaXEmu)
- [Libretro LavaXEmu Core info file](https://github.com/libretro/libretro-super/blob/master/dist/info/lavaxemu_libretro.info)
- [Report Libretro LavaXEmu Core Issues Here](https://github.com/AloysHF/LavaXEmu/issues)
