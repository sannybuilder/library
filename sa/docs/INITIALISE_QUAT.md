This command writes four floats into a `CQuaternion` buffer: the X, Y and Z components of the imaginary part and the real (W) component.

For a rotation of `θ` degrees around the unit axis `(x, y, z)` the four components are `x·sin(θ/2)`, `y·sin(θ/2)`, `z·sin(θ/2)`, `cos(θ/2)`. `0.0 0.0 0.0 1.0` is the identity rotation, i.e. no rotation at all.

ROTATE_QUAT_ON_AXIS builds the same rotation from an axis and an angle, SET_QUAT_FROM_MATRIX takes it from a matrix, and GET_QUAT_ELEMENTS reads the four components back.

Pass the address of a 16-byte block or one of the plugin's own quaternions; the buffer is filled in place.

The plugin keeps ten quaternions of its own, chosen with `1`..`10`, so nothing has to be allocated. They are shared: every command given `1` works on the same quaternion, and another script using `1` overwrites it. Treat them as scratch space for one sequence of commands, not as storage that stays put; any other value is used as a plain memory address.
