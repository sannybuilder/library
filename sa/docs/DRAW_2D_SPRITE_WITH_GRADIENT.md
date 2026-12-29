This command draws a textured rectangle with a separate color for every corner. Up to `200` sprites are queued per frame.

The four colors are given in this order: bottom-left, bottom-right, top-left, top-right, RGBA with `0..255` components each.

With `cornerA` = `(cornerAX, cornerAY)` being the upper-left corner and `cornerB` = `(cornerBX, cornerBY)` the lower-right corner (as in DRAW_2D_SPRITE), the colors apply as:

| color              | corner                              |
| ------------------ | ----------------------------------- |
| 1st (red0..alpha0) | bottom-left `(cornerAX, cornerBY)`  |
| 2nd (red1..alpha1) | bottom-right `(cornerBX, cornerBY)` |
| 3rd (red2..alpha2) | top-left `(cornerAX, cornerAY)`     |
| 4th (red3..alpha3) | top-right `(cornerBX, cornerAY)`    |

The texture, the corner coordinates and the angle work the same way as in DRAW_2D_SPRITE: the position is in the 640x448 virtual screen space, the angle is in degrees and the sprite rotates around the center of the rectangle.

The command returns false when the frame already holds `200` sprites.
