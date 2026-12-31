# Desktop speakers: notes for AI agents

An assembly of separate objects that follow one control object. The pieces come from other repositories. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Desktop speakers.json` | The recipe: every setting, part and position. **This is the master** |
| `Desktop speakers.blend` | The adjustable assembly, built from the recipe. Don't edit it by hand |
| `asset.json` | The version, its settings, and which other repositories it needs |

## What to rely on

- **Origin:** the **Desktop speakers** empty is halfway between the two, at the bottom of the feet. They face -Y, and the one with the knobs is at +X.
- **Pieces:** `Desktop speakers, <part>`, such as `Desktop speakers, left cabinet`, `Desktop speakers, right driver` and `Desktop speakers, volume knob`.
- **To animate it,** key **Cones moved**, **Volume** and **Tone** on the empty.
- **On top of something,** put its height in **Above the floor**, so that the cord reaches the floor.

## Known traps

- **The grille mesh is open on purpose,** so those pieces have `"open": true`.
- **Move both together.** The cables follow **Apart** and **Turned in**, but not a speaker that you move by hand.
- **Ready-made versions aren't stored here.** Build them with `--make`, and don't commit them.
- **Unused pieces are hidden, not deleted.** In `Desktop speakers.blend`, drivers set `hide_render` and `hide_viewport`.

## Change it

Edit `Desktop speakers.json`, then follow the shared guide. Check the smallest and largest sizes, with one driver and two, closest together and furthest apart.
