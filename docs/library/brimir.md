---
title: "Brimir - Sega Saturn/ST-V core for RetroArch"
description: "Brimir core documentation: Saturn and ST-V BIOS files, the Vulkan and OpenGL renderers, internal resolution, core options and controls."
---

# Sega - Saturn/ST-V (Brimir)

!!! tip "Quick start"
	New to Sega Saturn emulation? The [Sega Saturn setup guide](https://www.retroarch.com/saturn.html) on retroarch.com covers what you need, which core to pick and how to get your first game running.

## Background

Brimir is a Sega Saturn and Sega ST-V core built on the hardware emulation of [Ymir](https://github.com/ymir-emu/Ymir), a Saturn emulator by StrikerX3. It adds:

- Vulkan and OpenGL renderers that draw both of the Saturn's video chips on the GPU. At 1x, their picture is identical to the software renderer's.
- Internal resolution up to 4x with either GPU renderer (up to 2x on Android).
- ST-V arcade games, loaded from MAME ROM sets.
- An experimental SH-2 JIT, off by default. It makes ARM64 Android and Linux devices faster.

Brimir is a young core. It has been tested with 46 Saturn games and 23 ST-V games, and on only a few devices.

If Brimir is not in RetroArch's Core Downloader for your system, get it from the [releases page](https://github.com/coredds/brimir/releases). There are builds for Windows (x64), Linux (x64 and ARM64), macOS (Apple Silicon) and Android (ARM64).

The Brimir core has been authored by

- [coredds](https://github.com/coredds)
- [StrikerX3](https://github.com/StrikerX3) (Ymir)

The Brimir core is licensed under

- [GPLv3](https://github.com/coredds/brimir/blob/master/LICENSE)

A summary of the licenses behind RetroArch and its cores can be found [here](../development/licenses.md).

## Requirements

The software renderer has no special requirements. The GPU renderers are optional:

| Renderer | RetroArch video driver | GPU | Systems |
|----------|------------------------|-----|---------|
| Software | Any | Any | All |
| Vulkan   | `vulkan` | Vulkan 1.2 | Windows, Linux, macOS, Android |
| OpenGL   | `glcore` | OpenGL 4.3 | Windows, Linux |

## BIOS

Required or optional firmware files go in the frontend's system directory.

### Saturn games

Saturn games need one Saturn BIOS. Any of these works, but it is best to have one Japanese and one US/EU BIOS: by default, Brimir picks the one that matches the disc.

| Filename                           | Description                                         | md5sum                           |
|:----------------------------------:|:---------------------------------------------------:|:--------------------------------:|
| sega_101.bin                       | Saturn JP BIOS v1.01                                | 85ec9ca47d8f6807718151cbcca8b964 |
| sega_100.bin                       | Saturn JP BIOS v1.00                                | af5828fdff51384f99b3c4926be27762 |
| mpr-17933.bin                      | Saturn US/EU BIOS                                   | 3240872c70984b6cbfda1586cab68dbe |
| Sega Saturn BIOS v1.01 (JAP).bin   | Saturn JP BIOS v1.01 (another accepted name)        |                                  |
| Sega Saturn BIOS v1.00 (JAP).bin   | Saturn JP BIOS v1.00 (another accepted name)        |                                  |
| Sega Saturn BIOS (EUR).bin         | Saturn US/EU BIOS (another accepted name)           |                                  |

### ST-V games

ST-V games need an ST-V BIOS for one of the game's regions. They do not need a Saturn BIOS.

| Filename       | Description       |
|:--------------:|:-----------------:|
| epr-20091.ic8  | ST-V Japan BIOS   |
| epr-17952a.ic8 | ST-V USA BIOS     |
| epr-17954a.ic8 | ST-V Europe BIOS  |

Other names MAME uses for these files also work. They are listed in the [Brimir readme](https://github.com/coredds/brimir#st-v-arcade-games).

### Optional files

| Filename                                 | Description                                                                      | md5sum                           |
|:----------------------------------------:|:--------------------------------------------------------------------------------:|:--------------------------------:|
| mpr-18811-mx.ic1                         | The King of Fighters '95 ROM cartridge - Required for this game                  | 255113ba943c92a54facd25a10fd780c |
| mpr-19367-mx.ic1                         | Ultraman: Hikari no Kyojin Densetsu ROM cartridge - Required for this game       | 1cd19988d1d72a3e7caa0b73234c96b4 |
| cdb106.bin, cdb105.bin or cdb104.bin     | CD Block ROM - Only for the **CD Block Low-Level Emulation** core option         |                                  |

## Extensions

Content that can be loaded by the Brimir core have the following file extensions:

- .chd
- .cue
- .ccd
- .mds
- .iso
- .m3u
- .zip (ST-V games only)
- .7z (ST-V games only)

Load `.bin`, `.img` and `.mdf` images through their `.cue`, `.ccd` or `.mds` file. Saturn discs inside a `.zip` or `.7z` do not load: extract them, or convert them to CHD.

RetroArch database(s) that are associated with the Brimir core:

- [Sega - Saturn](https://github.com/libretro/libretro-database/blob/master/rdb/Sega%20-%20Saturn.rdb)

## Features

Frontend-level settings or features that the Brimir core respects.

| Feature           | Supported |
|-------------------|:---------:|
| Restart           | ✔         |
| Screenshots       | ✔         |
| Saves             | ✔         |
| States            | ✔         |
| Rewind            | ✔         |
| Run-Ahead         | ✔ ([one instance with the GPU renderers](#save-states-run-ahead-and-netplay)) |
| Netplay           | ✔         |
| Core Options      | ✔         |
| [Memory Monitoring (achievements)](../guides/memorymonitoring.md) | ✔         |
| RetroArch Cheats  | ✔         |
| Native Cheats     | ✔ (Action Replay codes) |
| Controls          | ✔         |
| Remapping         | ✔         |
| Multi-Mouse       | -         |
| Rumble            | ✕         |
| Sensors           | ✕         |
| Camera            | ✕         |
| Location          | ✕         |
| Subsystem         | ✕         |
| [Softpatching](../guides/softpatching.md) | ✕         |
| Disk Control      | ✔         |
| Username          | ✕         |
| Language          | ✕         |
| Crop Overscan     | ✕ (use the **Overscan Crop** core option) |
| LEDs              | ✕         |

## Directories

The Brimir core's library name is 'Brimir'

The Brimir core saves/loads to/from these directories.

**Frontend's Save directory**

| File   | Description                                                                 |
|:------:|:---------------------------------------------------------------------------:|
| *.srm  | Saturn backup memory, or an ST-V game's settings and high scores            |
| *.bcr  | Backup memory cartridge (the same format as Beetle Saturn's)                |
| *.cart | RAM cartridge                                                               |

**Frontend's State directory**

| File     | Description |
|:--------:|:-----------:|
| *.state# | State       |

**Frontend's System directory**

| File                       | Description                                         |
|:--------------------------:|:---------------------------------------------------:|
| brimir_saturn_rtc_*.smpc   | The Saturn's clock and BIOS settings, one per region |

## Geometry and timing

- The Brimir core's core provided FPS is 59.94 for NTSC games and 50 for PAL games
- The Brimir core's core provided sample rate is 44100 Hz
- The Brimir core's base width is 320 and its base height is 224. Both follow the game's video mode and the internal resolution
- The Brimir core's max width is 704 and its max height is 512 with the software renderer, and 2816 for both with a GPU renderer
- The Brimir core's core provided aspect ratio is 4/3. It is 3/4 for vertical games turned upright, and 16/9 with the widescreen options

## Usage

### Using the Vulkan or OpenGL renderer

1. Go to **Settings > Drivers > Video**, choose `vulkan` or `glcore`, and restart RetroArch.
2. Load a game, then set **Quick Menu > Core Options > Video Settings > Renderer** to **Vulkan** or **OpenGL** to match.
3. Choose **Quick Menu > Close Content** and load the game again.
4. For sharper 3D, raise **Internal Resolution** in the same menu. It applies at once.

If the video driver does not match the renderer, Brimir uses the software renderer. The first start with a GPU renderer can take a few seconds longer while shaders are compiled.

!!! warning "2x on Android"
	2x is new on Android and has only been tested on a Retroid Pocket 6. An older version froze a Samsung Galaxy A56 until Android restarted. Save your game before you try it. If the device freezes, restart it and go back to 1x. If it freezes as soon as the game loads, set the video driver to `gl` first, change the option, then switch back to `vulkan`.

### ST-V arcade games

Load the game's MAME `.zip` or `.7z` file without renaming it. For a clone from a split set, keep the parent's archive in the same folder.

23 games are tested. The other sets in MAME's ST-V driver also load, with a notice on screen, but they may not run correctly. The exception is Sport Fishing 2, which is not supported. See the [list of tested games](https://github.com/coredds/brimir#st-v-arcade-games).

Press Select to insert a coin, then press Start.

### Save states, run-ahead and netplay

Save states are deterministic, so rewind, run-ahead and netplay are supported. Loading a state also brings back the backup memory as it was when the state was saved.

With the Vulkan or OpenGL renderer, run-ahead uses a single instance. **Use Second Instance** only works with the software renderer.

For netplay, both players need the same Brimir version, BIOS, core options and cheats, and the same kind of computer.

### Cheats

The Saturn cheat files in RetroArch's database work: choose **Quick Menu > Cheats > Load Cheat File** and open the `Sega - Saturn` folder.

## Core options

The Brimir core has the following option(s) that can be tweaked from the core options menu. The default setting is bolded.

Settings with (Restart) are applied the next time content is loaded.

### System Settings

- **BIOS Selection** [brimir_bios] (Restart) (**Auto-detect**|JP v1.01 (Sega Saturn BIOS v1.01 (JAP).bin)|JP v1.00 (Sega Saturn BIOS v1.00 (JAP).bin)|JP v1.01 (sega_101.bin)|US v1.00 (mpr-17933.bin)|JP v1.00 (sega_100.bin)|EU (Sega Saturn BIOS (EUR).bin))

	Choose which BIOS file to use. Auto-detect uses a BIOS of the disc's region, or any BIOS it finds if there is none.

- **Auto-Detect Region from Disc** [brimir_autodetect_region] (OFF|**ON**)

	Set the console's region from the disc.

- **RTC Mode** [brimir_rtc_mode] (Restart) (**Virtual**|Host)

	*Virtual* runs the Saturn's clock on emulated time, which keeps save states, run-ahead, rewind and netplay exact. *Host* follows your computer's clock.

- **Cartridge** [brimir_cartridge] (Restart) (**Auto**|None|1 MB RAM|4 MB RAM|Backup Memory|The King of Fighters '95 ROM|Ultraman ROM)

	The cartridge in the Saturn's slot. *Auto* inserts the one the game needs. The ROM cartridges need [their files](#optional-files).

- **SH-2 Cache Emulation** [brimir_sh2_cache] (Restart) (**OFF**|ON)

	Emulate the caches of the two main CPUs, at some cost in speed. Most games do not need it, and the ones known to need it always get it.

- **SH-2 CPU Clock** [brimir_sh2_overclock] (50%|60%|70%|80%|90%|**100% (Stock)**|125%|150%|175%|200%|250%|300%)

	Speed of the two main CPUs. Higher values reduce slowdown in demanding games. Lower values are lighter on your device, but demanding scenes slow down. Values other than 100% can cause problems in some games.

- **SH-2 JIT (Experimental)** [brimir_sh2_jit] (**OFF**|ON)

	On ARM64 Android and Linux, run the two main CPUs as native code, which needs less CPU time. On other systems it is for testing only and is usually slower. Games that need SH-2 cache emulation do not use it.

- **SH-2 JIT Compile Thread (Experimental)** [brimir_sh2_jit_compile_thread] (**Auto**|OFF)

	Compile JIT code on an extra thread to reduce stutter. Only used by the x86-64 JIT.

- **Performance Profiling** [brimir_profiling] (**OFF**|ON)

	Write performance figures to the log every 300 frames.

### Video Settings

- **Renderer (restart required)** [brimir_renderer] (Restart) (**Software**|Vulkan|OpenGL)

	*Software* draws on the CPU. *Vulkan* and *OpenGL* draw on the GPU and allow a higher internal resolution. See [Using the Vulkan or OpenGL renderer](#using-the-vulkan-or-opengl-renderer). OpenGL is only offered on Windows and Linux.

- **Internal Resolution** [brimir_internal_resolution] (**1x (Native)**|2x|3x|4x)

	Render at a multiple of the Saturn's resolution. Needs a GPU renderer. Android offers 1x and 2x.

- **VDP1 Upscaling** [brimir_vdp1_upscaling] (**Enabled**|Disabled)

	Draw polygons and sprites at the internal resolution. Disable it if a game shows gaps, seams or misplaced lines at 2x or more. Backgrounds are still upscaled.

- **VDP1 Crack Fill (Experimental)** [brimir_vdp1_crack_fill] (**Disabled**|Enabled)

	Close the thin gaps between polygons that can appear at 2x or more. Needs VDP1 Upscaling.

- **VDP1 Exact Corners (Experimental, Heavy)** [brimir_vdp1_exact_corners] (**Disabled**|Enabled)

	Recover the precision games lose when they round polygon corners, so 3D shakes less at 2x or more. Needs VDP1 Upscaling and a fast CPU, works best with VDP1 Crack Fill, and has no effect with the SH-2 JIT.

- **Deinterlacing** [brimir_deinterlacing] (OFF|**ON**)

	Deinterlace the interlaced high-resolution modes that many games use for menus.

- **Deinterlacing Mode** [brimir_deinterlace_mode] (**Bob**|Weave|Blend|Current|None)

	*Bob*, *Weave*, *Blend* and *Current* currently give the same result. *None* turns deinterlacing off.

- **Threaded VDP1 Rendering** [brimir_threaded_vdp1] (**ON**|OFF)

	Run VDP1 rendering on its own thread.

- **Threaded VDP2 Rendering** [brimir_threaded_vdp2] (**ON**|OFF)

	Run VDP2 rendering on its own thread.

- **Screen Rotation (TATE)** [brimir_rotation] (**Auto**|None|90°|180°|270°)

	*Auto* turns vertical ST-V games upright and never rotates Saturn games. The other values apply to any game.

- **Widescreen Hack** [brimir_widescreen_hack] (**Disabled**|Enabled)

	Show a wider 16:9 view in the [18 games that have a widescreen code](https://github.com/coredds/brimir#widescreen). Menus, 2D screens and videos are stretched. Other games are not affected.

- **Aspect Ratio** [brimir_aspect_ratio] (**Auto**|4:3|16:9)

	*Auto* uses 16:9 while the Widescreen Hack applies and 4:3 otherwise. Choose *16:9* for disc images patched for widescreen.

- **Overscan Crop** [brimir_overscan] (**None**|Small (~16px)|Medium (~32px)|Large (~48px))

	Crop the edges of the picture.

### Audio Settings

- **SCSP Step Granularity** [brimir_scsp_granularity] (**0 (32 slots, default)**|1 (16 slots)|2 (8 slots)|3 (4 slots)|4 (2 slots)|5 (1 slot))

	How finely the sound processor is stepped against the CPUs. Higher values are more accurate and slower.

- **Audio Interpolation** [brimir_audio_interpolation] (**Linear**|Nearest)

	*Linear* matches the real hardware. *Nearest* is faster but sounds harsher.

- **Audio Volume** [brimir_audio_volume] (0%|25%|50%|75%|**100%**|125%|150%|175%|200%)

	Volume of the core's sound.

### Media Settings

- **CD Read Speed** [brimir_cd_speed] (**2x**|4x|6x|8x|12x|16x|24x|32x|Max (200x))

	Higher values shorten loading times but can break some games. 2x matches the real hardware.

- **Preload Disc to RAM** [brimir_cd_preload] (**ON**|OFF)

	Copy the disc image into memory in the background, so the game never waits for slow storage. Discs bigger than an eighth of the device's memory are not copied. A change applies to the next disc loaded.

- **CD Block Low-Level Emulation** [brimir_cdblock_lle] (Restart) (**OFF**|ON)

	Emulate the CD Block's own processor. It is slower and still a work in progress in Ymir. Needs a [CD Block ROM](#optional-files).

### Input Settings

- **Gun Crosshair** [brimir_gun_crosshair] (**Cross**|Dot|Off)

	The crosshair shown where a Virtua Gun aims: red for port 1, blue for port 2.

- **Analog Stick Deadzone** [brimir_analog_deadzone] (0%|5%|10%|**15%**|20%|25%|30%)

	Deadzone of the stick of the 3D Control Pad, Arcade Racer and Mission Stick.

- **Trigger Deadzone** [brimir_trigger_deadzone] (0%|5%|10%|**15%**|20%|25%|30%)

	Deadzone of the 3D Control Pad's analog triggers.

- **Mouse Sensitivity** [brimir_mouse_sensitivity] (5% to 200% in increments of 5%. **100% is default**)

	Speed of the Shuttle Mouse.

- **Input Read Timing** [brimir_input_read_timing] (Frame Start|**When the Game Reads**)

	*When the Game Reads* takes the controllers' state at the game's first read in the frame, which lowers input lag by a few milliseconds. It needs **Settings > Input > Polling Behavior** set to Late or Normal. *Frame Start* takes it before each frame. Light guns and ST-V games always use *Frame Start*.

## User 1 - 2 device types

The Brimir core supports the following device type(s) in the controls menu, bolded device types are the default for the specified user(s):

- None - Input disabled.
- [**Control Pad**](https://segaretro.org/Control_Pad_(Saturn)) - Joypad
- [3D Control Pad](https://segaretro.org/3D_Control_Pad) - Analog
- [Arcade Racer](https://segaretro.org/Arcade_Racer_Joystick) - Analog
- [Mission Stick](https://segaretro.org/Sega_Mission_Stick) - Analog
- [Shuttle Mouse](https://segaretro.org/Shuttle_Mouse) - Mouse
- [Virtua Gun](https://segaretro.org/Virtua_Gun) - Lightgun

Multitaps are not supported. ST-V games always use the RetroPad on ports 1 and 2.

## Joypad

| RetroPad Inputs                                | Control Pad | 3D Control Pad | Arcade Racer      | Mission Stick  | ST-V games          |
|------------------------------------------------|-------------|----------------|-------------------|----------------|---------------------|
| ![](../image/retropad/retro_b.png)             | A           | A              | A                 | A              | Button 1            |
| ![](../image/retropad/retro_y.png)             | C           | X              | X                 | X              | Button 3            |
| ![](../image/retropad/retro_select.png)        |             | Mode Switch    |                   |                | Coin                |
| ![](../image/retropad/retro_start.png)         | Start       | Start          | Start             | Start          | Start               |
| ![](../image/retropad/retro_dpad_up.png)       | D-Pad Up    | D-Pad Up       | Shift Up          |                | Up                  |
| ![](../image/retropad/retro_dpad_down.png)     | D-Pad Down  | D-Pad Down     | Shift Down        |                | Down                |
| ![](../image/retropad/retro_dpad_left.png)     | D-Pad Left  | D-Pad Left     |                   |                | Left                |
| ![](../image/retropad/retro_dpad_right.png)    | D-Pad Right | D-Pad Right    |                   |                | Right               |
| ![](../image/retropad/retro_a.png)             | B           | B              | B                 | B              | Button 2            |
| ![](../image/retropad/retro_x.png)             | X           | Y              | Y                 | Y              | Button 4 (some games) |
| ![](../image/retropad/retro_l1.png)            | L           | Z              | Z                 | Z              | Button 5 (some games) |
| ![](../image/retropad/retro_r1.png)            | R           | C              | C                 | C              | Button 6 (some games) |
| ![](../image/retropad/retro_l2.png)            | Y           | L (analog)     | Shift Paddle Up   | L              |                     |
| ![](../image/retropad/retro_r2.png)            | Z           | R (analog)     | Shift Paddle Down | R              |                     |
| ![](../image/retropad/retro_l3.png)            |             |                |                   |                | Service (port 1)    |
| ![](../image/retropad/retro_r3.png)            |             |                |                   | Throttle Latch | Test (port 1)       |
| ![](../image/retropad/retro_left_stick.png) X  |             | Analog X       | Wheel             | Stick X        | Left / Right        |
| ![](../image/retropad/retro_left_stick.png) Y  |             | Analog Y       |                   | Stick Y        | Up / Down           |
| ![](../image/retropad/retro_right_stick.png) Y |             |                |                   | Throttle       |                     |

## Mouse

| RetroMouse Inputs                                     | Shuttle Mouse |
|-------------------------------------------------------|---------------|
| ![](../image/retromouse/retro_mouse.png) Mouse Cursor | Movement      |
| ![](../image/retromouse/retro_left.png) Mouse 1       | Left Button   |
| ![](../image/retromouse/retro_right.png) Mouse 2      | Right Button  |
| ![](../image/retromouse/retro_middle.png) Mouse 3     | Middle Button |
| Mouse 4                                               | Start         |
| Mouse 5                                               | Start         |

## Lightgun

| RetroLightgun Inputs                                   | Virtua Gun |
|--------------------------------------------------------|------------|
| ![](../image/retromouse/retro_mouse.png) Gun Crosshair | Crosshair  |
| Gun Trigger                                            | Trigger    |
| Gun Reload                                             | Reload     |
| Gun Start                                              | Start      |

## Compatibility

- [Brimir compatibility list](https://github.com/coredds/brimir/blob/master/COMPATIBILITY.md)

## Known issues

- With the software renderer, high-resolution games such as Virtua Fighter 2 can be too slow on weaker CPUs. Try a GPU renderer, or turn deinterlacing off.
- Shader presets can be much slower with `glcore` than with `vulkan`. If a game is slow with the OpenGL renderer, try it without the shader.
- Daytona USA Championship Circuit Edition stutters at the Sega logo and when its demo restarts, most of all at 4x. Gameplay is not affected.

## External Links

- [Official Brimir Repository](https://github.com/coredds/brimir)
- [Brimir Releases](https://github.com/coredds/brimir/releases)
- [Libretro Brimir Core info file](https://github.com/libretro/libretro-super/blob/master/dist/info/brimir_libretro.info)
- [Report Brimir Core Issues Here](https://github.com/coredds/brimir/issues)
- [Ymir Repository](https://github.com/ymir-emu/Ymir)

## Saturn

- [Sega - Saturn (Beetle Saturn)](beetle_saturn.md)
- [Sega - Saturn (Emir)](ymir.md)
- [Sega - Saturn/ST-V (Kronos)](kronos.md)
- [Sega - Saturn (Yabause)](yabause.md)
- [Sega - Saturn (YabaSanshiro)](yabasanshiro.md)
