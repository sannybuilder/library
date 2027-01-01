This command reads a value from a raw memory address at a byte offset (`address + offset`).

With an integer output variable, `size` bytes are copied into a zero-initialized 32-bit result, so sizes `1`, `2`, `3` and `4` produce the corresponding unsigned value with the upper bytes zero; `size` `0` leaves the result `0`. Sizes above 4 overflow the handler's local result and must not be used. With a string output variable, `size` is ignored and the null-terminated C string at `address + offset` is copied instead.

The command does not validate the address, offset or size. `SET_STRUCT_FIELD` is the write counterpart; `GET_STRUCT_PARAM` uses 4-byte element indices instead of byte offsets.
