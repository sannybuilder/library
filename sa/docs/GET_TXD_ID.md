This command returns the game TXD slot index of a named texture dictionary (`CTxdStore::FindTxdSlot`), or `-1` when no loaded dictionary has that name.

The name is the name used when the dictionary was loaded (`LOAD_TXD`, or a model dictionary already loaded by the game). The slot is the value accepted by `FIND_TEXTURE_IN_TXD_WITH_ID`. It is not the model's TXD index; use `GET_MODEL_TXD_ID` for that.
