This command returns `1` when the given bit is set in the atomic's visibility flags and `0` when it is not. An atomic is one drawable piece of a model; `CVisibilityPlugins` keeps one flags word per atomic. The game marks renderable atomics with bit `4`.

The result comes back as an output value, not as a condition: the command always continues, so compare the value yourself (`if flagState == 1 then ...`).

SET_OBJECT_ATOMIC_FLAG sets and clears the same bits: a set followed by a get of the same bit reports the value that was just written.
