This command writes all 16 values of a matrix at once: the three direction vectors (`right`, `up`, `at`), the position, and a flags word after each of the four.

The plugin keeps ten matrices of its own, chosen with `1`..`10`, so nothing has to be allocated. They belong to the plugin, not to your script: every command that is given `1` works on the same matrix, and another script using `1` overwrites it. Treat them as scratch space for one sequence of commands, not as storage that stays put; any other value is used as a plain memory address, and `0` means no matrix.

Pass `0` for the four flags. The plugin takes them as floats, so a non-zero value lands in the flags word as float bits, not as the number you passed.

The three direction vectors have to be length 1 and at right angles to each other, or the matrix will scale and skew whatever it is applied to. A level matrix that faces north is right `1 0 0` (it points east), up `0 0 1` (it points at the sky) and at `0 1 0` (it faces north).
