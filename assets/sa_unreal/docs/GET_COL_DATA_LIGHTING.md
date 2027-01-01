This command returns the lighting byte of a `CColPoint`: brightness by day in the lower 4 bits and brightness by night in the upper 4 bits (`day | night << 4`), each `0..15`.

The colpoint has to be filled beforehand by GET_COLLISION_BETWEEN_POINTS, and the value is only valid until the next collision query. `colPoint` is a 44-byte `CColPoint` buffer address or `1` for the plugin's shared colpoint object; it reads lighting B (the unsigned byte at offset `0x26`), not lighting A.
