This command copies `size` bytes from `source` to `destination`. It is a plain `memcpy` of raw memory.

`source` and `destination` are memory addresses (for example blocks from ALLOCATE_MEMORY), not values. The command does not validate either address or the size: both blocks must be valid for `size` bytes, or the game will crash. The two blocks must not overlap; copy through a temporary buffer when they do. `size` is read as an unsigned value, so a negative number becomes a very large length.

There is no return value and the source block is left unchanged.
