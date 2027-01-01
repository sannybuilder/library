This command shows or hides a single atomic of a clump by overwriting the atomic's object flag byte: a non-zero `hide` value hides it (the byte becomes `0`), and zero shows it (the byte becomes `4`, the bit the game calls `rpATOMICRENDER`).

That byte also carries other render flags, and the command replaces all of them. It is not a per-bit toggle; to change one bit of the visibility flags while keeping the rest, use SET_OBJECT_ATOMIC_FLAG.
