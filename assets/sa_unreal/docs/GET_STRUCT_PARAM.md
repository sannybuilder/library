This command reads a 4-byte value from a struct by element index: the dword at `address + index * 4`.

`index` is zero-based and measured in 4-byte elements, unlike the byte offset used by `GET_STRUCT_FIELD`. The result is written as an integer variable (little-endian). Neither the address nor the index is bounds-checked. Use `SET_STRUCT_PARAM` to write an element.
