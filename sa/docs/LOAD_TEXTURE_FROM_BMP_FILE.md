This command loads a BMP image from the game directory as a RenderWare texture.

The `mask` argument is a second BMP whose brightness becomes the alpha channel of the image; pass an empty string (`""`) to load the image without transparency. If a non-empty mask path cannot be read, the mask step is skipped and the image still loads (the command succeeds).

The plugin keeps the loaded textures in its own list of `500` slots. Each call creates a new texture even for the same file, so keep the returned handle and free it with CLEAN_LOADED_TEXTURE when it is no longer needed; all textures are also released when the game re-initialises the scripts.

The command is a condition and it is false when the file cannot be read or the texture list is full.
