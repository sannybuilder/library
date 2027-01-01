This command returns the four values of a quaternion: `x`, `y`, `z` and the real (w) part. The first three scale the rotation axis, the fourth holds how far the rotation turns; INITIALISE_QUAT gives the exact formula.

The plugin keeps ten quaternions of its own, chosen with `1`..`10`, so nothing has to be allocated. They are shared: every command given `1` works on the same quaternion, and another script using `1` overwrites it. Treat them as scratch space for one sequence of commands, not as storage that stays put; any other value is used as a plain memory address.

To write the values back use INITIALISE_QUAT, which takes them in the same order.
