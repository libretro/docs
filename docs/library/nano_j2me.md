---
title: "nano_j2me – Mobile J2ME core for RetroArch"
description: "Native C99 J2ME runtime for libretro: JSR-226 M2G/SVG, M3G software 3D, MIDI/MP3/AMR/WAV/ADPCM audio, MPEG-4 Part 2 and H.263 video, manual save states, cheat search and multi-touch."
---

# Mobile - J2ME (nano_j2me)

## Background

nano_j2me is a native C99 runtime for J2ME MIDlets. The libretro core embeds the
runtime and opens the game's JAR itself; it needs no separately installed JVM
or helper process. Its target API includes MIDP 2.0, JSR-226 M2G and selected handset APIs.
Compatibility and performance vary by title and host.

The nano_j2me core is developed by nano_j2me contributors.

Runtime implementation code is MIT licensed, with the selected third-party MIT
notices retained. Built-in AMR numeric data are separately Apache-2.0 licensed;
bundled font-derived data are SIL OFL 1.1. The complete package includes these
separate data licenses and notices. The project's provenance records describe
the source replacements and bounded implementation reviews.

- [Project source](https://github.com/lucinhu/nano_j2me)
- [Runtime license](https://github.com/lucinhu/nano_j2me/blob/main/LICENSE)
- [Third-party review and submission status](https://github.com/lucinhu/nano_j2me/blob/main/docs/LIBRETRO_SUBMISSION.md)
- [Local build guide](https://github.com/lucinhu/nano_j2me/blob/main/docs/LIBRETRO.md)

## Requirements and content

No BIOS, firmware, external JVM or system files are required. Load a local **`.jar`** or **`.jad`** file. A JAD may name a JAR in the same
directory using `MIDlet-Jar-URL`. Spaces can be written as `%20`. The core
checks `MIDlet-Jar-Size` when present. JAD attributes override JAR manifest
attributes, including `MIDlet-1` and values returned by `getAppProperty`.
Keep both files available. Remote URLs, directories and suite selection are
unsupported. The descriptor limit is 65,535 bytes and the JAR limit is 64 MiB.

The core library must match the frontend's OS, architecture and ABI. Android
arm64-v8a requires a 64-bit frontend; armeabi-v7a requires a 32-bit frontend.
Cross-build checks are available for Linux ARM and three Android ABIs; device
runtime compatibility is not established by those checks. macOS is unverified.

## Features

| Feature | Support |
| --- | --- |
| Restart | Yes; reloads the content |
| In-game RecordStore / FileConnection saves | Yes; core-managed files |
| Save states | Basic manual save/load; see limitations below |
| Rewind | Usable when the state fits the frontend buffer (see above); no claim for auto-heap states |
| Runahead | Not advertised or validated |
| Netplay | Not advertised or validated |
| Deterministic states | No claim |
| Core options | Yes, v2 with legacy fallback; content reload required |
| RetroPad | One controller |
| Keyboard | Yes, handset keypad callback |
| Pointer | Yes, touch/mouse canvas input; multi-touch below |
| Multi-touch | Yes: every frontend pointer becomes an independent finger for the Nokia MultipointTouch API (up to 4 concurrent); a plain MIDP `Canvas` still keeps a single pointer owner |
| M2G / SVG | Yes: JSR-226 `SVGImage`/`SVGAnimator` with an SVG Tiny renderer and a SMIL animation subset; see below |
| Hardware rendering | No; software RGB565 |
| Cheats / achievements / disc control | Arena-offset cheat codes (below); no achievements or disc control |
| libretro save RAM / exposed memory | No SAVE_RAM; SYSTEM_RAM exposes the JVM arena as a memory map |
| Network | Optional HTTP, HTTPS and TCP clients |
| Bluetooth | Optional Linux Classic Bluetooth serial client |
| Sensors / rumble | Frontend-dependent |

### Known runtime limitations

The runtime is a native MIDP implementation with a cooperative frame model, not
a handset. Most titles are unaffected, but the following behaviours are
documented rather than hidden; the full list lives in
[the project's limitations page](https://github.com/lucinhu/nano_j2me/blob/main/docs/LIMITATIONS.md):

- **Handset event-thread ordering.** `startApp()`, the loader threads and the
  first paint run cooperatively rather than on a handset event thread. A few
  titles depend on the exact ordering: `TheMummy_K700F` waits for a
  `showNotify()`-style boot handshake that never arrives and stays black;
  `Skater_by_BFLM` renders in the desktop runner but stays black in this core
  because its splash paint must run before the loader thread's first
  timeslice. Both are documented title-level gaps, not general failures.
- **Long frames and save requests.** Save/load requests are served between
  frames; a title whose single frame runs longer than a few seconds (a game loop
  inside the MIDlet constructor, a very slow loader, one long paint) can refuse
  a manual state. The state itself is written correctly in those cases.
- **Virtual clock.** One `retro_run()` advances one 60 Hz frame; titles that
  pace themselves on the wall clock are fine, but tools that drive frames
  without pacing can starve them.
- **Rendering.** All shipped cores use the software rasteriser
  (`hw_render = false`). An optional GLES2 backend exists for SDL2 host builds
  and is experimental; it was measured slower than software on the test GPU and
  is not part of the released cores.
- Rewind, netplay, runahead and determinism have no claim beyond what the
  Features table and the save-state section state.

### Save-state limitations

The VM worker services save/load requests at a safe boundary. Java execution
state, front/back framebuffers and virtual clock are included. Restore validates
a fresh candidate VM before replacing the live VM; incompatible or damaged
states are refused.

States are **architecture, ABI, endianness and build dependent**. Use the same
core build, JAR and descriptor with matching heap/device/rotation/sound/pointer options.
They are not a portable archival format. Decoded heap PCM and its media
cursor are restored without reopening a codec. Native audio handles and device
queues are cleared, so encoded/native-only playback may stop. RecordStore
files, FileConnection contents and other external resources are not rewound.
A load can therefore combine earlier Java state with later files. A VM unable
to reach a safe point can refuse a request, and a save or load requested while
the frontend is paused can be refused when the current frame never reaches the
boundary where requests are served. State size scales with the heap budget. These basic manual states do not
establish determinism or support for netplay or runahead. Frontend rewind is a
frontend feature over these states: it works when the state size fits the
frontend's rewind buffer (a 16 MB heap is comfortably usable), and is not
advertised for the auto-heap states.

### Cheat search memory

The runtime keeps its Java objects in a single arena that is reserved at
startup and never moved, so a frontend can run a cheat search (scan a value,
then patch it) over a stable window. The core publishes that arena as
`RETRO_MEMORY_SYSTEM_RAM` and as one `RETRO_MEMDESC_SYSTEM_RAM` descriptor in
`SET_MEMORY_MAPS`; both follow the `nano_j2me_heap` option (16-128 MB) and are
re-published after a save state is loaded, because a load replaces the arena.

Writes into the window are raw and unsynchronised: they are a debugging tool,
not a save channel, and a wrong write can corrupt the running program.

### Cheat codes

The core implements `retro_cheat_set()`/`retro_cheat_reset()` for one
core-specific code form, `<arena offset>:<hex bytes>`, where the offset is a
byte offset into the exposed `SYSTEM_RAM` window (frontend `+0x` style
addresses are not used; cheat offsets are arena-relative). The bytes are re-applied at the start of every
`retro_run()`, so a game writing the old value back does not cancel the cheat;
disabling the entry or `retro_cheat_reset()` stops the writes, and malformed
codes are ignored with a warning. The intended workflow is the frontend's
cheat search over the same window: search for a value, patch it once to learn
the offset, then store a cheat entry with that offset. No cheat database and
no Game Genie/GameShark/Action Replay decoding is provided because the arena is
a managed Java heap rather than a flat address space.

## Directories

In-game saves use the frontend's save directory:

| Path beneath the save directory | Purpose |
| --- | --- |
| `nano_j2me/<normalized JAR stem>/` | RecordStore files |
| `nano_j2me/<normalized JAR stem>/files/` | FileConnection root |

If no save directory is supplied, the core falls back to the system directory,
then the current directory. The stem stops at the first dot, lowercases ASCII
and replaces runs of non-alphanumeric characters with underscores. Filenames
that normalize identically can share data; use distinct stems or separate save
directories. Frontend save-state files are separate from these in-game files.

## Geometry and timing

| Property | Value |
| --- | --- |
| MIDlet canvas | 240×320 |
| Output at 0° / 180° | 240×320, aspect ratio 3:4 |
| Output at 90° / 270° | 320×240, aspect ratio 4:3 |
| Video format | RGB565 |
| Reported refresh rate | 60 Hz |
| Audio | 44.1 kHz stereo; 735 sample frames per frontend frame |

Rotation occurs inside the core; do not add the same rotation in the frontend.
The handset canvas coordinates remain unchanged. A game's own animation rate
can be below the reported frontend rate. Pause/fast-forward/slow motion affect
virtual time.  Normal play follows real time and gives no deterministic
execution guarantee (threaded execution, external resources, wall-clock
sampling).  The opt-in `nano_j2me_deterministic` option provides a
reproducible baseline for replay and a future netplay path; see
*Deterministic timing* below.

## M2G and SVG

JSR-226 support (v0.6.5 and later) lives in the built-in
`javax.microedition.m2g` API and does not call an external SVG library. It
covers `SVGImage`, `SVGAnimator`, `SVGEventListener`, `ScalableGraphics` and
the DOM/SVG interfaces those types reference.

- **Parser and renderer.** A self-contained SVG Tiny parser rejects malformed
  XML, duplicate IDs and invalid `<use>` references. The 2D renderer handles
  paths and basic shapes, text and `<tspan>`, `<use>`, `<image>`, nested
  `<svg>`, `viewBox`/`preserveAspectRatio`, style inheritance and inline
  styles, transforms, clipping and opacity.
- **DOM and geometry.** Element creation, insertion, removal and
  `getElementById` are implemented together with trait getters/setters,
  `getBBox`, `getScreenCTM`, `getScreenBBox`, hit testing, DOM events and
  focus handling.
- **Animation.** A minimal SMIL timeline implements `animate`, `set`,
  `animateColor` and `animateTransform`: `begin`, `end`, `dur`,
  `repeatCount`, `fill`, `keyTimes`, `calcMode` (`discrete`, `spline` with
  `keySplines`, and `paced`), and value/color/transform interpolation.
  `SVGAnimator` advances the timeline with a `java.util.Timer` and repaints
  its canvas.
- **Resources.** `ExternalResourceHandler` is called for relative references,
  and `SVGImage.createImage` accepts `resource:`, `file:`, `http(s):` and
  `jar:` URLs (plus local files as a fallback). `data:` URIs work without a
  handler.

Limitations: this is not the complete SMIL 1.2/1.1 event model (access-key
triggered begins and the animation element's own begin/end/repeat events are
not implemented), and it does not implement SVG 1.2 filters, gradient or
pattern painting, or CSS stylesheets.

## Connectivity and device input

These options are available in v0.6.0 and later. Open
**Quick Menu → Core Options**, change the settings, then close and reload
the content. Use a per-game override to allow access only for trusted games.

- **System → Network access** enables HTTP, HTTPS and TCP clients on builds
  with libcurl. A game may contact remote servers or local network services.
  This does not restore discontinued game servers or enable RetroArch netplay.
- **System → Bluetooth access** enables the Linux BlueZ client. Turn on
  the system adapter and pair devices in the OS first. A game can query the
  adapter and connected Classic Bluetooth devices, and open a direct serial
  connection such as `btspp://001122334455:3` on channels 1–30. The core does
  not run an active scan, publish a service, implement SDP lookup, listen for
  incoming connections or support L2CAP. Games requiring those features cannot
  use this path for multiplayer.
- **Input → Device sensors** exposes the accelerometer (m/s²), gyroscope
  (rad/s) and ambient light (lux) through JSR 256 when the frontend supplies
  them on port 1. A missing or declined sensor is omitted.
- **Input → Vibration** lets MIDP and Nokia vibration requests drive a
  controller motor. Automatic mode tries the weak motor first and falls back
  to the strong motor if the frontend declines. The core stops the motor on
  expiry, cancellation and unload.

Network, Bluetooth and sensor input default to disabled. Deterministic timing
keeps all three off. A build without a network or Bluetooth backend omits
that option. When a network or Bluetooth backend is active, manual save states
and rewind are unavailable for the session because live connections cannot be
restored. In-game RecordStore saves remain available.

HTTP and HTTPS requests can reuse connections within a game session.
Unloading content interrupts pending HTTP, TCP and Bluetooth waits and
releases the session's connections. Calls still run on the VM worker, so
a slow server can delay gameplay while the game waits for a reply.

## Heap and state compatibility

The automatic heap setting chooses 32–64 MB to limit the size of frontend
state buffers. Select 128 MB manually for games that need it. Use the same
heap size when restoring a state. In-game RecordStore files are independent
of this setting.

RetroArch 1.22.2 on Linux restored compressed automatic states at 128 MB
from both JAR and JAD launches. An earlier headless check ended before the
queued load completed. The regression test now waits for the core's restore
message. Leave compression enabled if desired.

The VM saves the arena through its last allocated block. This skips the
unused tail after garbage collection and preserves object offsets and heap
capacity. The frontend still reserves a fixed buffer based on the heap limit.

## Core options

Most options take effect on **content reload**; the frame-rate limit is
applied immediately. Defaults are bold.

| Option (key) | Values | Description |
| --- | --- | --- |
| Renderer (`nano_j2me_renderer`) | **software**, hardware | optional OpenGL drawing path; only present in hardware-enabled builds |
| Device profile (`nano_j2me_device`) | **generic**, nokia6230, sonyericsson-k750, motorola-e398, samsung-sgh-e700, siemens-s65 | handset system properties and key conventions |
| Screen size (`nano_j2me_screen`) | **240x320**, 176x208, 128x160, 320x240 | canvas size the MIDlet sees; reported geometry follows |
| Screen rotation (`nano_j2me_rotation`) | **0**, 90, 180, 270 | rotate output, including reported geometry |
| Locale (`nano_j2me_locale`) | **auto** (en-US), en-US, zh-CN, zh-TW, ja-JP, ko-KR, de-DE, fr-FR, es-ES, ru-RU | `microedition.locale` system property; auto keeps the runtime default and never uses the host locale |
| Frame rate limit (`nano_j2me_fps`) | 15, 20, **30**, 60, 0 | presentation cap in frames per second; 0 means unlimited; applied without a reload |
| Java heap (`nano_j2me_heap`) | **auto**, 16, 32, 64, 128 | MB; auto selects host RAM / 16, clamped to 32–64 MB in 8 MB steps; unknown RAM uses 32 MB |
| Font (`nano_j2me_font`) | **auto**, system, builtin | external TrueType font selection, see below |
| Deterministic timing (`nano_j2me_deterministic`) | **disabled**, enabled | fixed 60 Hz virtual clock, 60 fps cap and counter-seeded default `Random`; two runs with the same input then present identical frames for frame-driven titles. See *Deterministic timing* below |
| Audio output (`nano_j2me_sound`) | **enabled**, disabled | PCM and tone output |
| Touchscreen pointer (`nano_j2me_pointer`) | **enabled**, disabled | canvas pointer events |
| Vibration (`nano_j2me_rumble`) | **auto**, half, strong, disabled | motor choice or half intensity |
| Device sensors (`nano_j2me_sensors`) | **disabled**, enabled | request supported frontend sensors |
| Network access (`nano_j2me_network`) | **disabled**, enabled | allow HTTP, HTTPS and TCP clients with libcurl |
| Bluetooth access (`nano_j2me_bluetooth`) | **disabled**, enabled | allow Linux BlueZ RFCOMM clients |
| Button A (`nano_j2me_btn_a`) | **FIRE**, any binding below | A key |
| Button B (`nano_j2me_btn_b`) | **SOFT_RIGHT**, any binding below | B key |
| Button X (`nano_j2me_btn_x`) | **SOFT_LEFT**, any binding below | X key |
| Button Y (`nano_j2me_btn_y`) | **CLEAR**, any binding below | Y key |
| Button L (`nano_j2me_btn_l`) | **GAME_A**, any binding below | L key |
| Button R (`nano_j2me_btn_r`) | **GAME_B**, any binding below | R key |
| Button Select (`nano_j2me_btn_select`) | **0**, any binding below | Select key |
| Button Start (`nano_j2me_btn_start`) | **5**, any binding below | Start key |

Screen size is emulated by the runtime, not scaled by the frontend: the MIDlet
paints its canvas at the selected size and the reported geometry changes with
it. Rotation stays a core-side transform on top of that canvas.

Each button option accepts `NONE`, `FIRE`, `UP`, `DOWN`, `LEFT`, `RIGHT`, `0`–`9`,
`STAR`, `POUND`, `SOFT_LEFT`, `SOFT_RIGHT`, `CLEAR`, `GAME_A`–`GAME_D`, `VOLUP`,
`VOLDOWN` and `POWER`.

## Deterministic timing

`nano_j2me_deterministic` (default **disabled**) replaces real-time pacing with
a fixed schedule: every `retro_run()` advances the MIDlet clock by exactly one
60 Hz step, the frame cap is forced to 60 fps, and default
`java.util.Random()` instances are seeded from a VM counter in construction
order instead of the port clock.  With it enabled, frame-driven titles present
byte-identical frames across identical runs (verified in the project's
`check_libretro_determinism` test).  Titles that sample the clock inside a
frame can still differ between runs because the VM thread runs asynchronously
with the frontend tick, so **netplay is not advertised** yet: it additionally
needs frame-locked single-step execution.

## Fonts

With Font set to **auto**, the core tries `nano_j2me/font.ttf` then
`nano_j2me/font.ttc` under the frontend system directory, followed by common OS
font paths. **system** restricts lookup to the frontend system directory;
**builtin** uses bundled bitmap fonts. Reload content after changing the option.

TrueType `glyf` outlines and supported TTC collections are accepted. CFF/OTTO
fonts are not supported. Use a font with Chinese coverage for CJK games; missing
glyphs and unsupported fonts fall back to the bundled faces. The core logs the
selected path and does not redistribute system fonts. Bundled fallback data
retains its separate OFL license even when an external primary font is selected.

States require the same accepted font bytes after reload. Their envelope version
2 rejects the previous version-1 format. Loaded font bytes remain pinned for the
current session, including state restore.

## Controllers

One RetroPad controls the handset. D-pad directions are fixed; other bindings
can be adjusted in Core Options after which the content must be reloaded.

| RetroPad | Default J2ME input |
| --- | --- |
| D-pad | UP / DOWN / LEFT / RIGHT |
| A | FIRE |
| B | SOFT_RIGHT |
| X | SOFT_LEFT |
| Y | CLEAR |
| L | GAME_A |
| R | GAME_B |
| Select | 0 |
| Start | 5 |

The keyboard callback maps `0`–`9` and keypad digits, `*`/`#`, Enter/Space
(FIRE), arrows, Backspace (SOFT_RIGHT), Tab (SOFT_LEFT) and Escape (CLEAR).
Frontend hotkeys can intercept these keys. Pointer input maps touch/mouse
coordinates and presses back through the selected presentation rotation.

### Multi-touch

The core reads `RETRO_DEVICE_ID_POINTER_COUNT` and delivers every active
pointer with its own id, coordinates and press/release state. Games that use
the Nokia Asha `MultipointTouch` API see each finger separately (the runtime
supports four simultaneous fingers); a title that only draws through a MIDP
`Canvas` still receives one pointer owner at a time, so single-pointer games
are unaffected. Disable the `nano_j2me_pointer` option to stop pointer
delivery entirely; the touch pointer is never synthesised from the RetroPad.

## Compatibility

The default build routes built-in WAV, MIDI, tone, MP3 Layer III, AMR narrowband
and supported H.263/MPEG-4 Part 2 decoding through the core. This is not a claim
of complete JSR-135 format/profile support. Features depend on compile-time
switches. AMR validates the complete input before trying the host audio hook
and available system/custom providers; only a complete 8 kHz mono PCM16 result
is accepted. Failure, unsupported format or partial/stalled output falls back
to the built-in decoder using the original input. System PCM can differ from
the built-in decoder. See [system AMR configuration and evidence](https://github.com/lucinhu/nano_j2me/blob/main/docs/SYSTEM_AMR.md).

The native backend defaults to `NJ_ENABLE_SYSTEM_AMR=AUTO` on supported hosted
Android, Apple and Windows configurations. `0` disables that automatic backend
but leaves explicitly installed port/custom providers eligible. Android's
existing Java audio hook retains priority; a VM-less Android CLI falls back
immediately. Linux uses the built-in decoder unless a port/custom provider is
installed. The native service has actual API 21 x86_64 Android app evidence
(nine cases); Apple evidence is API mocks and arm64/x86_64 compile checks.
Windows has SDK fault-path tests and Wine checks, where an actual AMR codec
was unavailable. These are distinct from full core/device validation and do
not establish Apple device or native Windows codec success.

The core runs one game at a time. A successful boot or cross-build does not prove
a title is playable to completion. Refer to project verification records for
specific tested content and environment details; no commercial JARs are supplied
by this page.
