This command returns the length of a C string in bytes, excluding the terminating null (`strlen`).

The input may be a string literal, a string variable, or an integer variable holding a pointer to a C string buffer. Strings longer than 99 bytes are truncated by the 100-byte internal read buffer. An empty string returns `0`.
