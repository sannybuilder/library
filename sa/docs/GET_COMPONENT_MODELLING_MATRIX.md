This command returns the component's local matrix: how the component is placed relative to its parent frame. It is stored in the frame's `modelling` field.

Each component has two matrices: this local one, and the world matrix (LTM). To read where the component actually is in the world, use `GET_COMPONENT_WORLD_MATRIX` or `GET_CAR_COMPONENT_MATRIX`.

The returned pointer belongs to the game; do not free it. Pass a frame from `GET_CAR_COMPONENT`; passing `0` crashes.
