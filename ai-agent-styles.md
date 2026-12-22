---
title: Create a style with an AI agent
---

[← Contents](index.md)

# Create a style with an AI agent

BuildGen ships with a **skill for AI coding agents**: written instructions that lead an agent such as Claude Code or Codex through creating a new building style – from your idea or reference image, through models and materials, to a checked style in the panel. No C++ is needed, a style is only data and assets.

**The skill:** `BuildGen/Resources/Skills/buildgen-new-style/SKILL.md` in the plugin folder, or [download it here (ZIP)](files/buildgen-new-style.zip).

## What you need

- a project with BuildGen that was opened at least once (the first start creates `<Project>/BuildGen/`)
- an AI agent that can read and write files in your project folder
- for new models: a modelling tool the agent can use, for example Blender. A style that changes only materials or the settings of a historic style needs none.

## Start

**Claude Code**

1. Copy the folder `buildgen-new-style` into `<Project>/.claude/skills/`.
2. Start Claude Code in the project folder and write, for example:

```
/buildgen-new-style A steampunk style: brass pipes, dark riveted iron, warm lamps. Reference: ref/steampunk.png
```

**Codex and other agents**

Start the agent in the project folder and tell it:

```
Read <path to the plugin>/Resources/Skills/buildgen-new-style/SKILL.md and follow it.
I want a steampunk style: brass pipes, dark riveted iron, warm lamps.
```

## What the agent does

1. **Picks a route.** Sci-Fi and industrial looks are built on one of the four Sci-Fi styles. Historic looks start as a variant of Medieval, Victorian, Roman, Western or Egyptian.
2. **Shows you the plan** – materials, colours and the list of pieces to replace. Correct it here, before anything is modelled.
3. **Writes `style.json`** and tries the materials first.
4. **Models the pieces** by the [style contract](custom-styles.md#the-style-contract): size, origin, triangle budget, material slots.
5. **Imports and checks** with `BuildGen.ImportStyle` and fixes what the checker reports.
6. **Builds the test buildings** with `BuildGen.TestStyle`, looks at the pictures and repeats until they match the plan.

The agent works in your project only: `BuildGen/Generator/styles/<key>/` and `/Game/BuildGen/Styles/<key>/`.

## Console commands

Steps 5 and 6 run in the Unreal Editor. If your agent can control the editor (for example through an Unreal MCP server), it runs them itself. If not, it gives you the commands; type them into the **Cmd** box at the bottom of the editor and tell the agent when they are done. The results are files the agent can read.

| Command | Result |
|---|---|
| `BuildGen.ImportStyle <key>` | imported models, `check.txt` and `check.json` in the style folder |
| `BuildGen.CheckStyle <key>` | the same check without importing |
| `BuildGen.Reload` | the style appears in the panel |
| `BuildGen.TestStyle <key> 1,3` | test buildings 1 and 3 with pictures in `styles/<key>/test/` |

## Tips

- One clear reference image works better than a long description.
- Start small: materials, then pipes and railings, then the rest. Pieces you do not replace come from the base style.
- Windows, doors, plates and roofs of a Sci-Fi style change only through materials.
- **Grey parts** in the test pictures mean a material slot without a material. Ask the agent to cover every slot of its models.
- Look at the test pictures yourself before you call the style finished. The checker measures sizes, not beauty.

Next: [Custom styles – file format and contract →](custom-styles.md)
