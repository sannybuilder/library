This command returns `frame->child`, the first child frame of a component, or `0` when the frame has no children.

The returned frame belongs to the game's clump hierarchy and must not be freed. Its parent is the input component, so `GET_COMPONENT_PARENT_COMPONENT` on the result returns the input pointer again. There is no validity check on the input; passing `0` crashes.
