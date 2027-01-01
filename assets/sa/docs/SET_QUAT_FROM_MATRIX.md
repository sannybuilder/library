This command converts the rotation of a matrix into a quaternion and writes it to the quaternion you pass (16 bytes, or `1`..`10` for one of the plugin's own).

The plugin keeps ten quaternions of its own, chosen with `1`..`10`, so nothing has to be allocated. They are shared: every command given `1` works on the same quaternion, and another script using `1` overwrites it. Treat them as scratch space for one sequence of commands, not as storage that stays put; any other value is used as a plain memory address.

Only the rotation is read; the position of the matrix is ignored. The result is written as x, y, z and the real part; GET_QUAT_ELEMENTS reads the four values back.

The matrix is not changed.
