This command writes a value into a local variable of another script. `address` is the script structure, the one GET_SCRIPT_STRUCT_NAMED, GET_THIS_SCRIPT_STRUCT and the script-launching commands hand out; `varIndex` is the local variable slot.

San Andreas script owns 32 locals (`0`..`31`). Neither the index nor the pointer is checked, so anything outside that range writes into the structure.

The value keeps its type: a float written here stays a float when the other script reads it back with GET_THREAD_VAR.
