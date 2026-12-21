This command interpolates the rotation of two matrices and writes the result into a third matrix.

The parameters are written with the destination first: `interpolate_matrix result fromMatrix toMatrix t`.

The plugin keeps ten matrices of its own, chosen with `1`..`10`, so nothing has to be allocated. They belong to the plugin, not to your script: every command that is given `1` works on the same matrix, and another script using `1` overwrites it. Treat them as scratch space for one sequence of commands, not as storage that stays put; any other value is used as a plain memory address, and `0` means no matrix.

The command converts both source matrices to quaternions, walks the shortest arc between them with the factor `t` (0.0 gives the first matrix, 1.0 the second one, the same blend as QUAT_SLERP) and writes the interpolated rotation into `result`. The positions of the source matrices are ignored, and `result` keeps its own position unchanged; use GET_MATRIX_POSITION and SET_MATRIX_POSITION if `result` needs a particular position.
