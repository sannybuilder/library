This command sets the opacity of an object's rendered clump through `CPhysical::SetRwObjectAlpha`: `0` is invisible, `255` is fully opaque, and values in between are translucent.

The command is a condition. It is true when the object has a rendered object (`m_pRwObject`) and false otherwise. Created objects can be without a rendered object, in which case the command returns false without changing anything.
