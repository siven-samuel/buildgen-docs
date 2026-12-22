---
title: Installation and first steps
---

[← Contents](index.md)

# Installation and first steps

## Install

1. In the Epic Games Launcher (Fab library) install **BuildGen** to your Unreal Engine 5.9.
2. Open your project, go to **Edit → Plugins**, search for *BuildGen*, enable it and restart the editor.
   The required engine plugins (PCG, Procedural Mesh Component, Geometry Processing) are enabled with it.

The plugin works in an empty project. It keeps its data in a `BuildGen` folder next to your `.uproject` file and builds custom-size models in `/Game/BuildGen` – see [files](reference.md#files-in-your-project).

## Open the panel

Use any of these:

- **Window → BuildGen**
- the **Buildings** button on the level editor toolbar
- the console command `BuildGen.Open`

The panel docks like any other editor tab. Its left rail has the tabs **Build**, **Buildings**, **Library**, **Props**, **Streets**, the language button (**EN / SK**) and **Help**.

## Your first building in one minute

1. Open the **Buildings** tab and click **🎲 Random**, then **🎲 Generate**. A complete building appears in the panel and in the level.
2. Or click **+ New building**, go to **Build**, pick **Box** and click on the grid. Add more boxes on top or beside it, then a **Stairs** or a **Platform**.
3. In the right panel (**Properties**) open **Style** and choose a style. The building in the level changes right away.

Everything is saved automatically. Sizes are in metres, one grid square is 1 m and Z points up.

## Live preview and Rebuild

The strip at the bottom of the BuildGen tab has:

- **Live preview** – when on, the building in the level updates after every edit (only the changed parts are rebuilt).
- **Rebuild** – builds the whole open building again, writes its models to disk and saves the map. You do not need it after normal edits; use it after you turned Live preview off, or before exporting buildings for the [runtime city](runtime-city.md).
- **Reload** – reloads the panel.

The preview building lives in the Outliner folder `BuildGen/Bld`.

## Sample buildings

The nine sample buildings (one per style) are in the **Buildings** list. Tick **Samples only** to show just them. Open one and change it – your copy is saved in your project.

Next: [Building editor →](building-editor.md)
