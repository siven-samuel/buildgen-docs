---
title: PCG node "BuildGen Buildings"
---

[← Contents](index.md)

# PCG node "BuildGen Buildings"

Add the node **BuildGen Buildings** (category *Spawner*) to any PCG graph. Every input point becomes a **lot**: the node picks a saved building that fits into the point's bounds and places a copy of it there. The points are passed on unchanged, so you can keep using them in the graph.

## Settings

| Setting | Default | Meaning |
|---|---|---|
| **Buildings** | empty | saved buildings (by id or name) to choose from; empty = all saved buildings |
| **Fit To Bounds** | on | only use a building whose footprint fits inside the point bounds (it may be rotated by 90°); off = any building, bounds ignored |
| **Random Mirror** | on | randomly mirror buildings for cheap variation |
| **Avoid Overlap** | on | skip a point when its building would overlap another copy |
| **Margin** | 0 cm | free space kept around each building |

All settings can be overridden from the graph. The seed is the node's seed combined with the point's seed, so the result is repeatable.

## Typical graph

`Surface Sampler` or a grid of points → **Bounds Modifier** (set the lot size, e.g. 20 × 20 m) → **BuildGen Buildings**

Points smaller than 3 m (e.g. from a Surface Sampler) do not limit the lot size.

## Notes

- Buildings are placed in the editor world. In game / PIE the node only passes the points through.
- The placed buildings are normal [street copies](streets.md) – you can edit, mirror or bake them. **Generate** on the PCG component replaces the previous copies of the node, **Cleanup** removes them.
- If nothing fits, the graph shows: *"No saved building fits the point bounds. Enlarge the bounds (Bounds Modifier) or turn off Fit To Bounds."*

Next: [Runtime city →](runtime-city.md)
