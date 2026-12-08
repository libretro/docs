# Backdrops

A **backdrop** is an image drawn over the whole window, behind the game screen. It fills the bars around content that does not cover the whole display, such as a 4:3 game on a 16:9 screen.

The backdrop sits under the game and its shader output: shaders apply to the game only, never to the backdrop. Unlike an [overlay](libretro-overlays.md), a backdrop is never drawn over the game and has no touch or input functions.

Backdrops are drawn by the `gl`, `glcore`, `vulkan`, `d3d10`, `d3d11` and `d3d12` video drivers.

## Turning it on

Open `Quick Menu` > `Backdrop` while content is running and turn on `Enable Backdrop`, then save a [backdrop preset](#backdrop-presets) to keep it. The same settings are under `Settings` > `Video` > `Output`.

## Where backdrops come from

With `Auto-Load Backdrop` on (the default), RetroArch picks an image from the **Backdrops** directory (`Settings` > `Directory` > `Backdrops`). When that is not set, it is a `backdrops` folder beside the overlays folder.

The first image found is used:

1. `[content folder]/[game].png`
2. `[content folder]/backdrop.png`
3. `[core]/[game].png`
4. `[core]/backdrop.png`
5. `backdrop.png`

- `[content folder]` is the name of the folder holding the content, for example `genesis` for `roms/genesis/Sonic.md`.
- `[core]` is the core's name, as in core overrides, for example `Genesis Plus GX`.
- `[game]` is the content's file name without its extension.

`[game]` is tried in full first, then with its bracketed tags dropped one at a time from the end. For `Sonic the Hedgehog (USA, Europe) [!].md` the names tried are:

- `Sonic the Hedgehog (USA, Europe) [!].png`
- `Sonic the Hedgehog (USA, Europe).png`
- `Sonic the Hedgehog.png`

So one `Sonic the Hedgehog.png` covers every region and revision of the game.

Each name can also be a JPEG, WebP, BMP or TGA image (`.jpg`, `.jpeg`, `.webp`, `.bmp`, `.tga`). When several exist with the same name, `.png` is used first, then that order.

A `Backdrop Image` chosen by hand is used instead of all of these. Press Start on it to clear it and go back to auto-loading.

An example layout:

```
backdrops/
├── backdrop.png                       (any content without its own)
├── genesis/
│   ├── backdrop.png                   (everything in the genesis folder)
│   └── Sonic the Hedgehog.png         (any Sonic the Hedgehog (...) file)
└── Genesis Plus GX/
    └── backdrop.png                   (anything run with this core)
```

## Downloading box art

With `Download Missing Backdrop` on (off by default), a game that has no image of its own gets its box art downloaded when it starts:

1. The game is identified the way the content scanner does it: by the CRC of the ROM (or of the file inside a zip), or by the serial of a disc image, looked up in the databases of the systems the running core supports. These are the `.rdb` files from `Online Updater` > `Update Databases`.
2. The box art for the name found there is downloaded from the libretro thumbnail server, or from the [libretro-thumbnails](https://github.com/libretro-thumbnails) repositories on GitHub when the server does not have it.
3. It is saved as `[content folder]/[game].png` in the Backdrops directory and shown at once. Later runs use the saved file without going online.

Because the game is identified by its contents, a renamed ROM still gets the right box art. Without the databases, or when the game is not in them, the content's own file name is tried in each of the core's systems.

Some names in the libretro-thumbnails repositories are links to another name's image; the link is followed. Only a whole PNG image is kept: anything else that comes back is discarded and the next source is tried. An image in the Backdrops directory that is cut short is passed over, so the next image in the list is shown instead, and a game's own broken image is downloaded again.

## Placement

`Backdrop Scaling` sets how the image fits the window:

- **Stretch**: fills the window, ignoring the image's aspect ratio.
- **Fit**: as large as fits in the window, keeping its aspect ratio.
- **Fill**: covers the whole window, keeping its aspect ratio; parts may be cut off.
- **Manual**: `Backdrop Scale` sets the image's height in window heights.
- **Split**: keeps the image's left and right parts at the window's edges, at their own aspect ratio, and fills the gap between them. This suits artwork made for one aspect ratio shown at another, the way the Mega Bezel shader presets split their bezels.
    - `Backdrop Split Center` keeps that much of the image's middle whole, centered.
    - `Backdrop Split Repeat Width` fills the gaps with copies of a band of that width taken beside the cut; at 0 the pixels at the cut are stretched across the gap.
- **Autoscale** (the default): like Fit, and with `Backdrop Repeat` on, the image is made just narrow enough that a whole number of copies spans the window, the first starting at its left edge and the last ending at its right edge. Images get narrower, never wider, so none is cut off at the sides. Without Repeat it is the same as Fit.

`Backdrop Alignment` centers the image on the window, or on the game screen when that is off center (for example with a custom viewport). `Backdrop Offset X` and `Backdrop Offset Y` move it from there, in window widths and heights.

`Backdrop Repeat` fills the window around a smaller image with copies of it. `Mirror` flips every other copy so the edges meet. It is not used when split.

`Backdrop Opacity` blends the image with the black behind it.

## Backdrop presets

The settings of the `Backdrop` menu are not saved with the main configuration. Like shader presets, they are saved as **backdrop presets** from the end of the `Backdrop` menu:

- `Save Global Backdrop Preset`: for all content.
- `Save Core Backdrop Preset`: for all content run with the current core.
- `Save Content Directory Backdrop Preset`: for all content in the same folder as the current file.
- `Save Game Backdrop Preset`: for the current content only.

When content starts, the most specific preset found is loaded: game, then content directory, then core, then global. Without any, the default settings are used. A `Remove` entry appears next to each preset that exists.

Presets are saved in the configuration directory, as overrides are: `global.backdrop`, and `[core]/[core].backdrop`, `[core]/[content folder].backdrop` and `[core]/[game].backdrop`. Without content, only the global preset applies. Only the `Backdrops` directory is kept in the main configuration.

## Making backdrops

Any PNG, JPEG, WebP, BMP or TGA image works. For a 16:9 display, a 1920x1080 image with its artwork in the outer 240 pixels on each side stays visible around a 4:3 game. For a game that leaves wider bars, such as an 8:7 SNES game, more of the image shows.
