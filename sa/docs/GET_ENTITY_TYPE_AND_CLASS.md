This command returns the entity type and the address of its virtual table.

The type is an `EntityTypes` value: 1 - building, 2 - vehicle, 3 - ped, 4 - object, 5 - dummy.

The class is the address of the C++ class's function table (vtable), one per class in the game (`CPed`, `CCivilianPed`, `CPlayerPed`, `CVehicle`, `CAutomobile`, `CBuilding` and so on). Every entity of the same class reports the same address, so it works as an exact class id: it tells a player ped from a civilian one where the type only says ped.

The `entity` parameter must be an entity pointer (`CEntity *`). Pass the value from `GET_PED_POINTER`, `GET_VEHICLE_POINTER` or `GET_OBJECT_POINTER`; passing a script handle dereferences a small address and crashes the game.
