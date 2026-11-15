[Castellano](Problemas-frecuentes) · **English**

# Troubleshooting

## The mod does nothing

- Check that `ddraw.dll` is in the same folder as `Sacred.exe` and that there is no other `ddraw.dll` fix.
- It only works with **English Sacred Gold 2.0.2.28** (Steam or GOG). With another version, the game starts normally.
- Set `Log=1` in `SacredFix.ini` and check whether `SacredFix.log` says "Versión reconocida" (version recognised).

## Black screen, crash at startup or odd graphics

1. Try `Renderer=d3d9` in `SacredFix.ini`.
2. Update your graphics driver.
3. Try `D3D9Window=window` to rule out display mode issues.

## Hang when skipping the intro videos

It has been seen a couple of times and could not be reproduced. If it happens to you, set `D3D9Videos=0` to skip them.

## Thin lines in the scenery

With antialiasing, thin seams can appear between pieces of the 2D scenery. `CloseGaps2D=0.5` (the default) covers
them; if you still see some, try 0.75, or lower the antialiasing.

## FPS drops

- In towns when zoomed out: raise the *Object cache* in the options menu.
- On modest PCs: lower the antialiasing and set *Internal resolution = Game*.

## I can't find the options menu

Since 0.9.1 it opens from the **"Ancaria Reforged"** option of the main menu or the Escape menu (no longer with F10).
If you want a key, set it in the *Keys* tab or in `[Menu] Key` (F1 to F12). If those options do not appear, check
`EscButton=1` and `MainButton=1` in `[Menu]`.

## Texts do not fit or look odd

If you changed the font or its size, go back to `Text=juego`, `Title=juego` and `Size=11` in `[Fonts]` (or from the
menu) and restart the game.

## The image is blurry

Enable *Windows scaling* and *Internal resolution = Screen* (they apply after a restart).

## GOG version

It should work, because it is the same build of the game as the Steam one, but it has not been tested yet. If you
have it, let us know how it goes by opening an issue.

## Reporting a bug

1. In `SacredFix.ini`, set `Log=1` and, if the game closes by itself, also `CrashLog=1`.
2. Reproduce the problem.
3. Open an [issue](https://github.com/jotatwister/Ancaria-Reforged/issues) with: what you did, what happened, your
   `SacredFix.log`, your graphics card, your monitor (resolution and Hz), your Windows version and whether it is
   Steam or GOG. A screenshot helps a lot. The log is written in Spanish; that's fine.
