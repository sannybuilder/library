This command returns the character's `m_nNumEntitiesCollided` byte: the number of entities currently recorded in its physical collision list, in `0..255` (normally `0..6`).

It corresponds to the entries returned by `GET_CHAR_COLLIDED_ENTITIES`. The character handle is not validated by the command.
