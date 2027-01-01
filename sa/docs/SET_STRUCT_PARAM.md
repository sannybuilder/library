This command writes a 4-byte value into a struct by element index, which is byte offset `index * 4`.

`index` is zero-based and measured in 4-byte elements, unlike the byte offset used by `GET_STRUCT_FIELD` and `SET_STRUCT_FIELD`. Neither the address nor the index is bounds-checked. Use `GET_STRUCT_PARAM` to read the same element back.
