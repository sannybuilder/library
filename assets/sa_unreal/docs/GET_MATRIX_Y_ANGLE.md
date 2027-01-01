This command tells you how far a matrix is tilted up or down (pitched) in degrees. To read the other two angles use GET_MATRIX_X_ANGLE (roll) and GET_MATRIX_Z_ANGLE (heading).

A level matrix reads `270`, not `0`. Pitch it 30 degrees nose-up and it reads `300`, which is simply the pitch plus `270`. To get a plain "0 means level" number, subtract `270` and wrap the result into `0..360`.

There is no command that sets the angle. SET_MATRIX_X_ROTATION, SET_MATRIX_Y_ROTATION and SET_MATRIX_Z_ROTATION rebuild the whole rotation in degrees, and SET_MATRIX_ROTATION does the same in radians.
