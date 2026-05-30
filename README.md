# Relationshapez: Aperiodic Tessellations

This project provides a single-file interactive explorer for placing aperiodic tiles.

Remote version:

https://relationshapez.github.io/aperiodic_tiles/

## Files

- `index.html` — the interactive HTML tool.
- `README.md` — this documentation file.

## How to Use

1. Open `index.html` in a browser.
2. Use the **Tiles** menu to choose a tile set:
   - Ammann
   - Penrose
   - Spectre
3. In **Place Tile** mode, drag a tile from the **Choose** row onto the canvas.
4. Drag an already-placed tile to move it.
5. Tap or click anywhere inside an already-placed tile to rotate that tile by the rotation increment for the current set.
6. Use **Undo** to remove the last placement, move, or rotation.
7. Use **Reset** to clear the canvas.
8. Switch to **Pan/Zoom** mode to drag the view or zoom with a mouse wheel or trackpad.
9. Use **Hide markings** to hide Ammann bars and edge markings. When markings are hidden, the red conflict highlighting checks only the geometry of the tiles.

## Matching and Highlighting

The explorer allows free placement. It does not force valid tilings. Instead, it highlights unmatched or invalid boundary portions in red.

Each straight side of a tile is checked independently. If only part of a side is shared with another tile, only the non-shared part of that side is highlighted red. If a side is completely and exactly shared by another tile side, that side is left unhighlighted. Shared vertices by themselves do not count as conflicts.

When markings are visible, the tool also checks whether visible Ammann-bar contacts continue across a shared edge. A marking is considered valid if the visible bar geometry is incident from both sides of the shared boundary. This means a bar that intentionally extends outside its source tile, such as a Penrose dart or Ammann marking, can provide the continuation across the neighboring edge by itself. If a marking contact reaches the shared edge but does not continue through or connect to a marking from the other side, that shared portion is highlighted red on both tiles.

When markings are hidden, red highlighting ignores marking mismatches and checks only geometric edge coverage, crossings, and interior overlap conflicts.

## Penrose Ammann-Bar Point Construction

The Penrose tile outlines in this tool keep the same geometry as the supplied Penrose kite/dart reference HTML: short edges have length **1**, long edges have length **φ**, the kite has angles **72°, 72°, 144°, 72°**, and the dart has angles **36°, 216°, 36°, 72°**.

Using that geometry, the Ammann-bar guide points are defined as follows.

### Kite

Let the two short edges meet at the top vertex, and let the two long edges meet at the bottom vertex.

- **Point A** lies on one short edge, at distance **1/4** from the top vertex.
- **Point B** is the mirror image of A on the other short edge, also at distance **1/4** from the top vertex.
- **Point C** lies on one long edge, at distance **(φ − 1)/2** from the bottom vertex.
- **Point D** is the mirror image of C on the other long edge, also at distance **(φ − 1)/2** from the bottom vertex.

The kite Ammann bars connect:

- **C–D**
- **A–D**
- **B–C**

### Dart

Let the two short edges meet at the top (concave) vertex, and let the two long edges meet at the bottom vertex.

- **Point A** lies on one short edge, at distance **3/4** from the top vertex.
- **Point B** is the mirror image of A on the other short edge, also at distance **3/4** from the top vertex.
- **Point C** lies on one long edge, at distance **φ − (φ − 1)/2** from the bottom vertex.
- **Point D** is the mirror image of C on the other long edge, also at distance **φ − (φ − 1)/2** from the bottom vertex.

The dart Ammann bars connect:

- **A–C**
- **B–D**
- **C–D**

These point definitions were added because the placement of Ammann bars for Penrose tiles was not documented clearly in the online references used for this project.

## Spectre Tile

This version of the Spectre tile (with equal straight edges) can tile the plane periodically if reflections are allowed. Add curves to the edges will prevent this and make it strictly aperiodic. In this tool we didn't use the curved edge version because this version is easier for students to visualize and work with (and this tool does not allow reflection).

## License

Copyright (c) 2026 Alan Miller.

This project is released under the **MIT License**.

See the [`LICENSE`](LICENSE) file for the full license text.
