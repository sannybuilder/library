This command stores up to six entities that an object is currently in contact with into six variables.

The values are the pointers the game keeps in the object's collision list; slots that are not in use are `0`. Nothing checks that those entities still exist, so test every non-zero pointer before using it. The object handle is not validated.
