This command finds the two intersection points of two circles in 2D. It is a condition: it is true when the circles intersect or touch, and false when they do not meet.

Each circle is given by its center `x`, `y` and radius `r`. The four outputs are the two intersection points, `p1X, p1Y` and `p2X, p2Y`, as floats. They lie on either side of the line between the two centers; for tangent circles (where the circles only touch at one point) both returned points are the same.

When the circles do not meet, the condition is false and all four outputs are set to `0.0`. The circles do not meet when the distance between the centers is greater than `r1 + r2`, or smaller than `|r1 - r2|` (one circle is completely inside the other without touching).

Coincident circles (same center and radius) have no two distinct intersection points, and negative radii are not meaningful; in both cases the command returns false and sets all four outputs to `0.0`, as it does for concentric circles of different radii.

The command has no memory side effects and does not use the game world.
