This command counts the `RpAtomic` objects attached directly to a component frame (`RwFrameForAllObjects`) and returns that count.

Only atomics are counted; non-atomic objects (for example lights) in the frame's object list are ignored. Use the count with `GET_COMPONENT_OBJECT`: valid object indices are `0` through `count - 1`. There is no validity check on the component pointer.
