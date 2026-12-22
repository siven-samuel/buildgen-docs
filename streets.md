---
title: Streets, blocks and Bake
---

[← Contents](index.md)

# Streets, blocks and Bake

The **Streets** tab turns saved buildings into a town. It has four sub-tabs: **Buildings**, **Roads**, **Blocks** and **Lights**.

## Buildings – place copies

Every saved building has a card with **Place**: click in the level to place a copy (**Esc** cancels). Copies are cheap – they share the building's models. **Update copies** refreshes them after you edited the building.

With a copy selected:

- **Mirror**, **Rotate by 90°**, **Align**, **Delete**
- Alt+drag = another copy, arrows = move 1 m, Delete = delete
- in the 3D view: **R** / **Shift+R** rotate, **F**, Shift+drag = height, Alt = fine move
- **Paving under the building**, **Cover the road**, **To surface**

### Editing a placed building

Right-click a copy in the level or use the lock bar: **Edit building** (all copies change), **Edit this copy only**, then **Done**.

## Roads

1. Click **Draw road** and click points in the level. Double-click or **Enter** ends the road, **Backspace** removes the last point, **Esc** finishes drawing. Clicking another road makes a junction.
2. Set **Asphalt** width (3–40 m), **Sidewalk** width (0–15 m), **Shape** (*Straight / Curved*), **Street style**, **Lamps** (with light and colour) and **Trees**.

Street pieces are split into grid chunks (`BG_Street_x_y`), which works with World Partition and HLOD.

## Blocks – fill with buildings

The area between roads becomes a block. In **Blocks** choose **Buildings to use**, the **Spacing** (0 / 2 / 5 / 10 m) and click **Fill block**. **Shuffle layout** tries another arrangement, **Clear** empties the block.

## Lights

**Range** and **At once** (512 – 4096) control how many street and window lights are active around the camera.

## Bake

**Bake** turns the selected copies into plain actors named `BG_Building <name>` (Outliner folder `BuildGen/Baked`) made of instanced static meshes and point lights. A baked building:

- does not need the plugin's code at runtime – only its assets,
- works with Packed Level Actors and HLOD,
- can be undone with **Ctrl+Z**.

Next: [PCG node →](pcg-node.md)
