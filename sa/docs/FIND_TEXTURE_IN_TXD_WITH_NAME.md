This command finds a texture by name in a loaded texture dictionary and returns its `RwTexture *` pointer, or `0` when not found. The search is case-insensitive (`"RADARDISC"` finds `radardisc`).

The dictionary is named by its name string (`LOAD_TXD` name, or an existing game dictionary). The command is a condition: true and a non-zero pointer when found, false and `0` when the dictionary is missing, has no rendered dictionary object, or does not contain the texture. The returned texture belongs to the dictionary; do not free it with `CLEAN_LOADED_TEXTURE`.
