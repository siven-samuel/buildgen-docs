---
title: BuildGen documentation
---

# BuildGen – Procedural Building & City Generator

BuildGen builds complete buildings and streets inside the Unreal Editor. You block out a building from simple shapes – or let the randomizer do it – pick a style, and the generator adds walls, windows, doors, roofs, stairs, railings, pipes, lights and wear. Buildings can then be placed along streets, spread with a PCG graph, baked into plain actors or streamed as an endless city in your game.

![BuildGen panel next to the Unreal viewport](img/panel_20.jpg)

**[▶ Try it in your browser](https://siven-samuel.github.io/buildgen-demo/)** – the real panel and the real generator, compiled to WebAssembly. Nothing to install; best on a computer with a wide screen.

You can also add your own styles. The plugin includes a **skill for AI agents** (Claude Code, Codex and others) that guides them through creating a new style: [Create a style with an AI agent](ai-agent-styles.md).

## Contents

1. [Installation and first steps](getting-started.md)
2. [Building editor](building-editor.md) – shapes, openings, keys
3. [Look settings](look.md) – styles, windows, plates, wear, decorations
4. [Randomizer and seed](randomizer.md)
5. [Streets, blocks, Generate City and Bake](streets.md)
6. [PCG node "BuildGen Buildings"](pcg-node.md)
7. [Runtime city](runtime-city.md)
8. [Custom styles](custom-styles.md)
9. [Create a style with an AI agent](ai-agent-styles.md)
10. [Console commands, files and troubleshooting](reference.md)

## Styles

Nine styles are included: four Sci-Fi styles (**Retro Sci-Fi, Hard Sci-Fi, Dark Sci-Fi, Scrap**) and five historic ones (**Medieval, Victorian, Roman, Western, Egyptian**). One sample building per style ships with the plugin.

![The nine sample buildings](img/samples_all.jpg)

## Requirements

- Unreal Engine 5.9, Windows (Win64)
- Engine plugins **PCG**, **Procedural Mesh Component** and **Geometry Processing** (enabled automatically with BuildGen)
- Built for **Lumen** / dynamic lighting. The meshes have no lightmap UVs.

## Support

Questions, bug reports and ideas: **[Discord](https://discord.gg/BcUMpfZHD)**
