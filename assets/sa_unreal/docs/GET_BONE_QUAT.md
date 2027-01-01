This command returns a pointer to the rotation quaternion of a bone frame. The quaternion belongs to the game's animation frame: read it with GET_QUAT_ELEMENTS, but do not write to it, or you change how the character animates. Copy it first (GET_NORMALISED_QUAT, or MULTIPLY_QUATS by the identity rotation `0.0 0.0 0.0 1.0`) if you need a version of your own to modify.

`boneData` is what GET_CHAR_BONE returns for the character and bone. The command returns `0` when that bone has no animation frame (the character is not loaded, or the bone does not exist).
