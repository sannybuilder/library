This command multiplies two matrices and stores the result in a third one: `result = A * B`. Read that as A with B applied on top of it: B's rotation and position end up expressed in A's space, which is how a part matrix sits on a car matrix or an object matrix on a bone.

The plugin keeps ten matrices of its own, chosen with `1`..`10`, so nothing has to be allocated. They belong to the plugin, not to your script: every command that is given `1` works on the same matrix, and another script using `1` overwrites it. Treat them as scratch space for one sequence of commands, not as storage that stays put; any other value is used as a plain memory address, and `0` means no matrix.

Write the result into a matrix that is neither of the two inputs; `A` and `B` are read while the result is being built.

The output variable is read as the destination: the handler takes the value already stored in it as an `RwMatrix *` (or a `1`..`10` slot) and multiplies into that matrix. Set the output variable to the destination matrix pointer/slot before the call; an uninitialized output variable is `0` and crashes.
