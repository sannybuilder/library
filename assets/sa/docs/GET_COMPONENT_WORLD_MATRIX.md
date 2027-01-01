This command returns `RwFrameGetLTM(frame)`, the world transform matrix of a component frame.

The result is a live pointer owned by the game, not a copy. For the same frame it is the same pointer returned by `GET_CAR_COMPONENT_MATRIX`, and it changes as the frame moves; copy it with `COPY_MATRIX` if it has to outlive the current frame. There is no validity check on the component pointer.
