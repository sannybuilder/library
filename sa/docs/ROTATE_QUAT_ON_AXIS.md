This command turns a quaternion around an axis by an angle in **degrees**.

`axisX`, `axisY`, `axisZ` are the axis to turn around, `angle` is how far, and `combineOp` decides how the new turn is combined with the rotation the quaternion already has:

| `combineOp`    | result       | effect |
| -------------- | ------------ | ------ |
| `0` Replace    | `new = turn` | throws the old rotation away, keeps only the new turn |
| `1` PreConcat  | `new = old * turn` | adds the turn in the quaternion's **local** space: `(axisX, axisY, axisZ)` are the object's own current axes |
| `2` PostConcat | `new = turn * old` | adds the turn in **world** space: `(axisX, axisY, axisZ)` are the fixed world axes |

The difference between `1` and `2` is invisible when the quaternion is still the identity (or when you turn about the same axis it is already turned around), because local and world axes coincide then. They differ once the rotation is not identity. For example, start with a quaternion turned 90 degrees about Z, so its local X axis points along world Y. Turning it 90 degrees about the axis `(1, 0, 0)`:

- with `combineOp 1` (PreConcat) turns it around its **own** X axis, which right now points along world Y;
- with `combineOp 2` (PostConcat) turns it around the fixed **world** X axis, regardless of how it was already turned.

A quaternion has no position; only the rotation is affected.

Every turn is floating-point math, so the quaternion's length slowly drifts from `1.0` as turns are chained. The drift is very small — after 10,000 turns around `(1, 2, 3)` by 37 degrees in the test suite the squared length is about `0.999984` — but a non-unit quaternion turns into a slightly scaled rotation matrix. Pass the quaternion through GET_NORMALISED_QUAT before writing it into a matrix with SET_MATRIX_ROTATION_FROM_QUAT after long chains (or whenever exact unit length matters).

Watch out where the quaternion comes from: a quaternion taken with GET_BONE_QUAT belongs to the game's animation frame, so turning it changes how the character animates. The axis must not be zero: a zero axis is invalid and produces an invalid rotation.
