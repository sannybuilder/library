This command appends the source string to a destination C string buffer (`strcat`).

The destination must be an integer variable holding the address of a writable, null-terminated buffer (for example memory from `ALLOCATE_MEMORY`). There is no buffer-size argument and no bounds check: the buffer must already have room for its old contents, the appended source, and the terminating null. The source may be a literal, string variable, or pointer to a C string buffer. The source is left unchanged; the destination buffer is modified.
