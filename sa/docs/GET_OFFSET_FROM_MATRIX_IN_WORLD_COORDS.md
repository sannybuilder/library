This command transforms a point given in a matrix's local space into world coordinates: it rotates the offset by the matrix orientation and adds the matrix position.

The offset is passed as `x`, `y`, `z` (local units along the matrix's own axes). For a matrix with identity rotation at position `(10, 20, 30)`, the offset `(1, 2, 3)` returns `(11, 22, 33)`.

A matrix is 64 bytes, or `1`..`10` for one of the plugin's own matrices. The plugin keeps ten matrices of its own, chosen with `1`..`10`, so nothing has to be allocated. They belong to the plugin, not to your script: every command that is given `1` works on the same matrix, and another script using `1` overwrites it. Treat them as scratch space for one sequence of commands, not as storage that stays put; any other value is used as a plain memory address.

GET_COORDS_OFFSETS_RELATIVE_TO_MATRIX performs the opposite conversion.
