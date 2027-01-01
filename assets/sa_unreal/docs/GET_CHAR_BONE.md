This command returns the bone data (`AnimBlendFrameData`) of a character. GET_BONE_OFFSET and GET_BONE_QUAT take this value as their input.

The bone can be given either as a `PedBone` value (1 - pelvis, 2 - spine, 3-4 - torso, 5-8 - neck and head, 21-26 - right arm, 31-36 - left arm, 41-44 - left leg, 51-54 - right leg) or as a frame name string (`"Head"`, `"Neck"`, `"Bip01 Spine1"`). The name is searched in the character's clump, so it has to exist in the model.

The command returns false when the character has no rendered object or the named bone is not found.

A bone *number* is used as an index into the character's frame array. The command does not check it against the frame count of the model, so a number above that count reads past the array; a bone name (or a known `PedBone` value) is the safe way in.
