---
title: "Gearboy – Nintendo Game Boy / Color / Super Game Boy core for RetroArch"
description: "Set up Game Boy, Game Boy Color and Super Game Boy games in RetroArch, including boot ROMs, link play, Barcode Boy and PS/2 keyboard input."
---

# Nintendo - Game Boy / Color / Super Game Boy (Gearboy)

## Background

Gearboy is an open source, cross-platform Nintendo Game Boy (DMG), Game Boy Color (GBC), and Super Game Boy (SGB) emulator written in C++.

- Accurate emulation with support for ROM-only cartridges and MBC1, MBC1M, MBC2, MBC3, MBC5, MBC6, MBC7, HuC-1, HuC-3, MMM01, Pocket Camera, TAMA5, Wisdom Tree, M161, Sachen MMC1/MMC2, PKJD, Bung/EMS, Poke 2-in-1, Rocket Games, BHGOS, Li Cheng, NT newer, GGB81, Hitek, VF001, VF001 (SL), Sintax, NT old 1 and NT old 2 mappers.
- Game Boy Color support.
- Super Game Boy support, including borders and color palettes.
- Game Link Cable support with two systems, independent controllers, configurable screens and audio, and two-ROM subsystem loading.
- PS/2 keyboard input for LSDj and other compatible software.
- Barcode Boy support with built-in cards and custom 13-digit barcodes.
- Battery-backed RAM save support.
- Save states.
- Boot ROM (BIOS) support.
- Game Genie and GameShark cheat support.
- Supported platforms (libretro): Windows, Linux, macOS, Raspberry Pi, Android, iOS, tvOS, webOS, PlayStation Vita, PlayStation 3, Nintendo 3DS, Nintendo GameCube, Nintendo Wii, Nintendo Wii U, Nintendo Switch, Nintendo Switch 2, Emscripten, Classic Mini systems (NES, SNES, C64, ...), OpenDingux, RetroFW and QNX.

The Gearboy core has been authored by:

- [Nacho Sanchez (drhelius)](https://github.com/drhelius)

The Gearboy core is licensed under:

- [GPLv3](https://github.com/drhelius/Gearboy/blob/master/LICENSE)

A summary of the licenses behind RetroArch and its cores can be found [here](../development/licenses.md).

## BIOS

All four BIOS files are optional.

When enabled, a boot ROM runs as it does on original hardware. Invalid ROMs may fail to boot, and the selected boot ROM may enable hardware differences for systems such as Game Boy Pocket or Game Boy Advance.

!!! attention
	Place the files in RetroArch's system directory. For `dmg_boot.bin` or `cgb_boot.bin`, enable [DMG Bootrom](#core-options) or [GBC Bootrom](#core-options) and restart the game. Gearboy detects the Super Game Boy BIOS automatically.

| Filename     | Description                        | Size       | md5sum                           |
|:------------:|:----------------------------------:|:----------:|:--------------------------------:|
| dmg_boot.bin | Game Boy boot ROM - Optional       | 256 bytes  | 32fbbd84168d3482956eb3c5051637f5 |
| cgb_boot.bin | Game Boy Color boot ROM - Optional | 2304 bytes | dbfce9db9deaa2567f6a84fde55f9680 |
| SGB1.sfc     | Super Game Boy BIOS - Optional     | 256 KiB    | b15ddb15721c657d82c5bab6db982ee9 |
| SGB2.sfc     | Super Game Boy 2 BIOS - Optional   | 512 KiB    | 8ecd73eb4edf7ed7e81aef1be80031d5 |

Gearboy also accepts other DMG and CGB boot ROMs of the sizes shown above.

The Super Game Boy BIOS is the SNES cartridge ROM. Gearboy reads its default palette and border from it in Super Game Boy mode, and shows that border until the game sends its own. `SGB1.sfc` can be any of the three Super Game Boy revisions (Japan, Rev 1 or Rev 2; the checksum above is one of them) and `SGB2.sfc` is Super Game Boy 2 (Japan). Other files are ignored, and `SGB1.sfc` is tried first. It is not used in linked mode.

## Extensions

Gearboy supports the following file extensions.

- .gb
- .dmg
- .gbc
- .cgb
- .sgb

RetroArch database(s) that are associated with the Gearboy core:

- [Nintendo - Game Boy](https://github.com/libretro/libretro-database/blob/master/rdb/Nintendo%20-%20Game%20Boy.rdb)
- [Nintendo - Game Boy Color](https://github.com/libretro/libretro-database/blob/master/rdb/Nintendo%20-%20Game%20Boy%20Color.rdb)

## Features

Frontend-level settings or features that the Gearboy core respects.

| Feature           | Supported |
|-------------------|:---------:|
| Restart           | ✔         |
| Screenshots       | ✔         |
| Saves             | ✔         |
| States            | ✔         |
| Rewind            | ✔         |
| Run-Ahead         | ✔         |
| Netplay           | ✔         |
| Core Options      | ✔         |
| [Memory Monitoring (achievements)](../guides/memorymonitoring.md) | ✔         |
| RetroArch Cheats - Game Genie | ✔         |
| RetroArch Cheats - GameShark | ✔         |
| Native Cheats     | ✕         |
| Controls          | ✔         |
| Remapping         | ✔         |
| Multi-Mouse       | ✕         |
| Rumble            | ✕         |
| Sensors           | ✔         |
| Camera            | ✕         |
| Location          | ✕         |
| Subsystem         | ✔         |
| [Softpatching](../guides/softpatching.md) | ✔         |
| Disk Control      | ✕         |
| Username          | ✕         |
| Language          | ✕         |
| Crop Overscan     | ✕         |
| LEDs              | ✕         |

Achievements are supported in single-player mode and disabled in linked sessions. In linked mode, the same enabled Game Genie and GameShark cheat entries apply to both Screen 1 and Screen 2, including when using the two-ROM subsystem. Several codes can be joined with `+` in one cheat entry.

Save states, and therefore rewind and run-ahead, are unavailable while a boot ROM is executing.

### Directories

The Gearboy core's library name is 'Gearboy'.

The Gearboy core saves/loads to/from these directories.

**Frontend's Save directory**

| File  | Description            |
|:-----:|:----------------------:|
| *.srm | Cartridge battery save |
| *.rtc | Real time clock save   |
| *.srm2 | Screen 2 cartridge battery save in linked mode |
| *.rtc2 | Screen 2 real time clock save in linked mode |

**Frontend's State directory**

| File     | Description |
|:--------:|:-----------:|
| *.state# | State       |

### Geometry and timing

- The Gearboy core's provided FPS is 59.7275005696
- The Gearboy core's provided sample rate is 44100 Hz
- The Gearboy core's base size is 160x144, or 256x224 when an SGB border is displayed
- Linked mode displays 320x144 horizontally, 160x288 vertically, or 160x144 when only one screen is selected
- The Gearboy core's max width is 320
- The Gearboy core's max height is 288
- The Gearboy core's provided aspect ratio is 10:9 for a single handheld screen, 8:7 with an SGB border, 20:9 for two horizontal screens, and 5:9 for two vertical screens

## Barcode Boy

**Barcode Boy Mode** defaults to *Auto*, which attaches the accessory to games recognized by the ROM database. For unrecognized or patched compatible games, select *Enabled*, choose **Close Content**, then load the ROM again. **Restart** alone does not apply changes to this option.

Choose a **Barcode Boy Card**, or select *Custom* and set **Barcode Boy Custom Digit 1-13** from left to right. Resume the game and press **Scan Barcode** (RetroPad R, the right shoulder button on port 1) when the game is ready to read a card. Changing the card or digits does not scan automatically.

Barcode Boy uses the serial port and is disabled in Game Link Cable sessions. Frontends that support conditional option visibility hide the card selector when Barcode Boy is inactive and show the custom digits only when *Custom* is selected.

## Game Link Cable

Enable **Game Link Cable Enable (restart)**, choose **Close Content**, then load the ROM again to run two independent copies of the same ROM. Controller port 1 controls Screen 1, and controller port 2 controls Screen 2. Both machines continue running when only one screen is displayed. RetroArch's **Restart** action resets the existing machine or linked pair and preserves battery memory. It does not apply changes to Game Link Cable Enable; both enabling and disabling this option require **Close Content** followed by loading the ROM again.

To link different ROMs, load the **2 Player Game Boy Link** subsystem (`gb_link_2p`) and select a ROM for each screen. Selecting this subsystem enables linked mode regardless of the enable option. A command-line example is:

```sh
retroarch -L gearboy_libretro.so --subsystem gb_link_2p first.gb second.gb
```

Use the core library extension for your platform (`.dylib` on macOS or `.dll` on Windows). The subsystem can also load the same ROM into both slots.

Linked mode supports DMG and CGB games, including CGB fast serial and double-speed operation. Super Game Boy mode and borders are disabled while linking. Both machines run inside one core instance; this does not connect to desktop Gearboy link sessions.

### Linked saves

When loading a single ROM in linked mode, Screen 1 keeps its usual frontend-managed `.srm` and `.rtc` files. Screen 2 uses `<content name>.srm2` and `<content name>.rtc2` in the frontend's save directory, or alongside the ROM if no save directory is provided. Screen 2's files are restored when content loads and written when content unloads or the core shuts down. Content supplied without a path has no automatic Screen 2 battery filename.

The two-ROM subsystem exposes both cartridges' save RAM and RTC to the frontend. Screen 1 uses `.srm` and `.rtc`; Screen 2 uses `.srm2` and `.rtc2`. The separate extensions prevent the saves from overwriting each other when both slots load the same ROM.

Linked save states contain both machines, both screens, and serial transfers in progress. They use a separate format from single-player states.

## Core options

Open **Quick Menu > Core Options** to change these settings. Defaults are shown in **bold**.

For settings marked (restart), choose **Quick Menu > Restart**. For **Game Link Cable Enable**, **Barcode Boy Mode** and **PS/2 Keyboard Mode**, choose **Close Content** and load the ROM again.

- **Game Boy Model (restart)** [gearboy_model] (**Auto**|Game Boy DMG|Game Boy Advance)

	Select which hardware/model is emulated.

	- *Auto* selects the best hardware based on the ROM header.
    - *Game Boy DMG* forces original Game Boy hardware.
    - *Game Boy Advance* emulates Game Boy Advance hardware behavior when running Game Boy and Game Boy Color games. Game Boy Advance ROMs are not supported.

- **Mapper (restart)** [gearboy_mapper] (**Auto**|ROM Only|MBC 1|MBC 2|MBC 3|MBC 5|MBC 1 Multicart|HuC 1|HuC 3|MMM01|Camera|MBC 7|TAMA5|Wisdom Tree|M161|Sachen MMC1|Sachen MMC2|PKJD|Bung/EMS|Poke 2-in-1|MBC 6|Rocket Games|BHGOS|Li Cheng|NT newer|GGB81|Hitek|VF001|VF001 (SL)|Sintax|NT old 1|NT old 2)

	Select which Memory Bank Controller (MBC or mapper) is emulated.

	- *Auto* detects the mapper from the loaded ROM, including cartridge database overrides.
    - *ROM Only* forces no MBC.
    - *MBC 1* forces MBC 1.
    - *MBC 2* forces MBC 2.
    - *MBC 3* forces MBC 3.
    - *MBC 5* forces MBC 5.
    - *MBC 1 Multicart* forces MBC 1 Multicart.
    - *HuC 1* forces HuC 1.
    - *HuC 3* forces HuC 3.
    - *MMM01* forces MMM01.
    - *Camera* forces the Pocket Camera mapper. Host-camera input is not supported.
    - *MBC 7* forces MBC 7.
    - *TAMA5* forces TAMA5.
	- *Wisdom Tree* forces the Wisdom Tree mapper.
	- *M161* forces the M161 mapper.
	- *Sachen MMC1* forces the Sachen MMC1 mapper.
	- *Sachen MMC2* forces the Sachen MMC2 mapper.
	- *PKJD* forces the PKJD mapper.
	- *Bung/EMS* forces the Bung/EMS flash cartridge mapper.
	- *Poke 2-in-1* forces the Poke 2-in-1 mapper.
	- *MBC 6* forces the MBC6 (Net de Get) mapper.
	- *Rocket Games* forces the Rocket Games mapper.
	- *BHGOS* forces the BHGOS multicart mapper.
	- *Li Cheng* forces the Li Cheng mapper.
	- *NT newer* forces the NT newer mapper.
	- *GGB81* forces the GGB81 mapper.
	- *Hitek* forces the Hitek mapper.
	- *VF001* forces the VF001 mapper.
	- *VF001 (SL)* forces the VF001 (SL) mapper variant.
	- *Sintax* forces the Sintax mapper.
	- *NT old 1* forces the NT old 1 mapper.
	- *NT old 2* forces the NT old 2 mapper.

- **Super Game Boy (restart)** [gearboy_sgb] (**Enabled**|Disabled)

	Run compatible games in Super Game Boy mode. Disable this option to run them as standard Game Boy games. Linked mode always disables Super Game Boy mode.

- **Super Game Boy for All Games (restart)** [gearboy_sgb_all_games] (**Disabled**|Enabled)

	When enabled and an SGB BIOS (`SGB1.sfc` or `SGB2.sfc`) is in the system directory, regular Game Boy (DMG) games also run in Super Game Boy mode, using the BIOS default palette and border. Game Boy Color games are not affected.

- **Super Game Boy Border** [gearboy_sgb_border] (**Enabled**|Disabled)

	Display the Super Game Boy border around the game screen. Disable this option to show only the 160x144 game screen.

- **DMG Palette** [gearboy_palette] (**Original**|Sharp|B/W|Autumn|Soft|Slime|Frost|Jade|Sunset)

	Choose the colors used for the four shades of the original Game Boy screen.

- **GBC Color Correction** [gearboy_color_correction] (**Disabled**|Enabled)

	Enables color correction for Game Boy Color games to simulate the original GBC LCD screen output.

- **No Sprite Limit** [gearboy_no_sprite_limit] (**Disabled**|Enabled)

	Remove the per-line sprite limit to reduce flickering. This may cause glitches in games that rely on the hardware limit.

- **DMG Bootrom (restart)** [gearboy_bootrom_dmg] (**Disabled**|Enabled)

	Enable or disable the original Game Boy bootrom. For this to work, the `dmg_boot.bin` file must exist in RetroArch's system directory.

- **GBC Bootrom (restart)** [gearboy_bootrom_gbc] (**Disabled**|Enabled)

	Enable or disable the Game Boy Color bootrom. For this to work, the `cgb_boot.bin` file must exist in RetroArch's system directory.

- **Allow Up+Down / Left+Right** [gearboy_up_down_allowed] (**Disabled**|Enabled)

	Allow pressing, quickly alternating, or holding both left and right, or up and down, at the same time. This may cause movement-based glitches in some games.

- **Tilt Source (MBC7)** [gearboy_tilt_source] (**Mouse**|Sensor|Analog Stick)

	Select the input source for MBC7 tilt controls. *Analog Stick* uses the left analog stick. *Sensor* requires a frontend and device that support accelerometer input.

- **Sensor Sensitivity X (MBC7)** [gearboy_sensor_sensitivity_x] (**5**|1-10)

	Set the horizontal sensitivity when using sensor input for MBC7 tilt controls.

- **Sensor Sensitivity Y (MBC7)** [gearboy_sensor_sensitivity_y] (**5**|1-10)

	Set the vertical sensitivity when using sensor input for MBC7 tilt controls.

- **Sensor Invert X (MBC7)** [gearboy_sensor_invert_x] (**Disabled**|Enabled)

	Invert the horizontal axis when using sensor input for MBC7 tilt controls.

- **Sensor Invert Y (MBC7)** [gearboy_sensor_invert_y] (**Disabled**|Enabled)

	Invert the vertical axis when using sensor input for MBC7 tilt controls.

- **Mouse Sensitivity X (MBC7)** [gearboy_mouse_sensitivity_x] (**5**|1-10)

	Set the horizontal sensitivity when using mouse input for MBC7 tilt controls.

- **Mouse Sensitivity Y (MBC7)** [gearboy_mouse_sensitivity_y] (**5**|1-10)

	Set the vertical sensitivity when using mouse input for MBC7 tilt controls.

- **Mouse Invert X (MBC7)** [gearboy_mouse_invert_x] (**Disabled**|Enabled)

	Invert the horizontal axis when using mouse input for MBC7 tilt controls.

- **Mouse Invert Y (MBC7)** [gearboy_mouse_invert_y] (**Disabled**|Enabled)

	Invert the vertical axis when using mouse input for MBC7 tilt controls.

- **Analog Sensitivity X (MBC7)** [gearboy_analog_sensitivity_x] (**5**|1-10)

	Set the horizontal sensitivity when using analog stick input for MBC7 tilt controls.

- **Analog Sensitivity Y (MBC7)** [gearboy_analog_sensitivity_y] (**5**|1-10)

	Set the vertical sensitivity when using analog stick input for MBC7 tilt controls.

- **Analog Invert X (MBC7)** [gearboy_analog_invert_x] (**Disabled**|Enabled)

	Invert the horizontal axis when using analog stick input for MBC7 tilt controls.

- **Analog Invert Y (MBC7)** [gearboy_analog_invert_y] (**Disabled**|Enabled)

	Invert the vertical axis when using analog stick input for MBC7 tilt controls.

- **PS/2 Keyboard Mode (restart)** [gearboy_ps2_keyboard] (**Auto**|Disabled|Enabled)

	*Auto* attaches a PS/2 keyboard for LSDj and ROMs that declare keyboard support in the XT header. *Disabled* disconnects it. *Enabled* forces it on for other ROMs. Game Link Cable and Barcode Boy share the serial port with the keyboard, so only one can be active. Turn on [Game Focus](../guides/input-and-controls.md#cores-with-direct-keyboard-input) with **Scroll Lock** before typing to avoid triggering RetroArch hotkeys.

- **Barcode Boy Mode (restart)** [gearboy_barcode_boy] (**Auto**|Disabled|Enabled)

	Select whether to attach Barcode Boy. *Auto* uses ROM database detection; *Enabled* supports unrecognized or patched compatible ROMs. Game Link Cable mode always disables Barcode Boy. After changing this option, choose **Close Content** and load the ROM again.

- **Barcode Boy Card** [gearboy_barcode] (**Custom**|built-in cards)

	Select a built-in card for Battle Space, Family Jockey 2, Famista 3, Kattobi Road or Monster Maker, or choose *Custom* to enter a barcode. Resume the game and press **Scan Barcode** (RetroPad R) to scan the selected card.

- **Barcode Boy Custom Digit 1-13** [gearboy_barcode_digit_1] through [gearboy_barcode_digit_13] (**0**|0-9)

	Each option sets one digit of the custom 13-digit barcode, from left to right. These options are used when **Barcode Boy Card** is *Custom*. All digits default to 0.

- **Game Link Cable Enable (restart)** [gearboy_link_enable] (**Disabled**|Enabled)

	Run two linked Game Boy systems. Loading one ROM runs an independent copy on each screen. After changing this option, choose **Close Content** and load the ROM again; **Restart** alone is not sufficient. Use the [two-ROM subsystem](#game-link-cable) to load different ROMs.

- **Dual Screen Placement** [gearboy_link_placement] (**Horizontal**|Vertical)

	Arrange both screens side by side or one above the other. This setting changes immediately.

- **Dual Screen Switch** [gearboy_link_switch] (**Disabled**|Enabled)

	Swap the positions of the two screens. Controller assignments, screen selection and audio selection continue to refer to the original screen numbers.

- **Dual Screen Selection** [gearboy_link_screen] (**Both Screens**|Screen 1|Screen 2)

	Display both machines or only the selected screen. Both machines keep running.

- **Dual Screen Audio** [gearboy_link_audio] (**Screen 1**|Screen 2|Mix)

	Play audio from the selected machine, or mix both stereo outputs at half volume each.

## Joypad

Select **Joypad Auto** or **Nintendo Game Boy** as the port device type. **Joypad Port Empty** disables the joypad buttons.

The same mapping applies to both ports in linked mode. Port 1 controls Screen 1 and port 2 controls Screen 2, including after swapping or hiding screens. Single-player mode uses port 1, and ports 2 to 4 control players 2 to 4 in Super Game Boy multiplayer games.

![](../image/controller/gb.png)

| User 1 / User 2 input descriptors | RetroPad Inputs                             |
|--------------------------|---------------------------------------------|
| B                        | ![](../image/retropad/retro_b.png)          |
| Select                   | ![](../image/retropad/retro_select.png)     |
| Start                    | ![](../image/retropad/retro_start.png)      |
| Up                       | ![](../image/retropad/retro_dpad_up.png)    |
| Down                     | ![](../image/retropad/retro_dpad_down.png)  |
| Left                     | ![](../image/retropad/retro_dpad_left.png)  |
| Right                    | ![](../image/retropad/retro_dpad_right.png) |
| A                        | ![](../image/retropad/retro_a.png)          |
| Scan Barcode (port 1, Barcode Boy only) | ![](../image/retropad/retro_r1.png) |

## Compatibility

- [Gearboy Accuracy Tests](https://github.com/drhelius/Gearboy#accuracy-tests)

## External Links

- [Official Gearboy GitHub Repository](https://github.com/drhelius/Gearboy)
- [Libretro Gearboy Core info file](https://github.com/libretro/libretro-super/blob/master/dist/info/gearboy_libretro.info)
- [Report Libretro Gearboy Core Issues Here](https://github.com/drhelius/Gearboy/issues)

### See also

#### Nintendo - Game Boy (+ Color)

- [Nintendo - Game Boy / Color (Emux GB)](emux_gb.md)
- [Nintendo - Game Boy / Color (Gambatte)](gambatte.md)
- [Nintendo - Game Boy / Color (SameBoy)](sameboy.md)
- [Nintendo - Game Boy / Color (TGB Dual)](tgb_dual.md)
- [Nintendo - Game Boy Advance (mGBA)](mgba.md)
- [Nintendo - Game Boy Advance (VBA-M)](vba_m.md)
- [Nintendo - SNES / Famicom (higan Accuracy)](higan_accuracy.md)
- [Nintendo - SNES / Famicom (nSide Balanced)](nside_balanced.md)
- [Nintendo - SNES / Famicom (Mesen-S)](mesen-s.md)
