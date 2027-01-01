This command loads a TXD texture dictionary from a file into the game's TXD store under a new name and registers it with the plugin's TXD manager (capacity 100 registered dictionaries).

The path is relative to the game directory, for example `MODELS\hud.txd`. The command is a condition: it is true when the file loads, and false when loading fails or the manager is full. If a dictionary with the same name is already registered, it returns true immediately without reading `path` again. Registered dictionaries stay loaded until the scripts are re-initialized.

Fetch the slot with `GET_TXD_ID`, then look up textures with `FIND_TEXTURE_IN_TXD_WITH_NAME` or `FIND_TEXTURE_IN_TXD_WITH_ID`.
