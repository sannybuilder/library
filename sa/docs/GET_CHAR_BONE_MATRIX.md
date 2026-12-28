This command returns the matrix of a character's bone in the pose the current animation frame puts it in: where that bone sits and which way it points right now.

The bone is a `PedBone` value. When the model has no skinned hierarchy the command falls back to the character's entity matrix instead of failing, so the result is never empty as long as the character has a rendered object.

The matrix belongs to the game and is rebuilt every frame: read the values (GET_MATRIX_POSITION, GET_MATRIX_X_ANGLE...) or copy it with COPY_MATRIX in the same frame instead of keeping the handle for later.

The command returns false only when the character has no rendered object.
