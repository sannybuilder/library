This command adds a point light using `CPointLights::AddLight`.

| parameter        | meaning                                                                                                                                                             |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| type             | `LightTypes`: 0 - default/point light, 1 - directional, 2 - dark/anti-light, 3 - only-fog-effect-always (legacy `LightTypes.Global`), 4 - only-fog-effect, 5 - smog |
| x, y, z          | world position of the light                                                                                                                                         |
| dirX, dirY, dirZ | direction of the light                                                                                                                                              |
| radius           | radius of the light                                                                                                                                                 |
| r, g, b          | color, `0..255` per channel                                                                                                                                         |
| affectEntity     | entity pointer the light is attached to (use GET_VEHICLE_POINTER / GET_PED_POINTER / GET_OBJECT_POINTER), `0` for a light that shines everywhere                    |

The light is used for the current frame only. Lighting of an entity is recalculated when it is rendered, so a light that has to be visible has to be added every frame.

The game silently drops a light whose position is farther than `radius + 15` from the camera and scales the color down between 75% and 100% of that distance, so a visible light has to be placed near the camera.
