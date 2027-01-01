This command returns the position of a matrix as three floats: X, Y and Z, in that order.

It reads only the three position floats of the 64-byte `RwMatrix`; the rotation vectors, flags and everything else in the buffer are ignored, and the matrix is not changed.

A matrix is 64 bytes, or `1`..`10` for one of the plugin's own matrices. The plugin keeps ten matrices of its own, chosen with `1`..`10`, so nothing has to be allocated. They belong to the plugin, not to your script: every command that is given `1` works on the same matrix, and another script using `1` overwrites it. Treat them as scratch space for one sequence of commands, not as storage that stays put; any other value is used as a plain memory address.

Use SET_MATRIX_POSITION to write the position back.
