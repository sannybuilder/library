This command sets the opacity of a character's rendered clump through `CPhysical::SetRwObjectAlpha`: `0` is invisible, `255` is fully opaque, and values in between are translucent.

The command is a condition. It is true when the character has a rendered object (`m_pRwObject`) and false otherwise. It applies to the whole character.
