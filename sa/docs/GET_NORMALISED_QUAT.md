This command writes a copy of a quaternion scaled back to unit length into another quaternion. The source is read and left alone; the destination gets the normalized copy. 

Repeatedly chaining ROTATE_QUAT_ON_AXIS or MULTIPLY_QUATS accumulates floating-point drift from length 1, and a non-unit quaternion becomes a slightly scaled matrix in SET_MATRIX_ROTATION_FROM_QUAT. Use GET_NORMALISED_QUAT to normalize before writing it.

Both are 16 bytes, or `1`..`10` for the plugin's own quaternions.

The plugin keeps ten quaternions of its own, chosen with `1`..`10`, so nothing has to be allocated. They are shared: every command given `1` works on the same quaternion, and another script using `1` overwrites it. Treat them as scratch space for one sequence of commands, not as storage that stays put; any other value is used as a plain memory address.
