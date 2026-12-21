This command converts a world-space point into coordinates relative to a matrix: where that point sits in the matrix's own local space.

It subtracts the matrix position from the point and then applies the inverse of the matrix rotation. For a matrix with identity rotation at position `(10, 20, 30)`, the point `(13, 25, 30)` returns `(3, 5, 0)`.

The point is passed as `x`, `y`, `z` followed by the matrix; the three results are floats written back into the same `x`, `y`, `z` variables.

The matrix is inverted with `RwMatrixInvert`. It has to be a valid invertible 64-byte `RwMatrix` (for example a normal position and orthonormal rotation matrix); a singular or badly formed matrix produces meaningless coordinates.

A matrix is 64 bytes, or `1`..`10` for one of the plugin's own matrices. The plugin keeps ten matrices of its own, chosen with `1`..`10`, so nothing has to be allocated. They belong to the plugin, not to your script: every command that is given `1` works on the same matrix, and another script using `1` overwrites it. Treat them as scratch space for one sequence of commands, not as storage that stays put; any other value is used as a plain memory address.

GET_OFFSET_FROM_MATRIX_IN_WORLD_COORDS performs the opposite conversion.
