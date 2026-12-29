This command finds a texture by name in a texture dictionary identified by its TXD slot id and returns its `RwTexture *` pointer, or `0` when not found. The search is case-insensitive (`"RADARDISC"` finds `radardisc`).

The id is the slot returned by `GET_TXD_ID` or `GET_MODEL_TXD_ID`; an id of `-1` is rejected and returns false. The command is a condition: true and a non-zero pointer when the dictionary has the texture, false and `0` when the id is invalid, the dictionary is not loaded, or the texture is missing. 

 The returned texture belongs to the dictionary and must not be freed with `CLEAN_LOADED_TEXTURE`.
