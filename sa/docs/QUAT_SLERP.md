This command blends two rotations smoothly: `t` from 0.0 to 1.0 walks along the shortest arc from the first quaternion to the second one (spherical linear interpolation, slerp).

The parameters are written with the destination first: `quat_slerp result fromQuat toQuat t`, where `t` goes from 0.0 (the first quaternion) to 1.0 (the second one).

The plugin keeps ten quaternions of its own, chosen with `1`..`10`, so nothing has to be allocated. They are shared: every command given `1` works on the same quaternion, and another script using `1` overwrites it. Treat them as scratch space for one sequence of commands, not as storage that stays put; any other value is used as a plain memory address.
