This command draws a line of text with the full set of `CFont` options. The text is drawn once at the end of the frame. Up to `100` texts are queued per frame.

| parameter                  | meaning                                                    |
| -------------------------- | ---------------------------------------------------------- |
| text                       | the string to draw, up to `99` characters                  |
| x, y                       | position in the 640x448 virtual screen space               |
| widthScale, heightScale    | font scale                                                 |
| style                      | `Font`: 0 - gothic, 1 - subtitles, 2 - menu, 3 - pricedown |
| prop                       | `1` for a proportional font, `0` for a monospaced one      |
| align                      | `Align`: 0 - center, 1 - left, 2 - right                   |
| wrap                       | wrapping width, applied with respect to the alignment      |
| justify                    | `1` for justified text                                     |
| r, g, b, a                 | text color                                                 |
| outline                    | outline thickness, `0` disables the outline                |
| shadow                     | shadow offset, `0` disables the shadow                     |
| dropR, dropG, dropB, dropA | color of the outline or the shadow                         |
| background                 | `1` to draw a box behind the text                          |
| backR, backG, backB, backA | color of the box                                           |

When both `outline` and `shadow` are non-zero the outline wins and the shadow is skipped.

The command returns false when the frame already holds `100` prints.

Use PRINT_TEMPORARY_TEXT for the short version that only takes the position, the scale and the font.
