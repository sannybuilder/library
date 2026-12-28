This command sets the opacity of a car's rendered clump through `CPhysical::SetRwObjectAlpha`: `0` is invisible, `255` is fully opaque, and values in between are translucent.

The command is a condition. It is true when the vehicle has a rendered object (`m_pRwObject`) and false otherwise. The alpha applies to the whole car; `SET_CAR_COMPONENT_MODEL_ALPHA` changes one component only.
