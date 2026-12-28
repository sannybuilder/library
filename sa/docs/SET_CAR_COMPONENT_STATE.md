This command shows a component of a car model in one of its states. Components are the dummy frames of the vehicle clump: `bump_front_dummy`, `bonnet_dummy`, `boot_dummy`, `door_lf_dummy`, `wheel_lf_dummy`, `wing_lf_dummy` and so on.

The state is a value for `CVehicle::SetComponentVisibility`: `2` (`ComponentStates.Dam`) shows the damaged variant of the part, `0` and `1` show the intact one.

The command is a condition. It returns false when the car has no rendered object or the name does not match any frame of the model.
