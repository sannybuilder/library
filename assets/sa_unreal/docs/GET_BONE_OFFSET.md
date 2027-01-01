This command returns a pointer to the offset vector (`RwV3d`, 12 bytes) stored in a character bone's `AnimBlendFrameData`.

The input is the value produced by `GET_CHAR_BONE`, not a character handle. The pointer is owned by the game's animation data and points into the bone structure; do not free or write to it. Read the three floats with `GET_VECTOR_ELEMENTS`. Repeated calls with the same bone return the same pointer. There is no null check on the bone value.
