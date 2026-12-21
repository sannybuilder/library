This command turns a matrix around an axis by an angle in **degrees**.

`axisX`, `axisY`, `axisZ` are the axis to turn around, `angle` is how far, and `combineOp` decides how the new turn is combined with the rotation the matrix already has:

| `combineOp`    | math                | effect |
| -------------- | ------------------- | ------ |
| `0` Replace    | `new = R`           | throws the old rotation away, keeps only the new one, and resets the position to `0, 0, 0` |
| `1` PreConcat  | `new = R * old`     | adds the turn in the matrix's **local** space: `(axisX, axisY, axisZ)` are the object's own current axes. The position is kept. |
| `2` PostConcat | `new = old * R`     | adds the turn in **world** space: `(axisX, axisY, axisZ)` are the fixed world axes. The position also rotates around the world origin. |

The difference between `1` and `2` is invisible when the matrix is still unrotated (or when you rotate about the same axis it is already turned around), because local and world axes coincide then. They differ once the matrix is oriented. For example, start with a matrix turned 90 degrees about Z, so its local X axis points along world Y. Turning it 90 degrees about the axis `(1, 0, 0)`:

- with `combineOp 1` (PreConcat) turns it around its **own** X axis, which right now points along world Y;
- with `combineOp 2` (PostConcat) turns it around the fixed **world** X axis, regardless of how the object was already turned.

The position behaves the same way: PreConcat keeps the object in place (it turns around its own origin), while PostConcat treats the position as a world point and rotates it around the world origin; Replace clears it to `0, 0, 0`.

Use `1` or `2` when you want to keep what the matrix already does. This is the only command that adds a rotation instead of replacing it. `SET_MATRIX_X_ROTATION`, `SET_MATRIX_Y_ROTATION`, `SET_MATRIX_Z_ROTATION` and `SET_MATRIX_ROTATION` all rebuild the rotation.

The angle is in degrees here, while SET_MATRIX_ROTATION takes radians. The axis must not be zero: a zero axis is invalid and produces an invalid matrix.
