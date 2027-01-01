This command returns the parent of a component frame (`frame->object.parent`), or `0` for the root frame.

The pointer belongs to the car's frame hierarchy and must not be freed. `GET_COMPONENT_CHILD_COMPONENT` walks down to children and `GET_COMPONENT_NEXT_COMPONENT` walks to siblings; use the parent returned here to verify that two frames share the same parent. There is no validity check on the input pointer.
