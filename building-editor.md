---
title: Building editor
---

[← Contents](index.md)

# Building editor

A building is a set of simple **parts** (shapes). The generator turns every part into finished architecture in the chosen style.

## Shapes (Build tab)

| Tool | What it makes |
|---|---|
| **Select** | select and move parts |
| **Box** | a solid block – the main building mass, with pitched or flat roof |
| **Triangle** | a wedge – standing, *lying – slope on top* or *lying – soffit* |
| **Hollow box** | a block with an inside – open entrances, garage doors, interior rooms |
| **Cylinder** | a round tower – standing or lying along X / Y |
| **Dome** | a domed roof or a dome building |
| **Stairs** | outdoor stairs between floors and roofs |
| **Platform** | a balcony or terrace with supports and railing |
| **Pool** | a shallow water pool |

Pick a shape and click the grid, the top of a part or its side. **Esc** returns to Select. Some tools are greyed out when the current style does not support them.

Limits: length and width 1–80 m (1 m steps), height 0.5–80 m (0.5 m steps).

## Selected part

When a part is selected, the right panel shows:

- **Dimensions** – Length X, Width Y, Height Z
- **Shape and railing** – e.g. roof *Pitched / Flat*, roof surface *Grey / Grass and trees*, edges *Rounded / Straight*, **Top bevel** / **Bottom bevel** (all around or along one axis, with depth, height and angle), platform supports and railing (*None / Bars / Solid*)
- **Windows and doors** – openings you add by hand: *Window, Round window, Door, Poster, Hologram, Graffiti, Wall without windows*; on a hollow box also *Open entrance, Garage door, Double door, Round door* and windows without glass. Each opening has a size and can be moved with the arrows.
- **Module look**, **Surface and tint**, **Accessories**
- actions **Rotate**, **Copy on top**, **To ground**, **To library**, **Delete**

A **Hollow box** has an *Interior editor* – rooms can be connected with passages and saved as a component.

## Library and Props

- **Library** – save a selected part or a group of parts (Shift+click) and reuse it in other buildings.
- **Props** – plants, crates, electronics and scrap placed **By hand** or **Auto** (on the ground beside the building and/or on floors, roofs and terraces). Import your own models with **Import models…**.

## Access check

The **Access** button shows whether every roof and floor can be reached by stairs or platforms. The randomizer reports the same check after each generated building.

## Keys and mouse

| Key | Action |
|---|---|
| Click / Shift+click | select / add to selection |
| Arrows | move the selected part 1 m (with nothing selected: fly the camera) |
| PgUp / PgDn | move up / down |
| R | rotate by 90° |
| C / V | copy on top / copy beside |
| D | drop to the ground |
| Del / Backspace | delete |
| Esc | clear selection, back to Select |
| Ctrl+Z / Ctrl+Y | undo / redo |
| Right mouse / middle mouse / wheel | orbit / pan / zoom |

Next: [Look settings →](look.md)
