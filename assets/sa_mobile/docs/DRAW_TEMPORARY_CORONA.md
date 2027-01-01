This command draws a corona (a glow sprite) in the world. Every call adds a corona for the current frame only, so the command has to be called every frame to keep the corona on the screen.

| parameter  | meaning                                                                                                                                                       |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| texture    | index of the game's corona texture                                                                                                                            |
| r, g, b, a | corona color, `0..255` per channel                                                                                                                            |
| onEntity   | entity pointer the corona is attached to (use GET_VEHICLE_POINTER / GET_PED_POINTER / GET_OBJECT_POINTER), `0` for a corona that floats at the given position |
| x, y, z    | world position                                                                                                                                                |
| size       | corona size in world units                                                                                                                                    |

Only a few indexes have their own picture: `0` normal, `1` star, `2` moon, `3` reflection, `4` headlight and `9` ring. Any other index from 0 to 9 draws the normal glow, and 10 or more is used as the address of your own texture (`RwTexture`).

The game skips a corona whose position is farther than its clip range (100 world units for this command) from the camera in the X/Y plane.
