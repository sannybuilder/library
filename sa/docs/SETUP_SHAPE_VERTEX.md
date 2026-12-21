This command writes one vertex of a 2D shape: position, RHW, color and texture coordinates.

| parameter  | meaning                                                                                                    |
| ---------- | ---------------------------------------------------------------------------------------------------------- |
| pVerts     | address of the `RwD3D9Vertex` array (28 bytes per vertex), or `1` to use the plugin's own 20-vertex buffer |
| vertex     | number of the vertex, **1-based**                                                                          |
| x, y, z    | screen position in the 640x448 virtual screen space                                                        |
| rhw        | `1/W`, used for perspective; leave it `1.0` for a flat 2D shape                                            |
| r, g, b, a | vertex color, 0..255                                                                                       |
| u, v       | texture coordinates, 0.0..1.0                                                                              |
| invertX    | mirrors the position against the screen width and flips `u`                                                |
| invertY    | mirrors the position against the screen height and flips `v`                                               |

`1` is a single vertex buffer the plugin keeps for itself, 20 vertices of 28 bytes. SETUP_SHAPE_VERTEX, DRAW_SHAPE and ROTATE_SHAPE_VERTICES all work on that one buffer, and another script using `1` overwrites it, so treat it as scratch space for building and drawing one shape at a time.

In practice:

1. Reserve `28 × number of vertices` bytes with ALLOCATE_MEMORY.
2. Write every vertex with this command, counting from 1.
3. Pass the same address to DRAW_SHAPE.

See the command's example for a complete script.

With `pVerts` set to `1` nothing has to be allocated: the plugin's 20-vertex buffer is used, and DRAW_SHAPE accepts `1` for it as well.

**Behavior up to v2.5.1**

`pVerts` and `vertex` together decide where the vertex is written. Builds up to v2.5.1 have the two cases swapped and swap the color channels:

| `pVerts`                         | `vertex` below 1                                                      | `vertex` 1..20                                              | `vertex` above 20                                           |
| -------------------------------- | --------------------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| `1`                              | invalid address, crash                                                | invalid address, crash                                      | invalid address, crash                                      |
| `0` or the address of your array | writes before the internal buffer, into the plugin's colpoint storage | writes the plugin's internal buffer, your array stays empty | writes past the internal buffer, memory corruption or crash |

The color goes in as `blue, green, red, alpha`, so red and blue are swapped. DRAW_SHAPE with `pVerts 1` reads from the invalid address as well.

**Behavior from v2.6.0**

| `pVerts`                  | `vertex` below 1 | `vertex` 1..20                      | `vertex` above 20                                         |
| ------------------------- | ---------------- | ----------------------------------- | --------------------------------------------------------- |
| `1`                       | nothing          | writes the plugin's internal buffer | nothing                                                   |
| the address of your array | nothing          | writes your array                   | writes your array, as far as the memory you reserved goes |
| `0`                       | nothing          | nothing                             | nothing                                                   |

The color goes in as `red, green, blue, alpha`.

The command returns false on invalid `pVerts` or `vertex`, so check the result before relying on that vertex.
