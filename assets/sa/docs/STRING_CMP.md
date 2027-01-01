This command compares two C strings with `strcmp` and writes an integer comparison result: `0` when equal, negative when the first is lexicographically smaller, positive when it is greater.

The comparison is byte-wise and case-sensitive. Inputs may be string literals, string variables, or integer variables holding pointers to null-terminated buffers; strings are read into 100-byte internal buffers. The command is also a condition: it is true only when the strings are equal. Test `result` for ordering and the condition result for equality.
