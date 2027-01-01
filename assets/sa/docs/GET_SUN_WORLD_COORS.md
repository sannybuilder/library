This command returns the direction to the sun scaled by twice the game's far clip distance.

The three outputs are the `x`, `y` and `z` components of the scaled direction vector. The command is a condition: it returns true when the sun is above the horizon (`z > -0.1`).

The position is relative to the world origin, not to the camera; add the camera position if you need the point where the sun is drawn.
