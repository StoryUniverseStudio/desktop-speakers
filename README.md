# Desktop speakers

An adjustable pair of small computer speakers for Blender, with removable grilles, moving cones and knobs that turn.

![A black pair of speakers, and a silver pair without grilles, showing two drivers in each](images/preview.jpg)

- **A real pair:** the right one has the knobs, light and headphone socket
- **Grilles on or off,** with one or two drivers behind them
- **The cones move** and **the knobs turn,** and both can be animated
- **Adjustable:** size, how far apart, how far turned in, three colours, light and wear
- **Cables:** between the two, a sound lead with a headphone-style plug, and a power cord
- **Every piece is separate**
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds, built when you need them
- **CC0:** free for anything, with no credit needed

## Quick start

The parts and materials come from other repositories, so those folders have to sit beside this one. This gets everything, at the right versions:

```
git clone https://github.com/StoryUniverseStudio/asset-format
git clone https://github.com/StoryUniverseStudio/desktop-speakers
python3 asset-format/asset_tool.py fetch desktop-speakers
```

Then link or append the **Desktop speakers** collection from `Desktop speakers.blend`. It has no scripts inside.

Each speaker is 8.8 cm wide, 11 cm deep and 20.5 cm high (3.5 × 4.3 × 8.1 in). Move or turn the pair with the **Desktop speakers** empty, which is halfway between them on the table.

![The right speaker without its grille](images/front.jpg)

![The back, with its cables](images/back.jpg)

Made and tested in Blender 5.3. Older versions haven't been tested.

## Changing it

Open `Desktop speakers.blend`, select the **Desktop speakers** empty and change its custom properties:

| Setting | What it does | Range |
|---|---|---|
| Width, Depth, Height | The size of each speaker | 0.07 to 0.16 m, 0.08 to 0.20 m, 0.15 to 0.32 m |
| Apart | Between the middles of the two | 0.18 to 2 m |
| Turned in | Towards the person listening | 0 to 46° |
| Drivers | In each speaker. 2 adds a small one at the top | 1 or 2 |
| Grilles | On or off | 0 or 1 |
| Volume, Tone | Turns the knobs. 0 is upright | -138 to 138° |
| Cones moved | 1 is all the way out, and -1 is all the way in | -1 to 1 |
| Light | The power light | 0 or 1 |
| Colour | All of it | 0 black, 1 silver, 2 white |
| Wear | Scratches and rubbed edges | 0 to 1 |
| Cables | What lies on the table behind them | 0 none, 1 between the speakers, 2 with a sound lead |
| Power cord | Where the cord goes | 0 none, 1 on the floor, 2 to a socket |
| Above the floor | How high they stand, so that the cord can reach down | 0 to 1.6 m |
| Cord reach, Wall, Socket height | How far the cord goes, how far away the wall is, and how high the socket is | 0.25 to 1.5 m, 0.07 to 0.6 m, 0.2 to 1.2 m |

- **The cables need about 6 cm behind the speakers.** They lie straight between the two, so turn them off and use [Computer cable](https://github.com/StoryUniverseStudio/computer-cable) if something is in the way.
- **They make no sound.** They are only a model.

## Where the design comes from

We found no measurements of speakers sold in about 2005, so the size is an estimate. It's a little taller than later small models, such as the 163 × 74 × 83 mm [Creative SBS A50](https://www.mightyape.co.nz/product/creative-sbs-a50-2-0-usb-speakers/22958292) and the 110 × 90 × 88 mm [Logitech Z120](https://support.logi.com/hc/en-ca/articles/360023307614-Logitech-Stereo-Speakers-Z120-Technical-specifications). It isn't a copy of any maker's.

## What it's made from

| Part | Repository |
|---|---|
| Cabinets, grilles and knobs | [Speaker body](https://github.com/StoryUniverseStudio/speaker-body) |
| Drivers | [Speaker driver](https://github.com/StoryUniverseStudio/speaker-driver) |
| Cables | [Computer cable](https://github.com/StoryUniverseStudio/computer-cable) and [Power cord](https://github.com/StoryUniverseStudio/power-cord) |
| Plastic and rubber | [Plastic](https://github.com/StoryUniverseStudio/plastic) and [Foam rubber](https://github.com/StoryUniverseStudio/foam-rubber) |
| Grille mesh | [Perforated metal](https://github.com/StoryUniverseStudio/perforated-metal) |
| Cones | [Modern paper](https://github.com/StoryUniverseStudio/modern-paper) |
| Metal | [Powder coat](https://github.com/StoryUniverseStudio/powder-coat) and [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel) |
| Light | [LED display](https://github.com/StoryUniverseStudio/led-display) |

## Rebuilding it

You only need this if you change the design. Everything is described in one file, `Desktop speakers.json`, which lists its settings, its parts and where each piece goes. There are no scripts here. The shared compiler in [asset-format](https://github.com/StoryUniverseStudio/asset-format) builds the Blender files from it:

```
python3 asset-format/asset_tool.py fetch desktop-speakers --build
blender -b --factory-startup --python-exit-code 1 -P asset-format/compile.py -- "desktop-speakers/Desktop speakers.json" --make adjustable
```

## Ready-made versions

These are plain meshes that can't be adjusted, for finished scenes. They aren't stored here. Build one with `--make`, such as `--make "Desktop speakers:Standard"`, or leave out `--make` to build everything.

| Desktop speakers | What it is |
|---|---|
| Desktop speakers | Black, with grilles and one driver each |
| Desktop speakers silver | Silver and taller, with two drivers each |
| Desktop speakers without grilles | Black, with two drivers each |

How recipes work is explained in [RECIPES.md](https://github.com/StoryUniverseStudio/asset-format/blob/main/RECIPES.md).

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the recipe and the program that builds it, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.0:** first version
