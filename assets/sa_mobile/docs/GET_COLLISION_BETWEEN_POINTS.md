This command casts a line from the first point to the second one and returns what it hits. It is a wrapper over `CWorld::ProcessLineOfSight`.

The eight flags select what the line is tested against, in this order:

| # | flag              | what it includes                         |
| - | ----------------- | ---------------------------------------- |
| 1 | buildings         | map and building collision               |
| 2 | vehicles          |                                          |
| 3 | peds              |                                          |
| 4 | objects           |                                          |
| 5 | dummies           |                                          |
| 6 | seeThroughCheck   | skip the parts the line can see through  |
| 7 | cameraIgnoreCheck | ignore the collision of the camera       |
| 8 | shotThroughCheck  | skip the surfaces a bullet flies through |

`entityToIgnore` is excluded from the test (`CWorld::pIgnoreEntity`); pass `0` to test everything. In current builds it is read as a raw `CEntity *` pointer, not a script handle; use a pointer from `GET_*_POINTER` when ignoring a specific entity.

`colPoint` is the address of a `CColPoint` buffer (44 bytes) that receives the hit data. Pass `1` to use the plugin's own colpoint object (see below), or allocate it with ALLOCATE_MEMORY, then read the fields with GET_COL_DATA_NORMAL_VECTOR, GET_COL_DATA_SURFACE, GET_COL_DATA_LIGHTING and GET_COL_DATA_DEPTH.

`1` is a single colpoint the plugin keeps for itself, so nothing has to be allocated. It is shared: another script running a collision check with `1` overwrites it before you have read the fields out.

The command is a condition and it is true when the line hits something. On a miss the outputs receive `0.0 0.0 0.0` and `0`. The hit point and the entity are written after the `colPoint` parameter, which is why the original keyword lists them out of order.
