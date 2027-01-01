This command returns the atomic at a zero-based index in a component frame's object list and sets the condition true when it exists.

The component is an `RwFrame *` from `GET_CAR_COMPONENT`; `object` is the zero-based index among `RpAtomic` objects only, as counted by `GET_COMPONENT_NUM_OBJECTS`. When the index is out of range (including `-1`, which is treated as a large unsigned index) the output is set to `0` and the condition is false. 

The returned atomic belongs to the car model and must not be freed. Use it with `HIDE_OBJECT_ATOMIC`, `GET_OBJECT_ATOMIC_FLAG`, `SET_OBJECT_ATOMIC_FLAG`, `GET_OBJECT_ATOMIC_NUM_MATERIALS` and `GET_OBJECT_ATOMIC_MATERIAL_TEXTURE`. 

The component pointer is not validated; passing `0` crashes.
