This command copies one 64-byte `RwMatrix` into another. A matrix holds a position plus the three direction vectors that say how it is turned: `right` and `up` (its side and its top) and `at` (the way it faces), each followed by a flags word.

The **first** matrix receives the copy: `copy_matrix destination source`.

Both handles have to point at valid 64-byte matrices, for example a matrix returned by GET_COMPONENT_WORLD_MATRIX or one allocated with ALLOCATE_MEMORY and set up with INITIALISE_MATRIX.
