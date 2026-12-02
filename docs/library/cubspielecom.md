---
title: "Cub Spiele.Com – Tiger Game.com core for RetroArch"
description: "RetroArch Cub Spiele.Com core (Tiger Game.com): BIOS, core options, controls, and dual-cartridge subsystem."
---

# Tiger - Game.com (Cub Spiele.Com)

## Background

**Cub Spiele.Com** is a pure-C99, cycle-accurate emulator for the 1997 **Tiger Game.com** (Sharp SM8521) handheld console, featuring 200x160 2-bpp STN LCD rendering, authentic 28mm internal speaker DSP filtering, touchscreen & right-stick virtual stylus input, battery-backed NVRAM saves, and dual-cartridge slot support.

The Cub Spiele.Com core has been authored by

- AJ Ryan (ONLYUSEmeFEET)

The Cub Spiele.Com core is licensed under

- [BSD-3-Clause](https://github.com/ONLYUSEmeFEET/cubspielecom-libretro/blob/main/LICENSE)

A summary of the licenses behind RetroArch and its cores can be found [here](../development/licenses.md).

## BIOS

Required or optional firmware files go in RetroArch's `system` directory (or `system/gamecom/`).

| Filename | Description | Optional |
| :--- | :--- | :---: |
| `gamecom.zip` | Game.com BIOS archive containing `internal.bin` and `external.bin` | Optional (if loose files provided) |
| `gamecom/internal.bin` | Game.com 4KB Internal BIOS | Optional (if `gamecom.zip` provided) |
| `gamecom/external.bin` | Game.com 256KB External Kernel BIOS | Optional (if `gamecom.zip` provided) |

## Extensions

Content that can be loaded by the Cub Spiele.Com core has the following file extensions:

- `.tgc`
- `.bin`
- `.rom`

RetroArch database(s) that are associated with the Cub Spiele.Com core:

- [Tiger - Game.com](https://github.com/libretro/libretro-database/blob/master/rdb/Tiger%20-%20Game.com.rdb)

## Features

Frontend-level settings or features that the Cub Spiele.Com core respects.

| Feature | Supported |
| :--- | :---: |
| Restart | ✔ |
| Saves | ✔ |
| States | ✔ |
| Rewind | ✔ |
| Netplay | ✕ |
| Core Options | ✔ |
| RetroArch Cheats | ✕ |
| RetroAchievements | ✔ |
| RetroArch Screenshots | ✔ |
| Run-Ahead | ✔ |
| Disk Control | ✕ |
| Load Subsystem | ✔ |

### Directories

The Cub Spiele.Com core's library name is `Cub Spiele.Com`.

The Cub Spiele.Com core saves/loads to/from these directories.

**Frontend's Save directory**

| File | Description |
| :--- | :--- |
| `*.srm` | 8KB battery-backed NVRAM (`$E000–$FFFF`, stores high scores, PDA data, and puzzle progress) |

**Frontend's State directory**

| File | Description |
| :--- | :--- |
| `*.state#` | State |

### Geometry and timing

- The Cub Spiele.Com core's core provided FPS is `60` Hz (in `60 Hz Real-Time` pacing mode) or `~74.20` Hz (in `Native ~74 Hz` hardware pacing mode)
- The Cub Spiele.Com core's core provided sample rate is `44100` Hz
- The Cub Spiele.Com core's base width is `200`
- The Cub Spiele.Com core's base height is `160`
- The Cub Spiele.Com core's max width is `200`
- The Cub Spiele.Com core's max height is `160`
- The Cub Spiele.Com core's core provided aspect ratio is `5/4` (`1.25`)

## Core options

The Cub Spiele.Com core has the following option(s) that can be tweaked from the core options menu. The default setting is bolded.

Settings with `(Restart)` means that core has to be closed for the new setting to be applied on next launch.

### Video

- **LCD Color Palette** [`cubspielecom_palette`] (**olive**|grayscale|pocket|high_contrast)

    Select the 4-shade passive-matrix STN LCD color preset (`olive` uses the calibrated reflective olive-green `#b9c48a` palette).

- **LCD Contrast Wheel** [`cubspielecom_contrast`] (**100**|115|85|70)

    Adjust LCD contrast, modeling the physical Game.com side contrast wheel.

- **STN LCD Ghosting** [`cubspielecom_ghosting`] (**off**|light|medium|heavy)

    Simulate passive-matrix STN LCD frame persistence.

### Input

- **Touch Grid & Cursor Overlay** [`cubspielecom_touch_cursor`] (**cell_highlight**|full_grid|crosshair|disabled)

    Highlight the active 16x16 hardware cell of the Game.com's 13x10 touch matrix.

- **Touch Cursor Auto-Hide** [`cubspielecom_cursor_autohide`] (**disabled**|3s|5s)

    Optionally hide the touch cursor after a period of pointer inactivity.

- **Stylus Click Mode** [`cubspielecom_touch_mode`] (**single_click**|hold)

    `single_click` uses a FIFO tap queue with guaranteed release gaps so rapid clicks never drop.

- **Right Stick Virtual Stylus** [`cubspielecom_analog_stylus`] (**enabled**|disabled)

    Allow moving the touch cursor with the Right Analog Stick and tapping with `R2` or `R3`.

### System

- **Fast Boot (Skip 3D Globe)** [`cubspielecom_fast_boot`] (**disabled**|enabled)

    Fast-forward through the Game.com BIOS 3D Globe animation on reset/load.

- **28mm Internal Speaker Filter** [`cubspielecom_speaker_filter`] (**enabled**|disabled)

    Apply the 310 Hz – 3,450 Hz Game.com 28mm speaker band-pass and soft-clip filter.

- **Tear-Free V-Sync Latch** [`cubspielecom_vsync`] (**enabled**|disabled)

    Latch all 200 LCD columns coherently at VBlank entry to prevent tearing.

- **Frame Pacing** [`cubspielecom_timing`] (**60hz_realtime**|native_74hz)

    `60hz_realtime` runs exact 4.9152 MHz timing (81,920 cycles/frame) for smooth pacing on standard 60 Hz monitors; `native_74hz` runs native LCH/LCV ~74.20 Hz scanout timing.

## Dual-Cartridge Subsystem

Cub Spiele.Com supports the original Tiger Game.com's dual cartridge bays via RetroArch's **Load Subsystem** (`Dual Cartridge (Slot 1 + Slot 2)` / `gamecom_dual_cart`), allowing two `.tgc`/`.bin`/`.rom` cartridges to be loaded simultaneously and selected from the BIOS main menu.

## Controllers

The Cub Spiele.Com core supports the following device type(s) in the controls menu, bolded device types are the default for the specified user(s):

### User 1 device types

- None – Input disabled.
- **RetroPad** – Joypad + Pointer / Touch Screen.

### Controller tables

#### Joypad

| RetroPad Input | Game.com Input |
| :--- | :--- |
| D-Pad Up / Down / Left / Right | D-Pad Up / Down / Left / Right |
| B | A Button |
| A | B Button |
| Y | C Button |
| X | D Button |
| Select | Menu |
| Start | Pause |
| L | Sound |
| R | Power / Reset |
| Right Analog Stick | Virtual Stylus Cursor |
| R2 / R3 | Virtual Stylus Tap |

#### Pointer / Touchscreen

- Mouse cursor or touchscreen taps directly map to the Tiger Game.com's 13x10 resistive touch matrix.

## External Links

- [Cub Spiele.Com Libretro Repository](https://github.com/ONLYUSEmeFEET/cubspielecom-libretro)
- [Cub Spiele.Com Standalone Repository](https://github.com/ONLYUSEmeFEET/Cub-Spiele.Com)
- [Report Cub Spiele.Com Core Issues Here](https://github.com/ONLYUSEmeFEET/cubspielecom-libretro/issues)
- [Libretro Cub Spiele.Com Core info file](https://github.com/libretro/libretro-super/blob/master/dist/info/cubspielecom_libretro.info)
