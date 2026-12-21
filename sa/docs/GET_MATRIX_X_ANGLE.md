This command tells you how far a matrix is tilted to one side (rolled) in degrees. To read the other two angles use GET_MATRIX_Y_ANGLE (pitch) and GET_MATRIX_Z_ANGLE (heading).

`0` means the matrix is level. A matrix that will not roll, such as a car or a character standing upright, always reports `0` here.

There is no command that sets the angle. SET_MATRIX_X_ROTATION, SET_MATRIX_Y_ROTATION and SET_MATRIX_Z_ROTATION rebuild the whole rotation in degrees, and SET_MATRIX_ROTATION does the same in radians.
