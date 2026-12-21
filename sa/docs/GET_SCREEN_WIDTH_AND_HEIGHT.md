This command returns the screen resolution the game renders at, in pixels. It is the real back buffer size, not the 640x448 virtual screen space the 2D draw commands use.

The `type` argument selects the format of the result: `0` (`ParamTypes.Int`) returns whole numbers, `1` (`ParamTypes.Float`) returns the same values as floats.

Builds up to v2.5.1 ignore `type` and always return floats.
