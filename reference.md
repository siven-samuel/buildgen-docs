---
title: Console commands, files and troubleshooting
---

[← Contents](index.md)

# Console commands, files and troubleshooting

## Console commands

| Command | What it does |
|---|---|
| `BuildGen.Open` | opens the BuildGen panel |
| `BuildGen.Generate` | the same as the **Rebuild** button |
| `BuildGen.Reload` | reloads the panel |
| `BuildGen.ExportRuntime [ids]` | exports buildings as templates for the [runtime city](runtime-city.md) |
| `BuildGen.CheckStyle <key>` | checks a [custom style](custom-styles.md) against its contract |
| `BuildGen.ImportStyle <key>` | imports the models of a custom style |
| `BuildGen.TestStyle <key>` | builds test buildings of a style with screenshots |
| `BuildGen.Edges` | regenerates grass, moss, dust and pebbles along the verges |
| `BuildGen.Lods` | adds LOD1 (50 %) / LOD2 (20 %) to large generated meshes without Nanite |
| `BuildGen.Cleanup [1]` | lists unused custom-size models (`BuildGen/cleanup.log`); with `1` moves them to `BuildGen/trash` |
| `BuildGen.WorkMap` | opens a clean generator work map |

Other `BuildGen.*` commands are internal switches for debugging; leave them at their defaults.

## Files in your project

**Project folder `<Project>/BuildGen/`** (plain files, safe to put under version control):

- `buildings/<id>.json` – your buildings
- `templates/`, `thumbnails/` – street templates and their previews
- `library.json`, `elements.json` – library components and element settings
- `decals/`, `textures/`, `pictures/` – graffiti sets, your textures and poster / hologram images
- `Generator/` – generator data and styles, copied from the plugin on first start. Files you add (e.g. your own styles) are kept; files that come with the plugin are refreshed when the plugin updates, so do not edit those – make a custom style instead.
- `trash/` – deleted buildings and images (restore by moving them back)

**Content `/Game/BuildGen/`** – models built on demand for your buildings (custom sizes), saved on **Rebuild**. Only what you use is created.

**Outliner folders:** `BuildGen/Bld` (preview), `BuildGen/Streets` (streets and copies), `BuildGen/Baked` (baked buildings).

## Troubleshooting

**The panel is empty or white** – run `BuildGen.Reload`. If it stays empty, close the BuildGen tab and open it again with **Window → BuildGen**.

**The building in the level does not change** – check that **Live preview** is on, or press **Rebuild**.

**A runtime city or a packaged game misses parts** – open the building, press **Rebuild** (models that were only in memory are written to disk) and run `BuildGen.ExportRuntime` again.

**The PCG node places nothing** – the point bounds are too small for any saved building. Add a **Bounds Modifier** or turn off **Fit To Bounds**.

**Dark interiors / no baked lighting** – the plugin is made for Lumen; static lightmaps are not supported.

**Project grows** – run `BuildGen.Cleanup` to list custom-size models that no building uses, then `BuildGen.Cleanup 1` to move them to the trash.

## Panel language

The **EN / SK** button on the left rail switches the panel between English and Slovak. The choice is stored per project.

## Support

Ask on **[Discord](https://discord.gg/BcUMpfZHD)** – please include your engine version and, for errors, the lines starting with `LogBuildGen` from the Output Log.
