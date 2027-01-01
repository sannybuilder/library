This command draws a spotlight cone from an origin to a target point, using the game's spotlight renderer. Up to `100` spotlights are drawn per frame.

| parameter           | meaning                                                                                  |
| ------------------- | ---------------------------------------------------------------------------------------- |
| fromX, fromY, fromZ | position of the light source                                                             |
| toX, toY, toZ       | position the cone points at                                                              |
| baseRadius          | radius of the cone at the source                                                         |
| targetRadius        | radius of the cone at the target                                                         |
| enableShadow        | `1` to let the cone cast shadows                                                         |
| shadowIntensity     | shadow strength, `0..255`; the game's own searchlights use `1`                           |
| flag1, flag2        | flags passed straight to the game's spotlight renderer, use `1` for the regular behavior |

The command returns false when the frame already holds `100` spotlights.
