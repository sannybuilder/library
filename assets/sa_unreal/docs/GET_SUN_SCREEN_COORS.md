This command returns the sun's current position on the screen in actual screen pixels — the same resolution `GET_SCREEN_WIDTH_AND_HEIGHT` returns, not the 640x448 virtual space used by the 2D draw commands.

To pass the result to `DRAW_2D_SPRITE`, `DRAW_2D_SPRITE_WITH_GRADIENT`, `PRINT_TEMPORARY_TEXT` or `PRINT_TEMPORARY_TEXT_EX`, convert it from actual pixels to virtual 640x448 coordinates:

```text
virtualX = screenX * 640.0 / screenWidth
virtualY = screenY * 448.0 / screenHeight
```

When the sun is not projected on screen (for example when the camera faces away from it) both outputs are set to `1000000.0`.
