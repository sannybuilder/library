This command loads a PNG image from a file as a RenderWare texture (`RtPNGImageRead`) and stores it in the plugin's texture list (500 slots).

The path is relative to the game directory. The command is a condition: true and a non-zero `RwTexture *` handle on success, false and `0` when the file cannot be read or the texture list is full. Each call creates a new texture even for the same file, so keep the returned handle and free it with `CLEAN_LOADED_TEXTURE` when done. All loaded textures are also released when scripts re-initialize.
