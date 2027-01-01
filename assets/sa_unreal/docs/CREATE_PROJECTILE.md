This command creates a projectile launched from an entity. It is a wrapper over `CProjectileInfo::AddProjectile`.

| parameter          | meaning                                                                                                             |
| ------------------ | ------------------------------------------------------------------------------------------------------------------- |
| type               | `eWeaponType` id of the projectile                                                                                  |
| launchedFromEntity | entity the projectile is fired from, used as its creator; this is a raw `CEntity *` pointer (use GET_VEHICLE_POINTER / GET_PED_POINTER / GET_OBJECT_POINTER), not a script handle |
| origin             | world position the projectile starts at                                                                             |
| target             | a **direction** vector the projectile is fired along; the game receives it as a direction, not as a point to fly to |
| targetEntity       | entity the projectile homes on, a raw `CEntity *` pointer like `launchedFromEntity`, or `0` for none                |
| force              | initial speed of the projectile                                                                                     |

This command returns true when the game has created the projectile. The game keeps at most `32` projectiles at a time.
