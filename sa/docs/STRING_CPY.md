This command copies a C string from the source into the destination buffer or string variable, including the terminating null.

If the destination is an integer variable holding a memory address (for example from `ALLOCATE_MEMORY`), the copy is capped at 100 bytes including the null; bytes after the copied string are left untouched. If the destination is a string variable, the game's string-variable write path is used. The source may be a literal, string variable, or pointer to a C string buffer. There is no return value or condition; a buffer that is too small overflows.
