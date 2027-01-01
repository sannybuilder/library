This command sets the rotation of a matrix from a quaternion (16 bytes: x, y, z and the real part), or from `1`..`10` for one of the plugin's own quaternions.

The plugin keeps ten quaternions of its own, chosen with `1`..`10`, so nothing has to be allocated. They are shared: every command given `1` works on the same quaternion, and another script using `1` overwrites it. Treat them as scratch space for one sequence of commands, not as storage that stays put; any other value is used as a plain memory address.

Only the rotation is written; the position of the matrix stays where it was.

This and SET_QUAT_FROM_MATRIX are a pair: read a rotation out of a matrix, change it (ROTATE_QUAT_ON_AXIS, MULTIPLY_QUATS), write it back here.
