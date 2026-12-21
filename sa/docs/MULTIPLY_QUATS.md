This command multiplies two quaternions and stores the result in a third one: `result = quat1 * quat2`.

The order matters. `quat1 * quat2` is not the same as `quat2 * quat1`, the same way the order of two turns matters.

The result has to be a different quaternion than the two inputs. Every multiplication drifts a little from length 1, so pass the result through GET_NORMALISED_QUAT after several of them.
