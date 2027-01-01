This command returns the node name of a component frame (`GetFrameNodeName`) into a string output.

The name is the frame name stored in the clump, for example `door_lf_dummy` or `wheel_lf_dummy`. There is no validity check on the component pointer; passing `0` crashes. Use `GET_CAR_COMPONENT` to obtain a frame.
