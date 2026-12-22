---
title: Streets, blocks and Bake
---

[← Contents](index.md)

# Streets, blocks and Bake

The **Streets** tab turns saved buildings into a town. It has five sub-tabs: **Buildings**, **Roads**, **Blocks**, **Lights** and **City**. If you just want a whole town quickly, start with [Generate City](#city--generate-a-whole-city).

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

## City – generate a whole city

**Generate City** makes the buildings, lays the streets in a grid and fills the blocks in one go.

![A generated sci-fi city with its settings](img/city_scifi.jpg)

1. Open **Streets → City**.
2. Set the city:

   | Setting | What it does |
   |---|---|
   | **Buildings** | Exact number of buildings in the city (4–150) |
   | **Avg. height** | Average height of the buildings (6–80 m); single buildings are about 0.6–1.4× of it |
   | **Style** | The same list as in the [randomizer](randomizer.md): one style, *Sci-Fi mix* or *Historic mix*. Streets use the matching street style |
   | **Designs** | How many different buildings are generated (2–24); the rest of the city are copies of them, some mirrored |
   | **Trees** | Trees along the sidewalks (in street styles that have them) |

3. Click **Generate City**. Each design takes a few seconds, then the city appears at once and the camera moves to it.

Good to know:

- **Ctrl+Z** in the level takes the whole city back in one step.
- **Seed**: the number under the settings reproduces the city. Type it and press **Use** (with the same settings) to get the same city again.
- **Replace the previous generated city** is on by default. Turn it off to place another city next to what already stands in the level. Roads you draw and buildings you place yourself are never removed – if they stand in the way, the new city is laid next to them. A city with baked buildings is kept too.
- The result is made of normal roads and copies: move or delete buildings, change the roads, right-click a building to edit it, or use **Shuffle layout** in **Blocks** (it refills the blocks from the buildings ticked there, so tick only the `City …` ones first; the number of buildings can change).
- The designs are saved in the **Buildings** tab as `City …`. After trying several cities, **Remove unused city buildings** moves the ones that no longer stand in this level to `BuildGen/trash`. If you saved the level under another name, that copy of the city stays, but its buildings can no longer be edited.
- Sci-fi buildings are at least 9 m high (whole 4.5 m floors) and no building is higher than about 100 m. Historic styles have a natural height limit; with a high average the panel tells you the height it really reached.
- Many designs need more memory. On a PC with 16 GB RAM keep **Designs** around 12.

![A generated Roman town](img/city_roman.jpg)

## Lights

**Range** and **At once** (512 – 4096) control how many street and window lights are active around the camera.

## Bake

**Bake** turns the selected copies into plain actors named `BG_Building <name>` (Outliner folder `BuildGen/Baked`) made of instanced static meshes and point lights. A baked building:

- does not need the plugin's code at runtime – only its assets,
- works with Packed Level Actors and HLOD,
- can be undone with **Ctrl+Z**.

Next: [PCG node →](pcg-node.md)
