This command loads a DDS texture from a file using `RwD3D9DDSTextureRead` and stores it in the plugin's texture list (500 slots).

Pass the full path including the `.dds` extension (for example `cleo\test.dds`): the implementation removes the last four characters before calling the DDS reader. The command is a condition: true and a non-zero `RwTexture *` on success; false and `0` when the file cannot be read or the list is full. Each call creates a new texture even for the same file; free it with `CLEAN_LOADED_TEXTURE` when done, and all textures are released when scripts re-initialize.
