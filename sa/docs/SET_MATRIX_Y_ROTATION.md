This command rebuilds the rotation of a matrix as a rotation about the Y axis by an angle in **degrees**.

Any rotation the matrix already had is thrown away; only the position survives. If you want to add a turn to a matrix and keep the rotation it already had, use ROTATE_MATRIX_ON_AXIS.

There is no command that reads back the rotation you set here. GET_MATRIX_X_ANGLE, GET_MATRIX_Y_ANGLE and GET_MATRIX_Z_ANGLE measure roll, pitch and heading instead.
