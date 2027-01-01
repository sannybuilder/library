This command sets or clears the window-open flag of a car door component: `windowState` true calls `CVehicle::SetWindowOpenFlag`, false calls `CVehicle::ClearWindowOpenFlag`.

The `door` value is a `CarNodeDoor` frame-hierarchy node id: `8` right front, `9` right rear, `10` left front, `11` left rear.

Invalid car handles are not validated.
