This command stores up to six entities that a car is currently in contact with into six variables.

The values are the pointers the game keeps in the car's collision list; slots that are not in use are `0`. Nothing checks that those entities still exist, so test every non-zero pointer (entities the car touched earlier in the frame may already be gone) before using it. The car handle is not validated.
