This command moves a matrix to a new position without changing its rotation.

The position is the fourth and last vector of the 64-byte `RwMatrix`: after `right`, `up` and `at` (each followed by a flags word), the layout ends with `posX, posY, posZ, posFlags`. The command writes the three position floats in place; the rotation vectors and all flags are left untouched.

It writes the raw matrix fields only. If the matrix belongs to a game entity, the game may overwrite or not observe the change until the entity updates its matrix; the command does not mark or recalculate anything.

A matrix is 64 bytes, or `1`..`10` for one of the plugin's own matrices. The plugin keeps ten matrices of its own, chosen with `1`..`10`, so nothing has to be allocated. They belong to the plugin, not to your script: every command that is given `1` works on the same matrix, and another script using `1` overwrites it. Treat them as scratch space for one sequence of commands, not as storage that stays put; any other value is used as a plain memory address.

Use GET_MATRIX_POSITION to read the position back.
