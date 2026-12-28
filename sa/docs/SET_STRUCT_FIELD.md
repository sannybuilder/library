This command writes a value into a structure at a byte offset.

`size` is the number of bytes copied; 1, 2 and 4 are the usual values for numbers. When the value is a string, `size` is ignored and the whole null-terminated string is copied to the address.

Use GET_STRUCT_FIELD to read the value back. SET_STRUCT_PARAM and GET_STRUCT_PARAM do the same thing for 4-byte values addressed by an element index instead of a byte offset.
