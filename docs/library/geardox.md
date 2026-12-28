---
title: "Geardox – DOS core for RetroArch"
description: "Run DOS games in RetroArch with Geardox. Load folders, archives and disk images, choose PC hardware and configure gamepads, keyboard and mouse."
---

# DOS (Geardox)

## Background

Geardox is an open source, cross-platform MS-DOS PC emulator written in C++.

- 386, 486, Pentium, Pentium MMX and Pentium II emulation with configurable CPU speed, RAM and FPU.
- CPU dynamic recompiler (dynarec) on supported platforms.
- Built-in game database and `.gdox` descriptors for automatic game configuration and startup.
- CGA, EGA, VGA, Hercules, Cirrus Logic SVGA, 3dfx Voodoo Graphics, Voodoo2 and Voodoo2 SLI support.
- PC speaker, AdLib, Sound Blaster up to the AWE32, Gravis UltraSound, Disney Sound Source and MPU-401 with built-in MT-32 and General MIDI synthesizers.
- Two floppy drives, IDE hard disks and an ATAPI CD-ROM drive with disc swapping.
- Keyboard, virtual keyboard, PS/2 and serial mice, joysticks and automatic gamepad mappings.
- Network and serial links through RetroArch netplay.
- Supported platforms (libretro): Windows, Linux, macOS, Raspberry Pi, Android, iOS, tvOS, webOS, PlayStation 3, Nintendo GameCube, Nintendo Wii U, Nintendo Switch, Nintendo Switch 2, Emscripten, Classic Mini systems (NES, SNES, C64, ...), OpenDingux, RetroFW and QNX.

See the [Geardox wiki](https://github.com/drhelius/Geardox/wiki) for the full [libretro core guide](https://github.com/drhelius/Geardox/wiki/Libretro-Core).

The Geardox core has been authored by:

- [Nacho Sanchez (drhelius)](https://github.com/drhelius)

The Geardox core is licensed under:

- [GPLv3](https://github.com/drhelius/Geardox/blob/main/LICENSE)

A summary of the licenses behind RetroArch and its cores can be found [here](../development/licenses.md).

## BIOS

Geardox includes SeaBIOS, SeaVGABIOS and FreeDOS. No external BIOS or DOS files are required.

Optional MS-DOS setup disks, drivers, the AWE32 ROM and MIDI files go in the frontend's [system directory](#directories).

## Extensions

Content that can be loaded by the Geardox core has the following file extensions:

- .gdox (game descriptor)
- .exe, .com, .bat (DOS program or batch file)
- .zip (game files or floppy images)
- .cue, .ins, .chd, .iso, .gog (CD-ROM)
- .img, .ima, .vfd, .flp, .dsk, .d77, .d88, .hdm, .xdf, .mfm, .bin (floppy disk)
- .hdd, .img, .hdm, .vhd, .chd, .h0, .h1, .h2, .h3 (hard disk)
- .m3u (disk playlist)

For multi-track CDs, load the `.cue` file. Geardox detects the type of disk in a `.chd`. It treats `.img` and `.hdm` files larger than 8 MB as hard disks and the rest as floppies. Only fixed-size `.vhd` images are supported.

RetroArch database(s) that are associated with the Geardox core:

- [DOS](https://github.com/libretro/libretro-database/blob/master/rdb/DOS.rdb)

## Features

Frontend-level settings or features that the Geardox core respects.

| Feature           | Supported |
|-------------------|:---------:|
| Restart           | ✔         |
| Screenshots       | ✔         |
| Saves             | ✔ (game files, floppy disks, hard disks and CMOS) |
| States            | ✔         |
| Rewind            | ✔ ([buffer size](#rewind)) |
| Run-Ahead         | ✔ ([single instance](#save-states)) |
| Netplay           | ✔ ([network and serial links](#netplay)) |
| Core Options      | ✔         |
| [Memory Monitoring](../guides/memorymonitoring.md) | ✔         |
| [RetroArch Cheats](../guides/cheat-codes.md) | ✔ (RetroArch handled) |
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
| Disk Control      | ✔         |
| Username          | ✕         |
| Language          | ✕         |
| Crop Overscan     | ✕         |
| LEDs              | ✕         |

## Loading content

Choose **Load Core > DOS (Geardox)**, then **Load Content**. For a folder, open it and choose **Use This Directory**. For a ZIP, choose **Load Archive** if prompted.

For games, Geardox looks for a [game descriptor](https://github.com/drhelius/Geardox/wiki/Game-Descriptors) at the root of the folder or ZIP, then checks the [game database](https://github.com/drhelius/Geardox/wiki/Game-Database). If neither matches, Geardox runs the DOS program you selected or opens a DOS prompt for a folder or ZIP.

To boot the built-in DOS disk without content, choose **Start Core**. See [Loading content](https://github.com/drhelius/Geardox/wiki/Libretro-Core#loading-content) for disk images and playlists.

## Disk control

Use **Quick Menu > Disc Control** to eject a CD or floppy, change **Current Disc Index** and insert the next disk. Use an [M3U playlist](https://github.com/drhelius/Geardox/wiki/Libretro-Core#playlists) for multi-disk games. Hard disks stay attached until you close the content.

## Save states

Use the same machine configuration when loading a state, including **Main RAM**, **3dfx Voodoo** and **Sound Card**. The CPU speed may differ. States omit disk contents, and loading a state leaves floppy writes in place. See [Save states](https://github.com/drhelius/Geardox/wiki/Libretro-Core#save-states) for hard disk changes and compatibility.

!!! attention
    For run-ahead, use **Single Instance Mode** or **Preemptive Frames Mode**. A second instance can write to the same disks and damage game files.

### Rewind

If you cannot rewind, open **Quick Menu > Rewind**. Set **Rewind Buffer Size (MB)** to **250** as a starting point, then turn **Rewind Support** off and back on. See [Rewind](https://github.com/drhelius/Geardox/wiki/Libretro-Core#rewind) for sizing and saving a core override.

## Netplay

[Host or join a RetroArch netplay session](../guides/netplay-getting-started.md) to connect up to eight PCs. Each player controls a separate PC. See [Geardox netplay](https://github.com/drhelius/Geardox/wiki/Libretro-Core#netplay) for network and serial links.

## Directories

The Geardox core's library name is 'Geardox'.

The Geardox core uses the following directories in **Settings > Directory**.

**Frontend's System directory**

| File                  | Description     |
|:---------------------:|:---------------:|
| `geardox/msdos/` | MS-DOS 5.0 through 6.22 setup disk images or a ZIP containing them |
| `geardox/ultrasnd/` | Gravis UltraSound 4.11 installation disks, a ZIP of the disks or the installed software with its patches |
| `geardox/3dfx/` | [3dfx Voodoo Graphics DOS driver](https://github.com/drhelius/Geardox/wiki/3dfx-Voodoo#the-glide-driver) package or `GLIDE2X.OVL` (version 2.43 recommended) |
| `geardox/3dfx_voodoo2/` | [3dfx Voodoo2 DOS driver](https://github.com/drhelius/Geardox/wiki/3dfx-Voodoo#the-glide-driver) package or `GLIDE2X.OVL` (driver kit 3.02.02 recommended) |
| `geardox/mt32/` | MT-32 or CM-32L control and PCM ROMs, with any filenames. The core also searches the system directory itself. |
| `geardox/soundfonts/` | General MIDI SoundFont (`.sf2` or `.sf3`) |
| `geardox/awe32/awe32.raw` | [Sound Blaster AWE32 ROM](https://github.com/drhelius/Geardox/wiki/Sound-Blaster-AWE32#the-rom) (1 MB), needed by the AWE32 |

**Frontend's Save directory**

| File or folder | Description |
|:--------------:|:-----------:|
| `geardox/System/` | Built-in DOS disks and imported files |
| `geardox/Games/` | Game saves and per-game disk changes |
| `geardox/Disks/` | Working copies of disk images loaded as content and blank save disks |
| `geardox/CMOS/` | Shared BIOS settings per PC model |
| `*.srm` | Per-game BIOS settings |
| `geardox/Key Maps/` | Keyboard mappings |

Use **Close Content** to finish writing changes. See [Files](https://github.com/drhelius/Geardox/wiki/Libretro-Core#files) for details.

**Frontend's State directory**

| File     | Description |
|:--------:|:-----------:|
| *.state# | State       |

## Geometry and timing

- The Geardox core's base resolution and refresh rate follow the current video mode.
- During netplay, the core reports four times the video refresh rate to RetroArch.
- The Geardox core's provided sample rate is 44100 Hz.
- The Geardox core's max width is 1280.
- The Geardox core's max height is 1024.
- The Geardox core's default aspect ratio is 4:3. The [Aspect Ratio core option](#core-options) can change it.

## Core options

Open **Quick Menu > Core Options** to change these settings. Defaults are shown in **bold**.

| Option label | When the change takes effect |
| --- | --- |
| No timing label | Immediately |
| **(Restart)** | Choose **Quick Menu > Restart**. |
| **(Close and Reopen)** | Choose **Quick Menu > Close Content**, then load the content again. If you started without content, choose **Start Core** again. |
| **(Next Disc)** | The next time you insert a CD. To apply the change to the current disc, resume the game, then eject and reinsert it in [Disc Control](#disk-control). |
| **(Next Netplay Session)** | The next time you host or join a [netplay session](#netplay). |

Geardox hides some options when the active [game descriptor](https://github.com/drhelius/Geardox/wiki/Libretro-Core#games) sets them. They reappear when you close the game.

### Video

- **Aspect Ratio** [geardox_aspect_ratio] (1:1 PAR|**4:3 DAR**|16:9 DAR|16:10 DAR)

	*1:1 PAR* uses square pixels at the emulated monitor resolution, even when **Native Resolution** outputs fewer pixels. The DAR choices set a fixed display aspect ratio.

- **Native Resolution** [geardox_native_resolution] (**Enabled**|Disabled)

	Output one pixel per game pixel for shaders. Disable this to show zoomed modes at the emulated monitor resolution.

- **CGA Output** [geardox_cga_output] (**Auto**|RGB Monitor|Composite Monitor)

	Select the monitor for IBM CGA. *Auto* uses composite color in 640×200 modes with the color burst enabled and RGB elsewhere.

- **Frameskip** [geardox_frameskip] (**Disabled**|Auto|Manual)

	Skip video frames to reduce audio crackling. *Auto* skips frames when the frontend reports that the audio buffer is about to run out. *Manual* uses the threshold below.

- **Frameskip Threshold (%)** [geardox_frameskip_threshold] (**33**|15-60 in steps of 3)

	Shown with *Manual* frameskip. The core skips frames when the audio buffer falls below this percentage. Higher values skip more frames.

### Audio

Each source has its own volume, from 0% to 200% in steps of 10%. Set it to 0 to mute it or 100 for its normal level.

- **FM Volume** [geardox_fm_volume] (**100**|0-200)

	Adjust FM music and effects from the AdLib or Sound Blaster.

- **PCM Volume** [geardox_pcm_volume] (**100**|0-200)

	Adjust Sound Blaster digital audio, including speech and sound effects.

- **CD-DA Volume** [geardox_cdda_volume] (**100**|0-200)

	Adjust CD audio tracks.

- **Buzzer Volume** [geardox_buzzer_volume] (**100**|0-200)

	Adjust the PC speaker.

- **GUS Volume** [geardox_gus_volume] (**100**|0-200)

	Adjust the Gravis UltraSound.

- **Disney Sound Source Volume** [geardox_dss_volume] (**100**|0-200)

	Adjust the Disney Sound Source.

- **Built-in MT-32 Volume** [geardox_mt32_volume] (**100**|0-200)

	Adjust the built-in MT-32 or CM-32L synthesizer.

- **Built-in General MIDI Volume** [geardox_gm_volume] (**100**|0-200)

	Adjust the built-in General MIDI synthesizer.

- **AWE32 Volume** [geardox_awe32_volume] (**100**|0-200)

	Adjust the instruments that the Sound Blaster AWE32 plays.

### Input

- **Virtual Keyboard Button** [geardox_virtual_keyboard] (**Auto**|L3|R3|Off)

	On port 1, *Auto* uses L3. With *Automatic Gamepad*, it tries R3 if the game uses L3 and disables the shortcut if the game uses both. Choose a specific button to override this or *Off* to disable the shortcut.

- **Virtual Keyboard Position** [geardox_virtual_keyboard_position] (**Bottom**|Top)

	Place the keyboard at the bottom or top of the screen. While the keyboard is open, press the right shoulder button or select the arrow above the numeric keypad to move it.

- **Virtual Keyboard Opacity** [geardox_virtual_keyboard_opacity] (50%|65%|**85%**|100%)

	Lower values show more of the game behind the keyboard. Key labels stay opaque.

- **Joystick** [geardox_joystick] (**None**|Joystick|Gravis GamePad|CH FlightStick Pro)

	Select the device on the PC game port. *None* leaves the port empty. Set the first controller to [PC Joystick](https://github.com/drhelius/Geardox/wiki/Libretro-Core#pc-joystick) to use it.

- **Mouse Sensitivity** [geardox_mouse_sensitivity] (**7**|1-15)

	Set how far the pointer travels when you move a physical mouse. Higher values move it farther.

- **Gamepad 1 Moves Mouse With** [geardox_pad1_mouse] (**Left Stick**|Right Stick|D-Pad|Off)

	Choose how gamepad 1 moves the pointer in *RetroPad* or *Keyboard and Mouse* mode. *Off* disables movement.

- **Gamepad 1 Mouse Buttons** [geardox_pad1_mouse_buttons] (**B and A**|Y and X|L and R|L2 and R2|Off)

	The first button sends a left click and the second a right click. In *Keyboard and Mouse* mode, leave both buttons unassigned in **Controls** to avoid sending keystrokes. *Off* disables clicks.

- **Gamepad 2 Moves Mouse With** [geardox_pad2_mouse] (**Left Stick**|Right Stick|D-Pad|Off)

	Choose how gamepad 2 moves the pointer in *RetroPad* or *Keyboard and Mouse* mode. *Off* disables movement.

- **Gamepad 2 Mouse Buttons** [geardox_pad2_mouse_buttons] (**B and A**|Y and X|L and R|L2 and R2|Off)

	Choose the left and right mouse buttons for gamepad 2, in that order. *Off* disables clicks.

- **Gamepad Mouse Speed** [geardox_pad_mouse_speed] (**5**|1-15)

	Set the pointer speed for both gamepads. A descriptor can override it for each gamepad.

### CD-ROM

- **Preload CD-ROM (Next Disc)** [geardox_cdrom_preload] (**Disabled**|Enabled)

	Enable this to load the CD image into RAM when you insert it. This reduces disk reads during play and requires enough free memory for the image.

### Floppy

- **Disk Control Floppy Drive** [geardox_floppy_drive] (**Floppy 1**|Floppy 2)

	Choose whether [Disc Control](#disk-control) changes floppies in drive A: (*Floppy 1*) or B: (*Floppy 2*).

- **Floppy MultiDrive (Close and Reopen)** [geardox_floppy_multidrive] (**Disabled**|Enabled)

	Insert the floppy that follows the boot floppy into B: when loading a set of disks. Games with a descriptor use its drive assignments.

- **Save Disk (Close and Reopen)** [geardox_save_disk] (**Disabled**|Enabled)

	Add a formatted 1.44 MB floppy to the disk list when loading disk content. Its file is `geardox/Disks/<content name>.save.d77`.

### System

- **Model (Close and Reopen)** [geardox_model] (386SX-20|386DX-33|486DX-33|486SX-33|**486DX2-66**|486DX4-100|Pentium 75|Pentium 90|Pentium 100|Pentium 133|Pentium 166|Pentium 200|Pentium MMX 166|Pentium MMX 200|Pentium MMX 233|Pentium II 233|Pentium II 266|Pentium II 300)

	Choose the PC to emulate. Try a 386 or turn off **Turbo** if a game runs too fast.

- **CPU Speed (Close and Reopen)** [geardox_cpu_clock] (**Model Default**|16 MHz|20 MHz|25 MHz|33 MHz|40 MHz|50 MHz|60 MHz|66 MHz|75 MHz|90 MHz|100 MHz|120 MHz|133 MHz|166 MHz|200 MHz|233 MHz|266 MHz|300 MHz)

	*Model Default* uses the model's original CPU clock. Changing the clock leaves the timing of the other devices unchanged.

- **Main RAM (Close and Reopen)** [geardox_main_ram] (1 MB|2 MB|4 MB|**8 MB**|16 MB|32 MB|64 MB|128 MB)

	Choose the amount of installed memory. If the model lacks that size, Geardox uses the next larger size or the model's maximum. More RAM increases the size of save states.

- **FPU (Close and Reopen)** [geardox_fpu] (**80387**|None)

	Fit a math coprocessor to a 386 or 486SX, or leave its socket empty. The 486SX uses a 487SX. The other models have a built-in FPU.

- **Floppy A Drive (Close and Reopen)** [geardox_floppy_a] (**Auto**|360 KB 5.25|1.2 MB 5.25|720 KB 3.5|1.44 MB 3.5|2.88 MB 3.5)

	Set the type of floppy drive A. *Auto* uses the disk inserted at power-on and selects a 1.44 MB drive for a 720 KB disk or an empty drive.

- **Floppy B Drive (Close and Reopen)** [geardox_floppy_b] (**Auto**|360 KB 5.25|1.2 MB 5.25|720 KB 3.5|1.44 MB 3.5|2.88 MB 3.5)

	Set the type of floppy drive B. *Auto* follows the same rules as drive A.

- **Video Card (Close and Reopen)** [geardox_video_card] (**Model Default**|IBM CGA|IBM EGA|VGA|SVGA Cirrus GD5428 ISA|SVGA Cirrus GD5428 VL-Bus|SVGA Cirrus GD5446 PCI|Hercules Graphics Card)

	*Model Default* selects a Cirrus GD5428 on ISA for a 386 or VL-Bus for a 486, and a PCI GD5446 for a Pentium. A card that needs an unavailable VL-Bus or PCI slot falls back to the ISA GD5428. The *Hercules Graphics Card* is monochrome, for games that support it.

- **3dfx Voodoo (Close and Reopen)** [geardox_voodoo] (**Off**|Voodoo Graphics|Voodoo2|Voodoo2 SLI)

	Add a 4 MB 3dfx Voodoo Graphics, a 12 MB Voodoo2 or two Voodoo2 cards in SLI to a Pentium PC. *Voodoo2 SLI* can be faster at 800x600, allows 1024x768 with a depth buffer, and uses the same driver as the *Voodoo2*. Some DOS games only support the Voodoo Graphics. Some games also need the [GLIDE2X.OVL](#directories) of the selected card.

- **CPU Prefetch Queue (Close and Reopen)** [geardox_prefetch] (**Off**|On)

	Run the instructions a game has just overwritten from the CPU's prefetch queue, as real 386s and 486s do. A few old games need it, usually for their copy protection. *Off* is faster. The Pentium models do not use it.

- **Mouse (Close and Reopen)** [geardox_mouse] (None|**PS/2**|Serial (COM1))

	Choose a PS/2 mouse, a Microsoft serial mouse on COM1, or *None* for games that need the mouse disconnected.

- **CD-ROM Drive (Close and Reopen)** [geardox_cdrom_drive] (None|Primary Master|Primary Slave|**Secondary Master**|Secondary Slave)

	Choose the IDE position of the CD-ROM drive or *None* to remove it. A hard disk cannot use the same position.

- **CD-ROM Speed (Close and Reopen)** [geardox_cdrom_speed] (1x|2x|**4x**|8x)

	Set the CD-ROM read speed. Games that stream data from CD may need *4x* or *8x*.

- **Drive Timing (Close and Reopen)** [geardox_drive_timing] (**Auto**|Real|Fast)

	*Real* emulates seek, rotation and spin-up delays. *Fast* shortens them while preserving transfer rates. *Auto* uses *Fast* for games and *Real* for other content.

- **Sound Card (Close and Reopen)** [geardox_sound_card] (None|AdLib|Sound Blaster 1.5|Sound Blaster 2.0|Sound Blaster Pro|Sound Blaster Pro 2|**Sound Blaster 16**|Sound Blaster AWE32)

	Select the same card in the game's setup. The default Sound Blaster 16 uses port `220`, IRQ 5, DMA 1 and high DMA 5. The [AWE32](https://github.com/drhelius/Geardox/wiki/Sound-Blaster-AWE32) uses the same settings and needs its [ROM](#directories). *None* leaves the PC speaker available.

- **Sound Card IRQ (Close and Reopen)** [geardox_sound_irq] (**5**|7)

	Set the Sound Blaster interrupt to match the game's configuration.

- **Sound Card DMA (Close and Reopen)** [geardox_sound_dma] (**1**|3)

	Set the Sound Blaster 8-bit DMA channel. The Sound Blaster 16 and AWE32 use channel 5 for high DMA.

- **MPU-401 (Close and Reopen)** [geardox_mpu] (**Intelligent**|UART Only|Off)

	Configure the MIDI interface at port `330`. *Intelligent* includes the sequencer needed by some older games. *UART Only* provides a basic MIDI port. *Off* disables it.

- **MIDI Out** [geardox_midi] (**Built-in Synth**|External Port)

	*Built-in Synth* uses the [ROMs and SoundFonts](#directories) you supply. *External Port* sends [MIDI](https://github.com/drhelius/Geardox/wiki/Libretro-Core#midi) to the output selected in **Settings > Audio > MIDI**.

- **Built-in MT-32 Model** [geardox_mt32_model] (**Auto**|MT-32 (old)|MT-32 (new)|CM-32L)

	Select the Roland module to emulate. *Auto* prefers the CM-32L when its ROMs are available, then the MT-32.

- **Gravis UltraSound (Close and Reopen)** [geardox_gus] (**Off**|On)

	Add a Gravis UltraSound at port `240` alongside the main sound card. Games that use its instrument patches need the [UltraSound software](#directories).

- **Disney Sound Source (Close and Reopen)** [geardox_dss] (**Off**|On)

	Connect a [Disney Sound Source](https://github.com/drhelius/Geardox/wiki/Audio-and-MIDI#disney-sound-source) to the parallel port. It can play digital audio alongside the main sound card.

- **Serial Link (Next Netplay Session)** [geardox_serial_link] (**None**|Null Modem|Modem)

	Shown during [netplay](#netplay). *Null Modem* connects two PCs directly. *Modem* lets you dial another PC by number. The link uses COM1, or COM2 with a serial mouse. A descriptor can override this setting.

### System – Games and DOS

- **Game Descriptors (Close and Reopen)** [geardox_descriptor] (**Enabled**|Disabled)

	Enable automatic game setup for descriptors, folders and ZIPs. When disabled, game folders and ZIPs of game files mount as data disks alongside the built-in DOS disk.

- **Game Database (Close and Reopen)** [geardox_game_database] (**Enabled**|Disabled)

	Look up games in the built-in database when the folder or ZIP has no descriptor. Disable this to skip recognition while keeping your own descriptors active.

- **Game In Folder (Close and Reopen)** [geardox_game_pick] (**1**|1-8)

	Choose a game by number. Geardox sorts descriptor filenames or database titles alphabetically. Numbers past the end select the last game.

- **Game Runs (Restart)** [geardox_game_target] (**Game**|3dfx Voodoo|Setup|DOS Prompt)

	*Game* runs the configured program. *3dfx Voodoo* runs the 3dfx version on a Pentium if available, otherwise the regular program or DOS prompt. It uses the Voodoo Graphics unless the game's descriptor or **3dfx Voodoo** selects the *Voodoo2* or *Voodoo2 SLI*. *Setup* runs the setup program if present. *DOS Prompt* starts on the game's drive.

- **Game Saves (Close and Reopen)** [geardox_write_back] (**Save Directory**|Game Folder)

	*Save Directory* keeps changes in RetroArch's save directory. *Game Folder* writes to the original game folder or disk image when possible. ZIPs, read-only folders and games on CHD images keep changes in the save directory. See [disk writes](https://github.com/drhelius/Geardox/wiki/Libretro-Core#floppies-and-hard-disk-images).

- **Game DOS (Close and Reopen)** [geardox_game_dos] (**MS-DOS When Found**|FreeDOS)

	*MS-DOS When Found* uses [imported MS-DOS](https://github.com/drhelius/Geardox/wiki/Libretro-Core#dos) when available unless the descriptor requests FreeDOS. *FreeDOS* forces FreeDOS. Games that boot their own hard disk use its operating system.

- **DOS Keyboard Layout (Close and Reopen)** [geardox_keyboard_layout] (**United States**|Belgium|Brazil|Finland|France|Germany|Italy|Latin America|Netherlands|Spain|Sweden|Switzerland (French)|Switzerland (German)|United Kingdom)

	Choose the keyboard layout DOS loads for games and newly created built-in disks. Existing built-in disks keep their layout. A descriptor can override the layout with `keyboard` under `[dos]`.

- **Built-in DOS Disk (Close and Reopen)** [geardox_dos_disk] (**MS-DOS When Found**|FreeDOS|Disabled)

	For content without a hard disk, *MS-DOS When Found* uses imported MS-DOS when available and falls back to FreeDOS. *FreeDOS* always attaches the FreeDOS disk. *Disabled* leaves the drive empty.

### System – Boot and performance

- **Boot Device (Restart)** [geardox_boot_device] (**Auto**|Floppy 1|Floppy 2|Hard Disk|CD-ROM)

	*Auto* follows the BIOS boot order. Select a drive to boot from it first. Geardox chooses the boot device itself for games launched from a descriptor, folder, ZIP or DOS program.

- **CMOS (Close and Reopen)** [geardox_cmos] (**Shared**|Per Game)

	*Shared* stores BIOS settings per PC model in `geardox/CMOS/`. *Per Game* uses the content's `.srm` file.

- **Turbo** [geardox_turbo] (**On**|Off)

	Turn off Turbo to run the CPU at one third of its clock speed. This takes effect immediately.

- **BIOS Boot Menu (Restart)** [geardox_boot_menu] (**Disabled**|Enabled)

	Allow 2.5 seconds at startup to press **Esc** and choose a boot device in SeaBIOS.

- **Clock Start (Restart)** [geardox_rtc] (**Host time**|Fixed date)

	Start the PC clock at the host computer's time or on January 1, 1990.

- **CPU Dynarec** [geardox_dynarec] (**Enabled**|Disabled)

	Use dynamic recompilation to speed up CPU emulation. Disable it to use the interpreter. Available on supported builds.

- **3dfx Voodoo Render Thread** [geardox_voodoo_thread] (**On**|Off)

	Render Voodoo graphics on separate CPU threads. Voodoo2 SLI uses one thread per card. *Off* renders on the main thread. Available on supported builds.

## Joypad

Choose the device type for each port under **Quick Menu > Controls**.

| Device | Behavior |
|--------|----------|
| RetroPad | By default, the left stick moves the mouse, B clicks the left button and A clicks the right button. |
| Keyboard and Mouse | Same mouse controls as RetroPad. You can also assign DOS keys to buttons in RetroArch. |
| [Automatic Gamepad](https://github.com/drhelius/Geardox/wiki/Libretro-Core#automatic-gamepad) | Uses the game's layout from the descriptor or database, with default assignments for any controls the layout omits. |
| PC Joystick (port 1) | Select a device under **Core Options > Input > Joystick** to use the PC game port. |
| None | Disables the gamepad on this port. |

## Keyboard and mouse

Enable **Game Focus** (**Scroll Lock** by default) to send keystrokes to the game and capture the mouse.

By default, press **L3** on port 1 or **Ctrl+F4** to toggle the [virtual keyboard](https://github.com/drhelius/Geardox/wiki/Libretro-Core#virtual-keyboard). **Ctrl+F1** opens the [keyboard mapper](https://github.com/drhelius/Geardox/wiki/Libretro-Core#keyboard). Use **Cmd** instead of **Ctrl** on Apple devices.

## External Links

- [Geardox repository](https://github.com/drhelius/Geardox)
- [Geardox wiki](https://github.com/drhelius/Geardox/wiki)
- [Geardox libretro core info file](https://github.com/libretro/libretro-super/blob/master/dist/info/geardox_libretro.info)
- [Report an issue](https://github.com/drhelius/Geardox/issues)
