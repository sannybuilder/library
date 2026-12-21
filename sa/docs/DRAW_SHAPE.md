This command draws a 2D shape (a polygon of 1..20 vertices) on top of the game frame. Up to `100` shapes are queued per frame.

| parameter          | meaning                                                                                                                                                                                 |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| type               | `RwPrimitiveType`: 1 - line list, 2 - polyline, 3 - triangle list, 4 - triangle strip, 5 - triangle fan                                                                                 |
| texture            | address of a texture returned by FIND_TEXTURE_IN_TXD_WITH_NAME, FIND_TEXTURE_IN_TXD_WITH_ID or one of the LOAD_TEXTURE commands; `0` draws the shape without a texture                  |
| numVerts           | number of vertices to draw, `1..20` (the plugin's shape buffer holds 20 vertices for any `pVerts`)                                                                            |
| pVerts             | address of the vertex array (`RwD3D9Vertex` records of 28 bytes each: x, y, z, rhw, color, u, v), or `1` for the plugin's own 20-vertex buffer                                          |
| vertexAlpha        | `1` enables the vertex alpha channel, `0` disables it                                                                                                                                   |
| srcBlend, dstBlend | `RwBlendFunction`: 1 - zero, 2 - one, 3 - srcColor, 4 - invSrcColor, 5 - srcAlpha, 6 - invSrcAlpha, 7 - destAlpha, 8 - invDestAlpha, 9 - destColor, 10 - invDestColor, 11 - srcAlphaSat |
| priority           | ignored by the plugin                                                                                                                                                                   |

Vertex coordinates are in the 640x448 virtual screen space.

The command returns false when the queue is full, `pVerts` is `0`, `numVerts` is `0` or negative, or `numVerts` exceeds `20` (for any `pVerts`).

SETUP_SHAPE_VERTEX fills the array vertex by vertex.

`1` is a single vertex buffer the plugin keeps for itself, 20 vertices of 28 bytes. SETUP_SHAPE_VERTEX, DRAW_SHAPE and ROTATE_SHAPE_VERTICES all work on that one buffer, and another script using `1` overwrites it, so treat it as scratch space for building and drawing one shape at a time.
