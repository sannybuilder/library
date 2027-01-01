This command reads a local variable of another script. `address` is the script structure (from GET_SCRIPT_STRUCT_NAMED, GET_THIS_SCRIPT_STRUCT or a script-launching command) and `varIndex` is the local variable slot.

San Andreas script owns 32 locals (`0`..`31`). Neither the index nor the pointer is checked.
