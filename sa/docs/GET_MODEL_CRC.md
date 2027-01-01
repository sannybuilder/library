This command returns the CRC32 key the game keeps for a model, the hash of its name that the IDE files and the model cache work with.

The model id has to be a valid one (`0`..`19999`). The command looks the id up in the game's model table before doing any check, so an out-of-range id reads out of bounds instead of returning an error.

The command returns false when that table slot is empty; the output is then `0`.
