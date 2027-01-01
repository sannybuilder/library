This command returns the index of the texture dictionary (TXD) that a model uses, the same index FIND_TEXTURE_IN_TXD_WITH_ID expects.

The model id has to be a valid one (`0`..`19999`). The command looks the id up in the game's model table before doing any check, so an out-of-range id reads out of bounds instead of returning an error.

The command returns false when that table slot is empty (a valid but unused id); the output is then `-1`.
