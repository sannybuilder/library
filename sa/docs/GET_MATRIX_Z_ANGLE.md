This command tells you which way a matrix faces (heading) in degrees. To read the other two angles use GET_MATRIX_X_ANGLE (roll) and GET_MATRIX_Y_ANGLE (pitch).

A matrix facing north reads `270`, not `0`. Add `90` (and wrap into `0..360`) if you want a number that matches what the game calls a heading, like the one GET_CHAR_HEADING returns.

If both `right.x` and `right.y` are `0` (not a valid rotation), the heading is not meaningful (`atan2(0, 0)`).

There is no command that sets the angle. SET_MATRIX_X_ROTATION, SET_MATRIX_Y_ROTATION and SET_MATRIX_Z_ROTATION rebuild the whole rotation in degrees, and SET_MATRIX_ROTATION does the same in radians.
