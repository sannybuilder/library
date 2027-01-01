This command points a matrix in the direction given by three angles, one for each axis, and leaves it where it is in the world.

The angles are in **radians**, not degrees: multiply a degree value by `0.0174533`. For example 90 degrees is `1.5708`.

The matrix is rebuilt from scratch, so any rotation it had before is gone. With all three angles `0` you do not get a matrix laid out like a game object's: the game keeps "up" along Z, while this puts it along Y. Do not expect `0/0/0` here to line up with a car or a character.

It is **not** the reverse of GET_MATRIX_X_ANGLE, GET_MATRIX_Y_ANGLE and GET_MATRIX_Z_ANGLE. These report roll, pitch and heading, and reading them back after this command gives different numbers:

| you set           | x_angle | y_angle | z_angle |
| ----------------- | ------- | ------- | ------- |
| 0 / 0 / 0         | 0       | 0       | 270     |
| X = 30°           | 0       | 330     | 270     |
| Y = 20°           | 20      | 0       | 270     |
| Z = 45°           | 0       | 0       | 315     |
| X=30° Y=20° Z=45° | 17.23   | 330     | 325.32  |

So do not use the getters to check what you set here.

If you only need one axis, SET_MATRIX_X_ROTATION, SET_MATRIX_Y_ROTATION and SET_MATRIX_Z_ROTATION take plain degrees and keep nothing else either.
