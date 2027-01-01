This command reads a 12-byte `CVector` and returns its three components as floats: X, Y and Z.

The vector is not changed.

Pass the address of a 12-byte block, or `1`..`10` for one of the plugin's own vectors. The plugin keeps ten vectors of its own, chosen with `1`..`10`, so nothing has to be allocated. They belong to the plugin, not to your script: every command that is given `1` works on the same vector, and another script using `1` overwrites it. Treat them as scratch space for one sequence of commands, not as storage that stays put; any other value is used as a plain memory address.

Use INITIALISE_VECTOR to write the components.
