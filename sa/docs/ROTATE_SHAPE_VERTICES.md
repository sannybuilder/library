This command rotates a block of 2D shape vertices around a point by an angle in degrees, in place. The vertex positions are rotated; the texture coordinates, the color and the RHW (`1/W`, perspective) are left as they are.

`vertices` is the address of the vertex block, or `1` for the plugin's own 20-vertex buffer that SETUP_SHAPE_VERTEX and DRAW_SHAPE work with. `numVerts` is how many 28-byte vertices to rotate, starting at that address.

The command returns false, and rotates nothing, when `vertices` is `0`, when `numVerts` is `0` or negative, or when `numVerts` is more than `20` for the internal buffer. With your own block positive counts above `20` are accepted; the plugin does not know the buffer size, so make sure the memory really holds that many vertices.
