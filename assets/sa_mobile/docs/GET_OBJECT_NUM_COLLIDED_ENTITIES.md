This command returns the object's `m_nNumEntitiesCollided` byte: the number of entities currently recorded in its physical collision list, in `0..255` (normally `0..6`).

It corresponds to the entries returned by `GET_OBJECT_COLLIDED_ENTITIES`. The object handle is not validated by the command.
