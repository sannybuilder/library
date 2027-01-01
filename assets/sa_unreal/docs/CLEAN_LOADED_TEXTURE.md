This command frees a texture created by `LOAD_TEXTURE_FROM_BMP_FILE`, `LOAD_TEXTURE_FROM_PNG_FILE` or `LOAD_TEXTURE_FROM_DDS_FILE` and removes it from the plugin's texture list.

Pass the texture handle returned by the loader. Null (`0`) and pointers that are not in the plugin's list are ignored safely; calling it twice for the same handle is harmless because the first call clears the list slot. Do not pass game-owned textures (for example textures found in TXD dictionaries) and do not use the handle after it has been freed.
