This command sets or clears one bit of the atomic's visibility flags (`state` true sets it, false clears it). The game marks renderable atomics with bit `4`, so clearing that bit hides the atomic while every other flag stays as it is.

The command goes through `CVisibilityPlugins::SetAtomicFlag` / `ClearAtomicFlag`, the same flags GET_OBJECT_ATOMIC_FLAG reads.

HIDE_OBJECT_ATOMIC is a different thing: it overwrites the atomic's whole object flag byte instead of one bit of this word.
