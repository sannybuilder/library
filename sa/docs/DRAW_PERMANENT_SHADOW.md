This command draws a shadow that stays in the world for a given time, through `CShadows::AddPermanentShadow` instead of the per-frame queue of DRAW_TEMPORARY_SHADOW. The shadow is added once and removed by the game when `time` runs out.

| parameter     | meaning                                                                                                                                                                                                                 |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| type          | `ShadowTypes`: `1` is the regular dark shadow, `2` is the additive, lightening variant the game uses for headlights (`0` is the game's none type)                                                                       |
| x, y, z       | world position of the shadow                                                                                                                                                                                            |
| width, height | size of the shadow in world units                                                                                                                                                                                       |
| rotation      | rotation of the shadow rectangle in degrees                                                                                                                                                                             |
| distance      | draw distance of the shadow                                                                                                                                                                                             |
| texture       | `0` - explosion; `1..10` - the game's textures (1 car, 2 ped, 3 explosion, 4 heli, 5 headlights, 6 blood pool, 7 headlights 2, 8 bike, 9 RC baron, 10 lamp post); `11` and higher - the address of your own `RwTexture` |
| intensity     | `0..255`                                                                                                                                                                                                                |
| RGB           | shadow color, `0..255` per channel                                                                                                                                                                                      |
| time          | how long the shadow stays in the world, in milliseconds                                                                                                                                                                 |

Use DRAW_TEMPORARY_SHADOW for a shadow that has to follow something around every frame.
