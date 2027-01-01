This command returns the surface normal of a collision point as three floats (`CColPoint::m_vecNormal`, three floats at offset `0x10`).

`colPoint` is either a 44-byte `CColPoint` buffer filled by `GET_COLLISION_BETWEEN_POINTS` or the value `1` for the plugin's shared colpoint object. The pointer is not validated; `0` crashes. The data is only as fresh as the last collision query that filled the buffer.
