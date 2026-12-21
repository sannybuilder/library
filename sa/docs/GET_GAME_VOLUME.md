This command returns the SFX and music (radio) volume from the game's audio settings.

The `type` argument selects the format of the result: `0` (`ParamTypes.Int`) returns whole numbers, `1` (`ParamTypes.Float`) returns the same values as floats.

Builds up to v2.5.1 ignore `type` and always return floats.
