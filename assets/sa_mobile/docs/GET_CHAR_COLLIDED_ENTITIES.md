This command stores up to six entities that a character is currently in contact with into six variables.

The values are the pointers the game keeps in the character's collision list; slots that are not in use are `0`. Nothing checks that those entities still exist, so test every non-zero pointer before using it. The character handle is not validated.
