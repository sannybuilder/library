This command draws a textured rectangle (a sprite) on the screen. Up to `200` sprites are queued per frame.

| parameter          | meaning                                                                                  |
| ------------------ | ---------------------------------------------------------------------------------------- |
| texture            | address of a texture returned by FIND_TEXTURE_IN_TXD or one of the LOAD_TEXTURE commands |
| cornerAX, cornerAY | upper-left corner in the 640x448 virtual screen space                                    |
| cornerBX, cornerBY | lower-right corner                                                                       |
| r, g, b, a         | tint color, `0..255` per channel                                                         |
| angle              | rotation angle in degrees, the sprite rotates around the center of the rectangle         |

The coordinates are given in the virtual 640x448 space and are scaled to the actual game resolution.

The command returns false when the frame already holds `200` sprites.
