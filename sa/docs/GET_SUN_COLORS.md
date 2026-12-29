This command returns the colors the game currently uses for the sun.

The six outputs are two RGB triples, each `0..255`:

| output                             | meaning                          |
| ---------------------------------- | -------------------------------- |
| `coreRed`, `coreGreen`, `coreBlue` | color of the sun's core          |
| `glowRed`, `glowGreen`, `glowBlue` | color of the sun's corona (glow) |

The values come from the current time-cycle colors, so they change with the time of day and weather.
