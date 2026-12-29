This command draws a shadow under an object for the current frame, through `CShadows::StoreShadowToBeRendered`. The shadow is queued for one frame only, so the command has to be called every frame.

| parameter     | meaning                                                                                                                                                                                                                 |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| type          | `ShadowTypes`: `1` is the regular dark shadow, `2` is the additive, lightening variant the game uses for headlights (`0` is the game's none type and does not set a shadow blend mode)                                  |
| x, y, z       | world position of the shadow                                                                                                                                                                                            |
| width, height | size of the shadow in world units                                                                                                                                                                                       |
| rotation      | rotation of the shadow rectangle in degrees                                                                                                                                                                             |
| distance      | draw distance of the shadow                                                                                                                                                                                             |
| texture       | `0` - explosion; `1..10` - the game's textures (1 car, 2 ped, 3 explosion, 4 heli, 5 headlights, 6 blood pool, 7 headlights 2, 8 bike, 9 RC baron, 10 lamp post); `11` and higher - the address of your own `RwTexture` |
| intensity     | `0..255`                                                                                                                                                                                                                |
| RGB           | shadow color, `0..255` per channel                                                                                                                                                                                      |
| shadowData    | address of a `CRealTimeShadow`, or `0`                                                                                                                                                                                  |

Use DRAW_PERMANENT_SHADOW for a shadow that expires by itself after a given time.
