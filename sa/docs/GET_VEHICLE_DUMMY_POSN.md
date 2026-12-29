This command returns the position of a vehicle dummy element, taken from the `m_avDummyPos` table of the vehicle model.

| parameter    | meaning                                                                                                                                                                                                                                    |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| dummyElement | `VehicleDummy`: 0 - headlight, 1 - taillight, 2 - headlights 2, 3 - taillights 2, 4 - front seat, 5 - rear seat, 6 - exhaust, 7 - engine, 8 - petrol cap, 9 - aileron, 10 - ped arm, 11 - rudder, 12 - wing tip, 13 and 14 - miscellaneous |
| position     | `0` returns the offset inside the model, any other value converts it to a world position                                                                                                                                                   |
| invertX      | mirrors the dummy position on the X axis, some models need it to point at the correct side                                                                                                                                                 |

The command is a condition. It returns false when the element id is `15` or higher, or when the model has no vehicle struct.
