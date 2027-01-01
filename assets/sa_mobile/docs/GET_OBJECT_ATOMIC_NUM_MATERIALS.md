This command returns the number of materials in an atomic's geometry (`geometry->matList.numMaterials`) and sets the condition true when the atomic has a geometry.

When the atomic has no geometry it writes `0` and the condition is false. The atomic is a pointer from `GET_COMPONENT_OBJECT`, not a script handle. Valid material indices for `GET_OBJECT_ATOMIC_MATERIAL_TEXTURE` are `0` through `numMaterials - 1`. The atomic pointer is not validated; passing `0` crashes.
