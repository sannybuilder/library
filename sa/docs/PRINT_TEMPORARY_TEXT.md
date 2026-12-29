This command draws a line of text on the screen with the default formatting: proportional font, white color, outline enabled and no background. The text lives for one frame, and up to `100` texts are queued per frame.

The position is given in the 640x448 virtual screen space, `widthScale` and `heightScale` set the font size and `style` selects the font (0 - gothic, 1 - subtitles, 2 - menu, 3 - pricedown).

The command returns false when the frame already holds `100` prints.

PRINT_TEMPORARY_TEXT_EX gives access to the color, the alignment, the outline, the shadow and the background.
