This command returns the world matrix (`RwMatrix *`) of a named frame in a car's clump and sets the condition true when the frame exists.

The name is the frame name from the vehicle model (`door_lf_dummy`, `wheel_lf_dummy`, `chassis`, and so on). An empty name, a name that does not match a frame, or a car with no rendered object gives `0` and leaves the condition false.

The pointer is the frame's live LTM (`RwFrameGetLTM`), not a copy. It belongs to the game and changes every frame; read or copy it (`COPY_MATRIX`, `GET_MATRIX_POSITION`) while the frame is valid. `GET_COMPONENT_WORLD_MATRIX` returns the same pointer for a component from `GET_CAR_COMPONENT`.
