This command draws a corona with the extended parameter set of `CCoronas::RegisterCorona`. The first ten parameters (texture, color, entity pointer, position, size) work the same way as in DRAW_TEMPORARY_CORONA; the rest control the fading and the flare:

| parameter        | meaning                                                                                                               |
| ---------------- | --------------------------------------------------------------------------------------------------------------------- |
| farClip          | distance at which the corona is no longer drawn                                                                       |
| nearClip         | how far the corona is pulled toward the camera before it is projected                                                 |
| flare            | flare type (`eCoronaFlareType`), `0` for no flare                                                                     |
| enableReflection | draw the reflection of the corona in the water                                                                        |
| checkObstacles   | hide the corona when it is occluded                                                                                   |
| flashWhileFading | if non-zero, a newly created corona starts fully faded in (initial fade intensity 255) instead of fading in from zero |
| fadeSpeed        | speed of the fading                                                                                                   |
| onlyFromBelow    | draw the corona only when it is seen from below                                                                       |

The texture index works like in DRAW_TEMPORARY_CORONA: 0 normal, 1 star, 2 moon, 3 reflection, 4 headlight, 9 ring, any other index from 0 to 9 draws the normal glow, 10 or more is your own loaded texture (`RwTexture`).

The game skips a corona whose position is farther than `farClip` from the camera in the X/Y plane.

Like DRAW_TEMPORARY_CORONA, the corona lives for one frame and has to be redrawn every frame.
