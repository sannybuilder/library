This command returns the screen resolution the game renders at, in pixels. It is the real back buffer size, not the 640x448 virtual screen space the 2D draw commands use.

The outputs are always written as floats. The `type` argument is accepted but ignored: both `0` (`ParamTypes.Int`) and `1` (`ParamTypes.Float`) produce float values, so read the results into float variables.
