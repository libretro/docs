---
title: "Funtech - Super A'Can (Funacan)"
description: "Funacan is a GPL-3.0-or-later libretro core for the Funtech Super A'Can, with original BIOS boot, UM6618 video, UM6619 16-channel sound, DMA, SRAM and deterministic save states."
---

# Funtech - Super A'Can (Funacan)

## Background

**Funacan** is a libretro core for the Funtech **Super A'Can**, a 16-bit
Taiwanese home console released in 1995. The console combines a Motorola
68000, the UMC UM6618 video ASIC and the UMC UM6619 sound/system ASIC. Funacan
boots through the original BIOS and implements the documented hardware
behaviour of those chips.

The Funacan core has been authored by:

- Grgo Ružičanin

The Funacan core is licensed under:

- [GPL-3.0-or-later](https://www.gnu.org/licenses/gpl-3.0.html) (GNU GPL version 3 or later)

A summary of the licenses behind RetroArch and its cores can be found
[here](../development/licenses.md).

## Requirements

- A libretro frontend that provides the standard callbacks and a system
  directory for the BIOS, passes a real filesystem path to the cartridge
  (`need_fullpath = true`), and accepts `XRGB8888` video.
- All four Super A'Can BIOS files. They are not included.
- A legal cartridge dump in `.bin` or `.rom` format. `.zip` archives are
  handled by RetroArch's content loader.

## BIOS

Required firmware files go in the frontend's system directory under
`funacan/`, matching the `firmware*_path` entries in the core info file:

| Filename | Description | md5sum |
|:---:|:---:|:---:|
| `funacan/internal_68k.bin` | 68000 IPL/boot ROM (4096 bytes) – Required | `53c4343e062bb3b337370bbb58e64d16` |
| `funacan/internal_6502_1.bin` | UM6619 startup sound dump, first image (8192 bytes) – Required | `c5bab9c8148578cda8a7bc6098e7fb52` |
| `funacan/internal_6502_2.bin` | UM6619 startup sound dump, second image (8192 bytes) – Required | `3938e12dae1845046b3f2fa023a6a56a` |
| `funacan/umc6650.bin` | UM6650 lockout key (16 bytes) – Required | `9172d579799db373cab42638e9bc01d3` |

SHA-1 and CRC32 checksums are listed in the repository README. The core
verifies size and CRC32; a wrong or truncated file is rejected with an error
message. A flat layout (`<system>/internal_68k.bin`, …) is accepted as a
fallback, but the `funacan/` subdirectory is recommended.

## Extensions

Content that can be loaded by the Funacan core has the following file
extensions:

- `.bin`
- `.rom`

RetroArch database(s) associated with the Funacan core:

- [Funtech - Super Acan](https://github.com/libretro/libretro-database/blob/master/rdb/Funtech%20-%20Super%20Acan.rdb)

## Features

Frontend-level settings or features that the Funacan core respects:

| Feature | Supported |
|---|:---:|
| Restart | ✔ |
| Saves (battery SRAM) | ✔ |
| States | ✔ |
| Rewind | ✔ |
| Netplay | Expected to work |
| Core Options | ✔ |
| RetroAchievements | ✕ |
| RetroArch Cheats | ✕ |
| Native Cheats | ✕ |
| Controls | ✔ |
| Remapping | ✔ |
| Multi-Mouse | ✕ |
| Rumble | ✕ |
| Sensors | ✕ |
| Camera | ✕ |
| Location | ✕ |
| Subsystem | ✕ |
| Softpatching | ✕ |
| Disk Control | ✕ |
| Username | ✕ |
| Language | ✕ |
| Crop Overscan | ✔ (core option) |
| LEDs | ✕ |

Rewind was tested and confirmed working in RetroArch. Netplay is expected
to work because the core provides the deterministic, fixed-size save states
needed for rollback, but a multiplayer session has not been tested. Save
states are host-endian, so peers must use the same byte order.

## Directories

The Funacan core's library name is `Funacan`.

| Directory | File | Description |
|---|---|---|
| Save | `*.srm` | 32 KiB cartridge SRAM, when exposed by the cartridge profile |
| State | `*.state*` | Deterministic save states |
| System | `funacan/*.bin` | Required BIOS files |

## Geometry and timing

- The core's provided FPS is **59.9227434**.
- The core's sample rate is **44,744.3125 Hz**.
- The base width is **320** (or **256** in the game-selected H256 mode).
- The base height is **240**, or **224** when the game or the overscan option
  asks for the cropped aperture.
- The maximum width is **320**.
- The maximum height is **240**.
- The aspect ratio is **4:3** for both horizontal modes.

The core follows the UM6618's live width and overscan bits. A game may switch
between 256 and 320 pixels and between 240 and 224 visible lines; the core
reports new geometry to the frontend when that happens.

## Core options

The Funacan core has the following options. Defaults are bold.

- **Overscan** (`funacan_overscan`): **Hardware** | Full 240 | Cropped 224
  - **Hardware** follows `$F00008` bit 9, which many games use to hide the top
    and bottom eight scanlines.
  - **Full 240** always exposes all 240 lines.
  - **Cropped 224** always presents the 224-line CRT aperture.
- **Allow Unverified Combined ROM Data** (`funacan_allow_unverified_data`):
  **Disabled** | Enabled
  - **Disabled** rejects a combined image when a recognized program ROM is
    followed by data that does not match the expected retail data (size or
    CRC).
  - **Enabled** accepts intentionally patched data. A mismatch loads with a
    warning and generic mapping; verified images keep their retail profile.
    Only combined images are affected; split data ROMs are still verified.
    Reload content after changing the option.
  - Generic mapping starts the high ROM window at the beginning of the data
    ROM and exposes the legacy 32 KiB SAVE_RAM window to the frontend. It is
    not the verified board mapping, and the image has a different save-state
    fingerprint, so states from the verified image will not load with the
    patched image.

## User # 1 - # 2 device types

The Funacan core supports the following device type(s) in the controls menu;
the bolded device is the default:

- **Super A'Can Joypad** – Gamepad – Two-port digital pad, 12 buttons.

## Joypad

| RetroPad | Super A'Can | Physical position |
|---|---|---|
| ![](../image/retropad/retro_b.png) | A | bottom face button (blue) |
| ![](../image/retropad/retro_y.png) | X | left face button (green) |
| ![](../image/retropad/retro_select.png) | Select | left of Start |
| ![](../image/retropad/retro_start.png) | Start | right of Select |
| ![](../image/retropad/retro_dpad_up.png) | D-pad Up | D-pad |
| ![](../image/retropad/retro_dpad_down.png) | D-pad Down | D-pad |
| ![](../image/retropad/retro_dpad_left.png) | D-pad Left | D-pad |
| ![](../image/retropad/retro_dpad_right.png) | D-pad Right | D-pad |
| ![](../image/retropad/retro_a.png) | B | right face button (yellow) |
| ![](../image/retropad/retro_x.png) | Y | top face button (red) |
| ![](../image/retropad/retro_l1.png) | L | left shoulder |
| ![](../image/retropad/retro_r1.png) | R | right shoulder |

The table above is the RetroPad-to-console mapping used by the core. The
A'Can diamond is A bottom, X left, B right, Y top, while the RetroPad diamond
is B bottom, Y left, A right, X top, so the face buttons are matched by
physical position rather than by label. In the RetroArch input menu the
descriptors are labelled with the A'Can button names `A`, `B`, `X`, `Y`, `L`,
`R`, `Select`, `Start` and the D-pad. Both player ports use the same pad type.

## Compatibility

All twelve retail ROMs were manually tested and confirmed playable. This
does not mean every game was played through to its ending. See the
[compatibility report](https://github.com/grgoruzicanin/funacan-libretro/blob/main/docs/compatibility.md)
for the per-game table, SHA-1 checksums and known caveats.

## Known limitations

- The 68000 is instruction-level (Musashi); bus cycles, prefetch and
  microcode timing are not emulated cycle by cycle.
- Host and video DMA are scheduled as a four-clock grant plus four-clock read
  and write phases. Data becomes visible as each phase completes, the CPU is
  halted for the burst, and nested sprite DMA runs under the same grant.
  Individual asynchronous arbitration edges are not simulated.
- `$F00004` (horizontal position) is converted from the 68000 clock through
  master clocks to the UM6618 dot counter and materialized when read; it is
  not updated every dot.
- The core is NTSC only; there is no PAL or 50 Hz mode.
- No multitap; the retail multitap was never released.
- Rare combinations of sprite masks, blending and per-tile priorities can
  still differ from hardware; the common cases used by the tested games are
  implemented. The 128-entry descriptor table is the FPGA model; the
  hardware-notes 32-per-line/320-per-frame limits are not enforced.
- Save states use a fixed-width, pointer-free version-7 layout. They are
  host-endian; the core advertises this libretro serialization quirk.
  Versions 4–6 are incompatible. Loading is transactional. Battery
  `.srm` files are unaffected by the state-format change.

## External links

- [Funacan source repository](https://github.com/grgoruzicanin/funacan-libretro)
- [Funacan core info file](https://github.com/grgoruzicanin/funacan-libretro/blob/v1.0.3/funacan_libretro.info)
- [Report Funacan issues](https://github.com/grgoruzicanin/funacan-libretro/issues)
- [MAME Super A'Can hardware reference](https://github.com/mamedev/mame/blob/master/src/mame/umc/supracan.cpp)
- [MiSTer Super A'Can hardware research](https://github.com/MiSTer-devel/SuperACan_MiSTer)
