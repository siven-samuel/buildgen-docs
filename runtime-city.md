---
title: Runtime city
---

[← Contents](index.md)

# Runtime city

The actor **BuildGen Runtime City** builds an endless city around the player **in a packaged game**. It uses building templates exported from your saved buildings and needs no editor at runtime.

## 1. Export templates

1. Open each building you want in the city and press **Rebuild**, so all of its models are saved to disk.
2. Run the console command:

```
BuildGen.ExportRuntime            (all saved street buildings)
BuildGen.ExportRuntime id1 id2    (only these)
```

Templates are saved as data assets `/Game/BuildGenRuntime/BT_<id>`. Parts whose model exists only in memory are skipped and reported – press Rebuild and export again.

## 2. Place the city actor

Drag **BuildGen Runtime City** into the level and fill **Buildings** with the templates (or click **Use All Saved Buildings**).

| Setting | Default | Meaning |
|---|---|---|
| **Seed** | 1 | the same seed always builds the same city; returning to a place gives the same blocks |
| **Block Size** | 8000 cm | block pitch including the road |
| **Road Width** | 1000 cm | asphalt width |
| **Sidewalk Width** | 350 cm | sidewalk width |
| **Building Gap** | 150 cm | gap between buildings (plus a random 0–2 m) |
| **Empty Lot Chance** | 0.05 | share of empty lots |
| **Lights** | on | street and window lights from a shared light pool |
| **Chunk Blocks** | 2 | blocks per streaming chunk (1–8) |
| **Near Radius** | 1 | chunks around the player with full detail and collision |
| **Far Radius** | 3 | chunks with large parts only, no collision |
| **Far Min Part Size** | 400 cm | smallest part shown in far chunks |
| **Budget Ms** | 3 | time per frame for building, switching and removing chunks |
| **Preview In Editor** | on | builds around the viewport camera in the editor |
| **Road / Sidewalk Material** | empty | empty = the plugin's default materials |

Buildings face the street around each block and are randomly mirrored. Chunks outside *Far Radius* are removed, so memory stays flat while the player moves.

Next: [Custom styles →](custom-styles.md)
