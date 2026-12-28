This command returns the `RwFrame *` of a named component in a car's clump and sets the condition true when the frame exists.

The name is a frame name such as `door_lf_dummy` or `wheel_lf_dummy`. An empty name, an unknown name, or a car with no rendered object gives `0` and leaves the condition false. The frame pointer belongs to the car's rendered clump; do not free it. It is the input for the `GET_COMPONENT_*` commands, `GET_COMPONENT_PARENT_COMPONENT`, `GET_COMPONENT_NUM_OBJECTS` and `GET_COMPONENT_OBJECT`.
