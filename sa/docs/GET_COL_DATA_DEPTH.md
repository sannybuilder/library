This command returns the penetration depth of a collision point (`CColPoint::m_fDepth`, float at offset `0x28`).

`colPoint` is a 44-byte `CColPoint` buffer filled by `GET_COLLISION_BETWEEN_POINTS` or `1` for the plugin's shared colpoint object. The pointer is not validated; `0` crashes. The value belongs to the last collision query that filled the buffer.
