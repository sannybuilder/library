This command sets the opacity of every atomic attached to a named car component frame (`CVehicle::SetComponentAtomicAlpha`). `0` is invisible, `255` is fully opaque.

The command is a condition. It is true when the car has a rendered object and the named frame exists; it is false for an empty name, an unknown name, or a car with no rendered object. Only atomics in that frame are changed, not the whole car.
