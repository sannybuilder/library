This command scales a 12-byte `CVector` in place so that its length becomes `1.0`, keeping its direction.

The vector is divided by its length; a zero-length vector is left unchanged `(0.0, 0.0, 0.0)`.

Pass the address of a 12-byte block, or `1`..`10` for one of the plugin's own vectors. The plugin keeps ten vectors of its own, chosen with `1`..`10`, so nothing has to be allocated. They belong to the plugin, not to your script: every command that is given `1` works on the same vector, and another script using `1` overwrites it. Treat them as scratch space for one sequence of commands, not as storage that stays put; any other value is used as a plain memory address.
