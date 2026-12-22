---
title: Custom styles
---

[← Contents](index.md)

# Custom styles

A style is a folder with a `style.json` file. A custom style is based on one of the built-in Sci-Fi styles and replaces some of its models and materials. The generator then builds buildings with your pieces.

> **Using an AI agent?** The plugin includes a skill that guides it through the whole job: [Create a style with an AI agent](ai-agent-styles.md).

Styles live in your project at `<Project>/BuildGen/Generator/styles/<key>/`.

## style.json

| Field | Meaning |
|---|---|
| `key` | folder name, lower case |
| `id` | unique number 10–999 (0, 2, 4, 5 are the built-in styles) |
| `name` | `{"en": "...", "sk": "..."}` – name shown in the panel |
| `base` | the built-in style it extends: `classic` (Retro Sci-Fi), `military` (Dark Sci-Fi), `navy` (Hard Sci-Fi), `scrap` |
| `assets` | piece name → your static mesh (a trailing `*` matches a prefix) |
| `slots` | material slot → your material instance |

## The style contract

Each base style has a **contract** (`styles/_contract/<base>.json`) that lists its pieces and the rules a replacement must follow:

- the same bounding box within max(2 cm, 5 %), the same pivot, 1 unit = 1 cm,
- at most twice the triangles of the original (minimum budget 1000),
- Nanite on or off like the original,
- the same material slot names.

## Workflow

A slot that has no material in your model and no entry in `slots` stays the engine's default grey. OBJ files never bring materials, so cover their slots in `slots`.

1. Create `styles/<key>/style.json`.
2. Put your models into `styles/<key>/models/<piece name>.fbx` (or `.obj`, `.glb`, `.gltf`). The piece names come from the contract.
3. Run `BuildGen.ImportStyle <key>` – models are imported to `/Game/BuildGen/Styles/<key>/`, `assets` is filled in and the style is checked.
4. Run `BuildGen.CheckStyle <key>` at any time – the result is in the log and in `styles/<key>/check.txt` (`check.json`).
5. `BuildGen.Reload` – the style appears in the **Style**, **Door** and **Accessories** lists.

`BuildGen.TestStyle <key>` builds a few test buildings with screenshots into `styles/<key>/test/`.

Next: [Create a style with an AI agent →](ai-agent-styles.md)
