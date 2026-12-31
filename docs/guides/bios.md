---
title: "BIOS Files for RetroArch Cores"
description: "What BIOS files are, which RetroArch cores need them, and where to put the BIOS files you dumped from your own hardware."
---

# BIOS

<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/VoZPbBp6sco" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

A BIOS file is a copy of the operating system used by the hardware that a Core is emulating. Some Cores need BIOS files in order to correctly emulate hardware and/or software as needed by the content. RetroArch and LibRetro do not share any copyrighted system files or game content. You must provide your own BIOS and content in accordance with your local laws as applicable.

**Example**

|   Core             |Required                          |Optional|
|----------------|-------------------------------|-----------------------------|
|[Beetle PSX HW](../library/beetle_psx_hw.md)|✕           |✔            |
|[mGBA](../library/mgba.md)|✕           |✔            |
|SwanStation|✕|✔|
|[PCSX ReArmed](../library/pcsx_rearmed.md)|✕           |✔            |

Beetle PSX, Beetle PSX HW and SwanStation come with [OpenBIOS](https://pcsx-redux.consoledev.net/openbios/), the free BIOS made for the emulator [PCSX-Redux](https://github.com/pcsx-redux/pcsx-redux). They use it when there is no BIOS file.

![Basic Workflow](https://cdn.discordapp.com/attachments/615183202239381544/757354372064739428/Workflow-Diagram.png)

## High-Level Emulation (HLE)

High-Level Emulation (HLE) tries to reproduce the console's outputs instead of its actual behavior, though bugs and glitches are often common.

## Where do BIOS files go?

Usually BIOS files go to RetroArch's "system" directory. Check settings --> directory and the core documentation to be sure.
