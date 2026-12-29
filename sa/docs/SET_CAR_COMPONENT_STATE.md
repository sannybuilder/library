This command shows a component of a car model in one of its states. Components are the dummy frames of the vehicle clump: `bump_front_dummy`, `bonnet_dummy`, `boot_dummy`, `door_lf_dummy`, `wheel_lf_dummy`, `wing_lf_dummy` and so on.

The state is the atomic visibility id passed to `CVehicle::SetComponentVisibility`: `1` shows the intact variant of the part, `2` (`ComponentStates.Dam`) shows the damaged variant, and `0` (or any other value) matches no variant and hides the part's atomics.

The command is a condition. It returns false when the car has no rendered object or the name does not match any frame of the model.
