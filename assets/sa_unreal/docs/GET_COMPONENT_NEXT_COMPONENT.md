This command returns `frame->next`, the next sibling frame under the same parent, or `0` at the end of the list.

The returned frame belongs to the game and must not be freed. Use `GET_COMPONENT_PARENT_COMPONENT` to walk up and `GET_COMPONENT_CHILD_COMPONENT` to walk down. There is no validity check on the input; passing `0` crashes.
