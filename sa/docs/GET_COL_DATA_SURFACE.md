This command returns the surface type of a collision point (`CColPoint::m_nSurfaceTypeB`, the unsigned byte at offset `0x24`) as a `SurfaceType` value in `0..255`.

It is surface B of the two colliding shapes; it does not read surface A (`0x20`). `colPoint` is a 44-byte `CColPoint` buffer filled by `GET_COLLISION_BETWEEN_POINTS` or `1` for the plugin's shared colpoint object. The pointer is not validated.
