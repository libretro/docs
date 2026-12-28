---
title: "Geartowns – Fujitsu FM Towns core for RetroArch"
description: "Set up FM Towns and Marty firmware in RetroArch, choose a machine, load and swap disks, and use the mouse and virtual keyboard."
---

# Fujitsu - FM Towns (Geartowns)

## Background

Geartowns is an open source, cross-platform Fujitsu FM Towns emulator written in C++.

- FM Towns Model 1/2, 1F/2F, 10F/20F, FM Towns II CX, UX, UG, HG, HR, UR, ME, MA, MX, MF/Fresh, EA, Fresh E, HC and Fresh FS, and FM Towns Marty emulation with configurable CPU speed and RAM.
- CPU dynamic recompiler (dynarec) on supported platforms.
- CD-ROM drive emulation with `cue/bin`, `iso` and `chd` images, `m3u` disc playlists and disc swapping.
- Physical CD-ROM disc support through the frontend.
- Two floppy drives with `d77`, `d88`, `hdm`, `xdf`, `img`, HxC `mfm` and raw `bin` images, also inside `zip` archives, `m3u` playlists, blank save disks and persistent disk changes.
- SCSI hard disks on IDs 0-6 with raw `hdd`, `h0`-`h6` and `hdm` images and MAME hard disk CHDs, alone or in `m3u` playlists, with their changes kept in working copies.
- An IC memory card per content or shared by all content, kept in the save directory.
- Battery-backed CMOS shared by all content, or saved per game.
- FMT-402 MIDI card with built-in MT-32 and General MIDI synths, or the frontend's MIDI output.
- Controllers:
    * Original FM Towns gamepad (2 buttons)
    * FM Towns Marty gamepad (2 buttons and Zoom)
    * 6 button gamepad
    * FM Towns mouse, also from an analog stick or the D-pad
- FM Towns keyboard support with a virtual keyboard and per-game or global key mappings.
- Supported platforms (libretro): Windows, Linux, macOS, Raspberry Pi, Android, iOS, tvOS, webOS, PlayStation 3, Nintendo GameCube, Nintendo Wii U, Nintendo Switch, Nintendo Switch 2, Emscripten, Classic Mini systems (NES, SNES, C64, ...), OpenDingux, RetroFW and QNX.

See the [Geartowns wiki](https://github.com/drhelius/Geartowns/wiki) for the full [libretro core guide](https://github.com/drhelius/Geartowns/wiki/Libretro-Core).

The Geartowns core has been authored by:

- [Nacho Sanchez (drhelius)](https://github.com/drhelius)

The Geartowns core is licensed under:

- [GPLv3](https://github.com/drhelius/Geartowns/blob/main/LICENSE)

A summary of the licenses behind RetroArch and its cores can be found [here](../development/licenses.md).

## BIOS

Geartowns requires the FM Towns system ROMs to work. Content does not load without a complete set for the machine, and the message names the machine.

Place the ROMs in a `geartowns` folder inside the frontend's system directory, in a subfolder of it such as `geartowns/fmtowns/`, or as the MAME set `geartowns/fmtowns.zip`. The system directory itself is searched the same way when the `geartowns` folder has no set for the machine.

!!! attention
	`FMT_SYS.ROM`, `FMT_DOS.ROM`, `FMT_FNT.ROM` and `FMT_DIC.ROM` are required for Geartowns to function.

| Filename    | Description                    | Size   | md5sum                           |
|:-----------:|:------------------------------:|:------:|:--------------------------------:|
| FMT_SYS.ROM | System ROM - Required          | 256 KB | feaf8c5675151e00cfe3ad27673bff29 |
| FMT_DOS.ROM | OS ROM - Required              | 512 KB | 0585b19930d4a7f4c71bcc8a33746588 |
| FMT_FNT.ROM | Font ROM - Required            | 256 KB | eb44f2093f51eb7159f03e170b13af76 |
| FMT_DIC.ROM | Dictionary ROM - Required      | 512 KB | 34847786d7de94b5d1133c956ab1d75d |
| FMT_F20.ROM | 20-dot Font ROM - Optional     | 512 KB |                                  |

The checksums above identify the FM Towns Model 1/2 ROMs, the recommended set. File names are accepted in any case (`fmt_sys.rom`, `fmt_dos.rom`, `fmt_fnt.rom`, `fmt_dic.rom` and `fmt_f20.rom`).

The FM Towns II UX needs its own set, MAME's `fmtownsux`, in `geartowns/fmtownsux/` or as `geartowns/fmtownsux.zip`. The 1F/2F, 10F/20F, CX and UG have no dump of their own and run on this set:

| Filename      | Description                | Size     | md5sum                           |
|:-------------:|:--------------------------:|:--------:|:--------------------------------:|
| fmt_sys_a.rom | System ROM - Required      | 256 KB   | 90b5e01d42aaa93e8f4503a5e94e120b |
| fmt_dos_a.rom | OS ROM - Required          | 512 KB   | 03c8fac9a5f5f5f35fb5de5a5d0d018f |
| fmt_fnt.rom   | Font ROM - Required        | 256 KB   | b91300e55b70227ce98b59c5f02fa8dd |
| fmt_dic.rom   | Dictionary ROM - Required  | 512 KB   | 8fa4e553f28cfc0c30a0a1e589799942 |
| mytownsux.rom | Serial ROM - Optional      | 32 bytes | 1a15f6c1b58ec7e5f850118610a787a7 |

The FM Towns II HR needs its own set, MAME's `fmtownshr`, in `geartowns/fmtownshr/` or as `geartowns/fmtownshr.zip`. The FM Towns II HG and UR, from the same generation, have no dump of their own and run on it too:

| Filename      | Description                    | Size     | md5sum                           |
|:-------------:|:------------------------------:|:--------:|:--------------------------------:|
| fmthr_sys.rom | System ROM - Required          | 256 KB   | ecc8c37735e591a878d750d5976d7f52 |
| fmt_dos.rom   | OS ROM - Required              | 512 KB   | 0585b19930d4a7f4c71bcc8a33746588 |
| fmt_fnt.rom   | Font ROM - Required            | 256 KB   | b91300e55b70227ce98b59c5f02fa8dd |
| fmt_dic.rom   | Dictionary ROM - Required      | 512 KB   | 8fa4e553f28cfc0c30a0a1e589799942 |
| mytownshr.rom | Serial ROM - Optional          | 32 bytes | 72a96dabf0f9e5fe0bb47b08fa456815 |

The FM Towns II MF/Fresh needs the V10 set, MAME's FM Towns II Fresh TV set `fmtownsftv`, in `geartowns/fmtownsftv/` or as `geartowns/fmtownsftv.zip`. The MX runs on it too, as do the ME, MA, EA, Fresh E, HC and Fresh FS, which have no dump of their own, and the HG and UR without the HR set:

| Filename       | Description                    | Size     | md5sum                           |
|:--------------:|:------------------------------:|:--------:|:--------------------------------:|
| fmt_sys.rom    | System ROM - Required          | 256 KB   | 86fb6f7280689259f0ca839dd3dd6cde |
| fmt_dos.rom    | OS ROM - Required              | 512 KB   | 0585b19930d4a7f4c71bcc8a33746588 |
| fmt_fnt.rom    | Font ROM - Required            | 256 KB   | b91300e55b70227ce98b59c5f02fa8dd |
| fmt_dic.rom    | Dictionary ROM - Required      | 512 KB   | 8fa4e553f28cfc0c30a0a1e589799942 |
| fmt_f20.rom    | 20-dot Font ROM - Optional     | 512 KB   | ac0c7021e9bf48ca84b51ab651169a88 |
| mytownsftv.rom | Serial ROM - Optional          | 32 bytes | 8a1fcc2c90b207d194a0f02b3093722e |

MAME's FM Towns II MX set `fmtownsmx`, in `geartowns/fmtownsmx/` or as `geartowns/fmtownsmx.zip`, holds the same V10 ROMs in one file and is used the same way:

| Filename            | Description                                                  | Size     | md5sum                           |
|:-------------------:|:------------------------------------------------------------:|:--------:|:--------------------------------:|
| fmtownsiimxbios.m79 | OS, font, system, 20-dot font and dictionary ROMs - Required | 2 MB     | 2f7d2e474054889bd1e7524f06dd0467 |
| mytownsmx.rom       | Serial ROM - Optional                                        | 32 bytes | b49dbab8ab2bfa387bf81ad519ea0cdf |

The FM Towns Marty needs its own set, MAME's `fmtmarty`, in `geartowns/fmtmarty/` or as `geartowns/fmtmarty.zip`:

| Filename | Description                                                             | Size | md5sum                           |
|:--------:|:-----------------------------------------------------------------------:|:----:|:--------------------------------:|
| mrom.m36 | OS ROM and extension ROMs 0-2 - Required                                | 2 MB | 6618519b2c104cf9b7e71a48381b44a9 |
| mrom.m37 | Extension ROM 3, font, 20-dot font, dictionary and system ROMs - Required | 2 MB | 75a5c7afb4bc8221bab8cf24db417950 |

MAME's Marty 2 set `fmtmarty2`, in `geartowns/fmtmarty2/` or as `geartowns/fmtmarty2.zip`, runs the Marty too. It holds the same ROMs as separate files, without the 20-dot font:

| Filename      | Description                | Size     | md5sum                           |
|:-------------:|:--------------------------:|:--------:|:--------------------------------:|
| fmt_sys.rom   | System ROM - Required      | 256 KB   | 8053958d759487f7765d740ef3fd529f |
| fmt_dos.rom   | OS ROM - Required          | 512 KB   | 3f3dde5dd766b4921e5c7265df14f93d |
| fmt_fnt.rom   | Font ROM - Required        | 256 KB   | b91300e55b70227ce98b59c5f02fa8dd |
| fmt_dic.rom   | Dictionary ROM - Required  | 512 KB   | 8fa4e553f28cfc0c30a0a1e589799942 |
| mar_ex0.rom   | Extension ROM 0 - Required | 512 KB   | 4f43e0a04fa5eb609ad93d6498fc3ee1 |
| mar_ex1.rom   | Extension ROM 1 - Required | 512 KB   | 62c7f3fe1827af995d0c82c664611954 |
| mar_ex2.rom   | Extension ROM 2 - Required | 512 KB   | a260bc140b96ee43445ca026d0cb452b |
| mar_ex3.rom   | Extension ROM 3 - Required | 512 KB   | 655fc5f6f661c6b28c8b877dd2e26ad1 |
| mytownsm2.rom | Serial ROM - Optional      | 32 bytes |                                  |

Each set is recognized by its system ROM. Modified or unknown ROMs and sets dumped from other FM Towns models also load, but the core shows a warning. The Free FM Towns Project replacement ROMs are recognized. A blank ROM is used if `FMT_F20.ROM` is not found, and a serial ROM is generated if `MYTOWNS.ROM`, `mytownsux.rom`, `mytownsm2.rom`, `mytownsftv.rom`, `mytownshr.rom` or `mytownsmx.rom` is not found.

MAME zips need to be non-merged sets. In split sets, `fmtownshr.zip` and `fmtownsftv.zip` lack `fmt_dos.rom`, which they share with the Model 1/2 set; add it from `fmtowns`. A merged `fmtowns.zip` loads as the Model 1/2 set only.

## Extensions

Geartowns supports the following file extensions.

- .cue
- .chd
- .iso
- .zip
- .d77
- .d88
- .hdm
- .xdf
- .img
- .mfm
- .bin
- .m3u
- .hdd
- .h0, .h1, .h2, .h3, .h4, .h5, .h6

Geartowns supports `chd`, `iso` and `cue/bin` CD-ROM images. Load the `cue` file, not a `bin` track. CUE audio tracks can use raw BIN, WAV and FLAC (44.1 kHz, 16-bit stereo) or Ogg Vorbis files. MP3 and Opus audio tracks are not supported. Physical CD-ROM discs can be loaded with the frontend's **Load Disc** option where supported.

Floppy disk images can be `d77`, `d88`, `hdm`, `xdf` or `img` files, HxC `mfm` bitstream images such as MAME's copy-protected originals, or `bin` files holding a raw floppy image, also inside `zip` archives. Raw images may carry an `E5` filler tail, and a 2HD image cut short at a track boundary loads with the missing tracks blank. Changes to an `mfm` disk are kept in a `d77` working copy. A `zip` archive with several floppy images, such as MAME's multi-disk sets, lists each one as a separate disk control entry in file name order, like an `m3u` playlist, and starts from the first disk with an FM Towns boot sector. Zipped CD-ROM images are not supported; use `chd` or `cue/bin`. Multi-disk `d77`/`d88` images expose each disk as a separate disk control entry.

Hard disk images are raw 512-byte sectors, the format other FM Towns emulators share. An `h0` to `h6` image goes to that SCSI ID; an `hdd` image, and an `hdm` image over 8 MB, to the first free one. An `hdm` image of 8 MB or less is a floppy disk. MAME hard disk CHDs load too, to the first free ID; a `chd` without hard disk geometry is a CD-ROM.

## Features

Frontend-level settings or features that the Geartowns core respects.

| Feature           | Supported |
|-------------------|:---------:|
| Restart           | ✔         |
| Screenshots       | ✔         |
| Saves             | ✔ (CMOS, floppy, hard disks and IC memory card) |
| States            | ✔         |
| Rewind            | ✔         |
| Run-Ahead         | ✔         |
| Netplay           | ✔ (gamepads and mouse) |
| Core Options      | ✔         |
| [Memory Monitoring (achievements)](../guides/memorymonitoring.md) | ✔         |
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

Keyboard input is not synchronized in netplay. Netplay peers must start with the same floppy disk working copies. With the shared CMOS they must also start with the same CMOS file; set **CMOS** to *Per Game* for netplay.

## Save states

States keep the machine and the identity of the inserted disks, but not the contents of the floppy disks. Loading a state or rewinding does not undo what a game wrote to a floppy disk. When a state was made with another disk in a drive, or with a disk in a drive that is now empty, the core inserts that disk from the disk control list and loads the state; if the disk is not in the list, the state does not load and the drives stay as they were. A drive that was empty when the state was made is emptied. States are about 3 MB with the default 2 MB of RAM and grow with the **Main RAM** option.

A state loads only on the same machine, including its RAM size and whether it has a MIDI card.

Hard disks work differently: loading a state, rewinding or run-ahead takes back what was written to a hard disk since that point, as long as the writes are among the last 32 MB per disk. When they aren't, or the state was made in another session, the state loads and a message says the hard disk changed since.

States saved by the Geartowns desktop application can't be loaded by the core.

## Starting without content

Choose **Start Core** to boot without content. While the BIOS waits for a boot disk, add a CD-ROM or floppy image with **Disc Control > Load New Disc** and insert it.

## Disk control

Disk controls manage both the CD-ROM drive and the floppy drives. Eject the current disk, select another disk index, then insert it again. A CD-ROM entry goes to the CD-ROM drive and a floppy entry goes to the floppy drive chosen with **Disk Control Floppy Drive**. The same floppy disk cannot be in both drives.

Each drive keeps its own disk. When the selected entry belongs to another drive, the ejected drive gets its disk back right away, so a CD-ROM game keeps its disc while a floppy disk is changed.

When content is opened again, the disk RetroArch remembers is used for CD-ROM entries. Floppy disk content always starts from its first disk.

Load an `m3u` playlist to add several CD-ROM or floppy images to the disk control list. Playlists can mix CD-ROM and floppy images; when they do, the first image of the other media type is also inserted at startup. Hard disk lines attach the disk to a SCSI ID instead; hard disks aren't in the disk control list and can't be swapped. Enable **Floppy MultiDrive** to also insert the floppy disk that follows the boot floppy into drive 2, wrapping to the start of the list.

A playlist line can name a folder by its absolute path or a path relative to the playlist. For example, add `Transfer|My files` after the boot disc to make the `Transfer` folder available as **My files** in **Disc Control**. The frontend must support directory access. The folder becomes a read-only data CD with 8.3 file names and no boot sector or audio tracks. Eject and reinsert it after changing the files.

Custom labels for the disk control list can be set with `DISK_FILE|DISK_LABEL`. On a `zip` with several floppy images, each entry shows the label followed by the image name. A blank label (`DISK_FILE|`) shows only the disk index. A `#SAVEDISK:DiskName` line adds a formatted blank 2HD save disk; `DiskName` is optional and is stored as the D77 disk name, not as a volume label on the disk. Save disks are created in the frontend's save directory as `[M3U_FILE_NAME].save[N].d77` and labelled `Save Disk N`, counting from 0.

`Game.m3u`
```
Game (Disk 1).d77|Program Disk
Game (Disk 2).d77|Data Disk
#SAVEDISK:USER
```

## Floppy disks

Geartowns never writes to the original floppy images. When a game writes to a floppy disk, the changes are stored as a working copy in the frontend's save directory and loaded automatically the next time the same disk is inserted. Changes are written a few seconds after the game stops writing, when the disk is ejected or swapped, and when the content is closed.

Delete the working copy to return to the original disk image.

Some software asks for a blank user or save disk. Enable **Save Disk** to add a formatted blank 2HD disk named "Save Disk" to the disk control list, or add a `#SAVEDISK:` line to an `m3u` playlist. Save disks are created in the save directory, and games write to them directly.

## Hard disks

Load a hard disk image as content to boot from it, or list it in an `m3u` playlist with the CD-ROM a game installs from or runs with. A bootable CD boots before the disk; set **Boot Device** to the disk's SCSI ID to boot it with the CD in the drive. The 1F/2F and later models have a SCSI interface built in; the Model 1/2 gets its SCSI card while a hard disk is loaded, and the Marty has none. With only a hard disk, **Model** on Auto picks the Model 1/2, and **Main RAM** on Auto gives at least 4 MB while a hard disk is loaded, which Towns OS V2.1 needs to start from one. A CD-ROM game the database knows keeps its own RAM instead, unless **Boot Device** is a hard disk or the game runs from one.

Geartowns never writes to the original hard disk image. On the first write, Geartowns copies the entire disk to `<image name>.save.<extension>` in the save directory. A CHD becomes a raw `.save.hdd` file. Copying a large disk can take a moment. Geartowns saves changes during long writes, a few seconds after disk activity stops and when you close the content. Delete the working copy to return to the original image.

Give each hard disk a different file name. If a working copy has a different size from its original image, rename the working copy before loading the content again.

Towns OS keeps its hard disk drive setup in the CMOS, not on the disk, and only uses the partitions that have a drive letter there. With **Assign Drive Letters** enabled, the default, every power-on and restart gives the partitions of each loaded hard disk that have none the free drive letters from D:, so a disk installed on another model or emulator boots; letters already set are kept. Disabled, such a disk stops with a message that the boot drive is not registered until it is added: boot the Towns OS V2.1 CD with the disk loaded, open Drive Configuration in TownsMENU's Settings menu, click the disk's SCSI ID, choose Add Drive and Execute, then restart without the CD.

Hard disks run at the real machine's pace. **Fast Hard Disk Timing** shortens their bus phases and transfers, so the machine waits about a quarter of the time for the disk.

## IC memory card

Every model has a slot for a battery-backed SRAM card, which Towns OS uses as a drive. Set **IC Memory Card** to *Per Game* for a card named after the content, `<content name>.icm`, or to *Shared* for one card, `geartowns.icm`, for all content. Both are kept in the save directory. A missing card is created blank with **IC Memory Card Size**; an existing card keeps its size. Card images are raw, a whole number of KB up to 64 MB. Geartowns saves changes a few seconds after the last write and when you close the content.

To use the card in Towns OS V2.1, add `DEVICE=\SYS\TICM.SYS /U0` to `CONFIG.SYS`; the driver shows the card's drive letter at boot. Format the card with `TICMFMT E: /S1024`, the size in KB. That driver uses at most 8 MB of a card, and on the UX and the Marty cards larger than 2 MB lose data in transfers that cross from their second 1 MB bank into the third.

A card that starts with an `IPL4` boot sector boots before the CD-ROM on every model. Save states don't hold the card: loading one, rewinding or run-ahead takes back what was written to the card since that point, and a message says when it can't.

## MIDI

A few games and music tools play their music through a MIDI card, on a Roland MT-32 or a General MIDI (GS) module. **MIDI Card** fits an FMT-402. *Auto*, the default, fits it only for the software that needs it; other games with MIDI music offer it in their own options once a card is fitted. The Marty has no slot for one. With a card fitted, many games take their music tempo from it, even without MIDI music.

**MIDI Out** chooses where the music plays. *Built-in Synth* needs files that are not included with the core, in the frontend's system directory:

- **MT-32**: the control and PCM ROMs of an MT-32 or CM-32L in `geartowns/mt32`, or directly in the system directory. They are recognized by their contents, whatever their names. **Built-in MT-32 Model** picks the unit when there are several.
- **General MIDI**: a sound bank (a SoundFont file, `.sf2` or `.sf3`) in `geartowns/soundfonts`. With several, the first one by name is used.

The core creates the two folders. A game whose synth has no files plays on the other one. *External Port* sends the music to the frontend's MIDI output instead, set in *Settings > Audio > MIDI*; the core's volume options don't change it.

**MIDI Game Music** on *Auto* takes the kind of music from the game database, or from what the game sends. Choose *General MIDI* or *MT-32* for a game it gets wrong.

Loading a state sends the instruments again, and the music goes on from the next note. MIDI music is silent while fast forwarding and rewinding.

## CMOS

The FM Towns stores the boot device, Towns OS settings and the OAK/2 kana-kanji user dictionary in 8 KB of battery-backed CMOS. By default, all content running on the same model shares one CMOS file in the save directory. The CMOS is saved a few seconds after it changes, on restart and when the content is closed. Set **CMOS** to *Per Game* to keep a separate CMOS in each content's `.srm` save file instead.

A new CMOS starts with the stock OAK/2 user dictionary that Towns OS boot disks install. Some games, such as Kyuukyoku Tiger, need it and stop at the Towns OS logo without it. On models with two floppy drives it also starts with Towns OS single-drive mode off, so floppy games such as Rance 2 find their second disk in drive B; a shared CMOS file from an older core version is updated once to match. Delete the CMOS file to start again with a new CMOS.

Save states include the CMOS. Loading a state also brings back the CMOS it was made with, and with the shared CMOS that is saved to the shared file.

## Directories

The Geartowns core's library name is 'Geartowns'.

The Geartowns core saves/loads to/from these directories.

**Frontend's System directory**

| File                  | Description     |
|:---------------------:|:---------------:|
| geartowns/FMT_SYS.ROM | System ROM      |
| geartowns/FMT_DOS.ROM | OS ROM          |
| geartowns/FMT_FNT.ROM | Font ROM        |
| geartowns/FMT_DIC.ROM | Dictionary ROM  |
| geartowns/FMT_F20.ROM | 20-dot Font ROM |
| geartowns/mt32/       | MT-32 or CM-32L ROMs |
| geartowns/soundfonts/ | General MIDI sound banks |

The subfolders and MAME zips directly inside `geartowns` are searched too, and the system directory itself when the `geartowns` folder has no set for the machine.

**Frontend's Save directory**

| File                              | Description              |
|:---------------------------------:|:------------------------:|
| `<model>.geartowns.cmos`          | Shared CMOS, one per model (`model1_2`, `1f_2f`, `10f_20f`, `cx`, `ux`, `ug`, `hg`, `hr`, `ur`, `me`, `ma`, `mx`, `mf_fresh`, `ea`, `fresh_e`, `hc`, `fresh_fs`, `marty`) |
| *.srm                             | Per game CMOS            |
| `<image name>.<CRC32>.geartowns.d77` | Floppy disk working copy |
| `<image name>.<CRC32>.<N>.geartowns.d77` | Working copy of disk N when an earlier disk of the same image is identical |
| `<zip name>.<CRC32>.<M>.<N>.geartowns.d77` | Working copy of disk N of `zip` member M when an earlier member holds the same disk |
| `<content name>.save.d77`         | Save disk                |
| `<m3u name>.save<N>.d77`          | Playlist save disk       |
| `<image name>.save.<extension>`   | Hard disk working copy   |
| `<content name>.icm`              | Per game IC memory card  |
| `geartowns.icm`                   | Shared IC memory card    |
| `<content name>.keys`             | Key mappings for this game |
| `geartowns.keys`                  | Key mappings for all games |

**Frontend's State directory**

| File     | Description |
|:--------:|:-----------:|
| *.state# | State       |

## Geometry and timing

- The Geartowns core reports a dynamic refresh rate that follows the vertical sync rate of the emulated CRTC
- The Geartowns core's provided sample rate is 44100 Hz
- The Geartowns core's base size follows the active video mode, starting at 640x480
- The Geartowns core's max width is 1024
- The Geartowns core's max height is 768
- The Geartowns core's default aspect ratio is 4:3; the ['Aspect Ratio' core option](#core-options) can change it

## Core options

Open **Quick Menu > Core Options** to change these settings. Defaults are shown in **bold**.

For **Boot Device**, **Assign Drive Letters** and **Clock Start**, choose **Quick Menu > Restart**. **Preload CD-ROM** takes effect the next time you insert a disc. For other settings marked (restart), choose **Close Content** and load the content again.

- **Aspect Ratio** [geartowns_aspect_ratio] (1:1 PAR|**4:3 DAR**|16:9 DAR|16:10 DAR)

	Select which aspect ratio will be presented by the core. *1:1 PAR* produces square pixels at monitor resolution, also when **Native Resolution** outputs fewer pixels.

- **Native Resolution** [geartowns_native_resolution] (**Enabled**|Disabled)

	Output one pixel per game pixel, as shaders expect. When disabled, zoomed modes are output at monitor resolution.

- **Frameskip** [geartowns_frameskip] (**Disabled**|Auto|Manual)

	Skip frames to avoid audio crackling when the device is too slow. *Auto* skips when the frontend reports that the audio buffer is about to run out, *Manual* uses **Frameskip Threshold (%)**.

- **Frameskip Threshold (%)** [geartowns_frameskip_threshold] (**33**|15-60 in steps of 3)

	With *Manual* frameskip, skip frames while the audio buffer is below this percentage. Higher values reduce crackling but skip more frames. Shown when **Frameskip** is *Manual*.

- **FM Volume** [geartowns_fm_volume] (**100**|0-200)

	Volume of the FM synthesizer, as a percentage.

- **PCM Volume** [geartowns_pcm_volume] (**100**|0-200)

	Volume of the PCM sound source, as a percentage.

- **CD-DA Volume** [geartowns_cdda_volume] (**100**|0-200)

	Volume of the CD-ROM audio tracks, as a percentage.

- **Buzzer Volume** [geartowns_buzzer_volume] (**100**|0-200)

	Volume of the buzzer that plays system beeps, as a percentage.

- **16-bit PCM Volume** [geartowns_pcm16_volume] (**100**|0-200)

	Volume of the 16-bit PCM of the FM Towns II ME, MA, MX, MF/Fresh, EA, Fresh E, HC and Fresh FS, as a percentage.

- **Built-in MT-32 Volume** [geartowns_mt32_volume] (**100**|0-200)

	Volume of Geartowns's own MT-32, as a percentage. An external MIDI port keeps its own volume.

- **Built-in General MIDI Volume** [geartowns_gm_volume] (**100**|0-200)

	Volume of Geartowns's own General MIDI synth, as a percentage. An external MIDI port keeps its own volume.

- **Virtual Keyboard Button** [geartowns_virtual_keyboard] (**L3**|R3|Off)

	Choose the button on port 1 that shows or hides the [virtual keyboard](https://github.com/drhelius/Geartowns/wiki/Libretro-Core#virtual-keyboard). *Off* disables the gamepad shortcut. With **Game Focus** on, you can also press **Ctrl+F4** (**Cmd+F4** on Apple devices).

- **Virtual Keyboard Position** [geartowns_virtual_keyboard_position] (**Bottom**|Top)

	Choose which edge of the screen the keyboard covers. Press the right shoulder button to move it while playing.

- **Virtual Keyboard Opacity** [geartowns_virtual_keyboard_opacity] (50%|65%|**85%**|100%)

	Lower values show more of the game behind the keyboard. Key labels stay opaque.

- **Allow Opposing Directions** [geartowns_up_down_allowed] (**Disabled**|Enabled)

	Enable this option to press, quickly alternate, or hold both left and right, or up and down, at the same time.

	This may cause movement-based glitches in some software.

	It is best to keep this option disabled.

- **Mouse Sensitivity** [geartowns_mouse_sensitivity] (**5**|1-15)

	Adjust FM Towns mouse sensitivity. Higher values move the cursor faster.

- **Gamepad Mouse** [geartowns_analog_mouse] (**Disabled**|Left stick|Right stick|D-Pad)

	Move the FM Towns mouse with a stick or the D-pad on controller 1. *D-Pad* takes over the directional buttons. Set a port to *Mouse* (port 2 by default).

- **Gamepad Mouse Speed** [geartowns_analog_mouse_speed] (**5**|1-10)

	Adjust how fast the stick or D-pad moves the mouse. Shown when **Gamepad Mouse** is enabled.

- **Keyboard Layout** [geartowns_keyboard_layout] (**Host (US)**|Japanese positions)

	How keyboard keys type on the FM Towns keyboard. *Host (US)* types the character a US keyboard shows on each key. *Japanese positions* types the FM Towns key in the same place on a Japanese keyboard, for kana typing by position. See [Keyboard](#keyboard).

- **Preload CD-ROM (restart)** [geartowns_cdrom_preload] (**Disabled**|Enabled)

	Preload all CD-ROM tracks into RAM. This increases memory usage but may improve performance.

- **CD-ROM Read Speed** [geartowns_cdrom_speed] (**Auto**|1x|2x|4x|8x)

	How fast the drive reads sectors. Auto reads at the speed of the model's drive: 2x on the FM Towns II ME, MA, MX, MF/Fresh, EA, Fresh E, HC and Fresh FS in high-speed mode, 1x on the rest. Faster speeds reduce loading times, but some software may not expect a faster drive.

- **Fast Forward CD-ROM Loads** [geartowns_cdrom_fast_forward] (**Disabled**|Enabled)

	Run at maximum speed while the drive reads data and the game shows a still, silent screen. Normal speed returns as soon as the picture changes or sound plays. Only the pacing changes, emulation stays the same. Needs a frontend that supports fast-forward override, the option is hidden otherwise.

- **Fast Forward CD-ROM Loads Notification** [geartowns_cdrom_fast_forward_notification] (**Enabled**|Disabled)

	Show a message when a CD-ROM load starts running at maximum speed. Hidden when the frontend doesn't support fast-forward override.

- **Disk Control Floppy Drive** [geartowns_floppy_drive] (**Floppy 1**|Floppy 2)

	Select the floppy drive that the frontend's disk control ejects and inserts floppy disks into.

- **Floppy MultiDrive (restart)** [geartowns_floppy_multidrive] (**Disabled**|Enabled)

	Also insert the floppy that follows the boot floppy into drive 2, for software that reads from both drives.

- **Save Disk (restart)** [geartowns_save_disk] (**Disabled**|Enabled)

	Add a blank 2HD floppy disk to the disk control list for software that asks for a user or save disk. It is stored in the save directory.

- **Model (restart)** [geartowns_model] (**Auto**|FM Towns (Model 1/2) (80386DX 16 MHz)|FM Towns 1F/2F (80386DX 16 MHz)|FM Towns 10F/20F (80386DX 16 MHz)|FM Towns II CX (80386DX 16 MHz)|FM Towns II UX (80386SX 16 MHz)|FM Towns II UG (80386SX 20 MHz)|FM Towns II HG (80386DX 20 MHz)|FM Towns II HR (80486SX 20 MHz)|FM Towns II UR (80486SX 20 MHz)|FM Towns II ME (80486SX 25 MHz)|FM Towns II MA (80486SX 33 MHz)|FM Towns II MX (80486DX2 66 MHz)|FM Towns II MF / Fresh (80486SX 33 MHz)|FM Towns II EA / Fresh T (80486SX 33 MHz)|FM Towns II Fresh E / ES / ET (80486DX2 66 MHz)|FM Towns II HC (Pentium 90 MHz)|FM Towns II Fresh FS / FT (Am486DX4 100 MHz)|FM Towns Marty (80386SX 16 MHz))

	The FM Towns model to emulate. Auto picks the machine, CPU speed and RAM the game database names for the game, the FM Towns II HG for 1.44 MB floppy disks, and the FM Towns (Model 1/2) for other content. It is recommended to leave this option on Auto. RetroArch's 'Save Game Options' keeps a choice for one game.

- **CPU Speed (restart)** [geartowns_cpu_clock] (**Auto**|16 MHz|20 MHz|25 MHz|33 MHz|40 MHz|50 MHz|66 MHz|100 MHz)

	Auto runs the CPU at the model's original clock, or at the speed the game database names when Model is on Auto. Devices keep their real timing at any speed. Some software may not expect a faster CPU.

- **Main RAM (restart)** [geartowns_main_ram] (**Auto**|1 MB|2 MB|4 MB|6 MB|8 MB|10 MB|12 MB|16 MB|20 MB|24 MB|26 MB|28 MB|32 MB|48 MB|64 MB|68 MB|96 MB|100 MB)

	Auto uses the model's original RAM, or the RAM the game database names when Model is on Auto. A size the model doesn't offer uses its next size up, or its largest. Some software needs more than 2 MB. Save states grow with it. The RAM size only changes when the content is loaded again; a restart keeps the running size, so achievement and cheat addresses stay valid.

- **FPU (restart)** [geartowns_fpu] (**Auto**|None|80387 or 487SX)

	The math coprocessor: an 80387 card on the 386 models, a 487SX card on the HR, ME, MA, MF/Fresh and EA, built in on the MX, Fresh E, HC and Fresh FS. Auto fits one when the game database names one for the game and Model is on Auto, otherwise it keeps the model's original, none on every emulated model but the MX, Fresh E, HC and Fresh FS, whose FPU can't be removed. The UX, UG, UR and Marty have no socket for it. A few games need one, and some run different code with one fitted.

- **CPU Prefetch Queue (restart)** [geartowns_prefetch] (**Off**|On)

	On 386 and 486 models, *On* lets the CPU execute instructions it fetched before a game overwrote them. Try it for software that depends on this behavior. *Off* is faster. The Pentium model ignores this setting.

- **Speed Mode (restart)** [geartowns_speed_mode] (**Auto**|Compatible|High Speed)

	The FM Towns II models, except the UX, run in compatible or high-speed mode. High speed cuts memory waits and turns on the 486 cache and the 2x CD-ROM where fitted. The system ROM sets the mode at reset from the CMOS, where TownsMENU saves it. Auto uses high speed when Model is on Auto and the game database picks a 486 model, otherwise it keeps the CMOS setting, compatible on a new CMOS. Some software misbehaves in high-speed mode.

- **MIDI Card (restart)** [geartowns_midi_card] (**Auto**|None|FMT-402)

	An FMT-402 MIDI card. Auto fits it only for the games that need one. Other games with MIDI music offer it in their own options with a card fitted. A card changes the music tempo source of many games, with or without MIDI. The Marty has no slot for it. See [MIDI](#midi).

- **MIDI Out** [geartowns_midi] (**Built-in Synth**|External Port)

	Where the music sent to the MIDI card plays. *Built-in Synth* plays MT-32 music on an MT-32 from your own ROMs in `geartowns/mt32` (or the system directory), and General MIDI music on a sound bank (.sf2 or .sf3) in `geartowns/soundfonts`; a game plays on the other one when its own is missing. *External Port* sends it to the port in *Settings > Audio > MIDI*.

- **MIDI Game Music** [geartowns_midi_music] (**Auto**|General MIDI|MT-32)

	The kind of music the game sends to the MIDI card. Auto takes it from the game database, or from what the game sends.

- **Built-in MT-32 Model** [geartowns_mt32_model] (**Auto**|MT-32 (old)|MT-32 (new)|CM-32L)

	The unit the built-in MT-32 plays, when its ROMs are there. Auto plays a CM-32L first, then an MT-32.

- **Boot Device (restart)** [geartowns_boot_device] (**Auto**|CD-ROM|Floppy 1|Floppy 2|Hard Disk ID 0|Hard Disk ID 1|Hard Disk ID 2|Hard Disk ID 3|Hard Disk ID 4|IC Memory Card)

	Holds the system ROM's boot keys at power-on and on every restart: C+D for the CD-ROM, F+0 or F+1 for a floppy drive, H+0 to H+4 for a SCSI hard disk, I+C+M for the IC memory card, released at the first read from a disk. The 1F/2F and later models read them; the Model 1/2 and Marty ROMs don't. Auto boots as usual, the CD first, so a hard disk boots with a bootable CD in the drive only when it is chosen here. A memory card that starts with a boot sector boots ahead of the CD on every model.

- **Assign Drive Letters (restart)** [geartowns_drive_letters] (**Enabled**|Disabled)

	Towns OS keeps hard disk drive letters in the CMOS, not on the disk. When enabled, each restart gives free letters to the partitions the CMOS doesn't list yet, so disks set up elsewhere boot. When disabled, register them yourself in Towns OS.

- **Fast Hard Disk Timing** [geartowns_hard_disk_fast_timing] (**Disabled**|Enabled)

	Shortens hard disk bus phases and transfers, so the machine waits about a quarter of the time for the disk when it loads, saves or installs. When disabled, hard disks run at the machine's pace.

- **IC Memory Card (restart)** [geartowns_memory_card] (**Off**|Per Game|Shared)

	Puts an IC memory card in the slot, kept in the save directory. 'Per Game' uses a card named after the content, 'Shared' one card for all content. A missing card is created blank with the size below; Towns OS formats it with TICMFMT once CONFIG.SYS loads TICM.SYS.

- **IC Memory Card Size (restart)** [geartowns_memory_card_size] (64 KB|128 KB|256 KB|512 KB|**1 MB**|2 MB|4 MB|8 MB|16 MB|32 MB|64 MB)

	Size of a new blank IC memory card. An existing card keeps its size. The UG reaches the first 1 MB of a card, the Model 1/2, 1F/2F and 10F/20F the first 16 MB.

- **Clock Start (restart)** [geartowns_rtc] (**Host time**|Fixed date)

	Start the FM Towns clock from the host time or from a fixed date (January 1, 1990). A fixed date makes netplay and replays independent of each computer's clock.

- **CMOS (restart)** [geartowns_cmos] (**Shared**|Per Game)

	*Shared* keeps one [CMOS](#cmos) file per machine model. *Per Game* stores the settings in the game's `.srm` file and is recommended for netplay.

- **CPU Dynarec** [geartowns_dynarec] (**Enabled**|Disabled)

	Use dynamic recompilation. Most games will run faster but some games may run slower.

	The core falls back to the interpreter if the frontend can't run generated code. This option is not available on platforms without dynarec support, such as iOS and tvOS.

## Joypad

Port 1 defaults to **Original gamepad** and port 2 to **Mouse**. Both ports also accept **Marty gamepad**, **6 button gamepad** and **Keyboard**, port 1 accepts **Mouse** and port 2 **Original gamepad**. For a second gamepad, set port 2 to a gamepad type.

| RetroPad Inputs                             | Original gamepad | Marty gamepad | 6 button gamepad |
|---------------------------------------------|------------------|---------------|------------------|
| ![](../image/retropad/retro_dpad_up.png)    | D-Pad Up         | D-Pad Up      | D-Pad Up         |
| ![](../image/retropad/retro_dpad_down.png)  | D-Pad Down       | D-Pad Down    | D-Pad Down       |
| ![](../image/retropad/retro_dpad_left.png)  | D-Pad Left       | D-Pad Left    | D-Pad Left       |
| ![](../image/retropad/retro_dpad_right.png) | D-Pad Right      | D-Pad Right   | D-Pad Right      |
| ![](../image/retropad/retro_select.png)     | Select           | Select        | Select           |
| ![](../image/retropad/retro_start.png)      | Run              | Run           | Run              |
| ![](../image/retropad/retro_a.png)          | A                | A             | C                |
| ![](../image/retropad/retro_b.png)          | B                | B             | B                |
| ![](../image/retropad/retro_y.png)          |                  |               | A                |
| ![](../image/retropad/retro_x.png)          |                  |               | Y                |
| ![](../image/retropad/retro_l1.png)         |                  |               | X                |
| ![](../image/retropad/retro_r1.png)         |                  | Zoom          | Z                |

A port set to **Keyboard** has no FM Towns gamepad. Use RetroArch's keyboard mapping in *Quick Menu > Controls* to assign FM Towns keys to the RetroPad buttons of that port.

## Mouse

The mouse is in port 2 by default. Set port 1 to *Mouse* to move it there; port 2 left at *Mouse* then works as an **Original gamepad**, since only one mouse is supported. The FM Towns mouse follows the mouse of RetroArch's first user, whichever port it is plugged into. Adjust movement with **Mouse Sensitivity**.

| RetroMouse Inputs | FM Towns Mouse |
|-------------------|----------------|
| Mouse movement    | Movement       |
| Left button       | Left button    |
| Right button      | Right button   |

Enable **Gamepad Mouse** to control the mouse with the first controller.

| RetroPad Inputs                              | FM Towns Mouse |
|----------------------------------------------|----------------|
| Left stick, right stick or D-pad             | Movement       |
| ![](../image/retropad/retro_l2.png)          | Left button    |
| ![](../image/retropad/retro_r2.png)          | Right button   |

## Virtual keyboard

Press **L3** on port 1 to open the keyboard while the game runs. Select a key with the D-pad or left stick. **B** presses the key, **Y** holds or releases it, **R** moves the keyboard and **A** closes it. You can also click or tap keys.

## Keyboard

Letters, numbers, cursor keys, the numeric keypad, Shift, Ctrl, Alt, Tab, Space, Enter, Backspace, Insert, Delete and Home map to the FM Towns keys with the same names.

With **Keyboard Layout** at *Host (US)*, the default, letter, digit and symbol keys type what a US keyboard shows on them. When the FM Towns keeps that character on the other shift, the core presses or lifts the FM Towns SHIFT for that key: `Shift+2` types `@`, `'` types `'`, `Shift+;` types `:` and `Shift+-` types `_`. Every ASCII character but `` ` `` and `~` can be typed. RetroArch reports keys by their place on the keyboard, so on other layouts the keys type what the US key in the same place shows.

With *Japanese positions*, each key types the FM Towns key in the same place on a Japanese keyboard:

| Host key           | FM Towns key  |
|--------------------|---------------|
| = (equals)         | ^             |
| [ (left bracket)   | @             |
| ] (right bracket)  | [             |
| \\ (backslash)     | ¥             |
| ' (quote)          | :             |

No host key types the FM Towns `]` key with *Japanese positions* until the [keyboard mapper](#keyboard-mapper) gives it one.

!!! attention
	Outside *Game Focus* mode, RetroArch does not pass keys bound to hotkeys or to RetroPad buttons to the core. With the default bindings this includes F1-F9, F11, Enter, Space, Escape, the cursor keys and many letters. Enable *Game Focus* (Scroll Lock by default) before typing, or set *Settings > Input > Auto Enable 'Game Focus' Mode* to *Detect*. On keyboards without Scroll Lock, bind *Game Focus* to another key in *Settings > Input > Hotkeys > Game Focus (Toggle)*.

Other keys that map to a different FM Towns key, in both layouts:

| Host key           | FM Towns key  |
|--------------------|---------------|
| F1 - F15           | PF1 - PF15    |
| Escape / Pause     | BREAK         |
| ` (backquote)      | ESC           |
| \\ (ISO, left of Z)| _             |
| Caps Lock          | CAPS          |
| Page Up            | PREVIOUS      |
| Page Down          | NEXT          |
| Print Screen       | COPY          |
| Right Alt          | Kana/Kanji    |
| Left Super         | NO CONVERT    |
| Right Super        | CONVERT       |
| Menu               | HIRAGANA      |

The FM Towns HALF/FULL, PF16-PF20, keypad 000 and dictionary keys have no host key by default.

### Keyboard mapper

Press Ctrl+F1 (Cmd+F1 on macOS) to stop the machine and show its keyboard. Click an FM Towns key with the mouse or a touch screen, then press the host key that should drive it; click the **x** on a host key to remove it. Press the same keys again, or click **Close**, to go back to the game. Ctrl+F2 (Cmd+F2 on macOS) turns the game's changes off and on. RetroArch keeps F1 and F2 for itself outside *Game Focus* mode.

Choose **This Game** to save mappings in `<content name>.keys` or **All Games** to save them in `geartowns.keys`. Both files are in the save directory. The [Geartowns wiki](https://github.com/drhelius/Geartowns/wiki/Keyboard-Mapper#key-files) lists the key names for manual editing.

## External Links

- [Official Geartowns GitHub Repository](https://github.com/drhelius/Geartowns)
- [Libretro Geartowns Core info file](https://github.com/libretro/libretro-super/blob/master/dist/info/geartowns_libretro.info)
- [Report Libretro Geartowns Core Issues Here](https://github.com/drhelius/Geartowns/issues)
