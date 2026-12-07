[Castellano](Archivo-de-configuracion) · **English**

# Configuration file (SacredFix.ini)

`SacredFix.ini` sits next to `Sacred.exe`. Almost everything can be changed from the [Options menu](Options-menu); the file is
for the rest. If a line is missing, its default value is used. 1 = on, 0 = off. The comments inside the file are in
Spanish; this page explains them. The first time you change something from the menu, a copy is saved as
`SacredFix.ini.original`.

## [General]

| Key | Default | What it does |
|---|---|---|
| `Enabled` | 1 | 0 = the mod applies nothing (it only forwards the graphics calls). |
| `Log` | 0 | 1 = writes `SacredFix.log` (useful to report a bug). |

## [Fixes]

| Key | Default | What it does |
|---|---|---|
| `Force32Bit` | 1 | Always 32-bit colour (16-bit hangs on Windows 8 and later). |
| `VideoModeFallback` | 1 | If the requested video mode is missing, uses the closest one instead of quitting. |
| `FocusFix` | 1 | Avoids the startup hang when Windows does not bring the window to the front. |
| `Widescreen` | 1 | Widescreen resolution. |
| `ObjectCache` / `ObjectCacheSize` | 1 / 16384 | Bigger object cache (the game had 4096). |
| `LayeredTiles` / `LayeredTilesMax` | 1 / 16384 | More tiles with grass and details per frame (the game had 1750): no flat grass on the sides of wide screens. |
| `WaterTiles` / `WaterTilesMax` | 1 / 16384 | More water tiles per frame, with a limit (the game had 1750 and never checked): no crashes when zoomed out near large bodies of water. |
| `TrackEnemy` / `TrackEnemyLift` | 1 / 40 | The cursor stays on the attacked enemy (with the game's *follow enemy*) and its height above the feet. |
| `GameFonts` | 1 | Font and size of the game's texts (see `[Fonts]`). |

## [Display]

| Key | Default | What it does |
|---|---|---|
| `Renderer` | d3d11 | d3d11, d3d9 or ddraw (Windows' DirectDraw, no improvements). |
| `D3D9Window` | borderless | borderless, window or fullscreen. |
| `MultiSample` | 4 | Antialiasing: 0, 2, 4 or 8. |
| `RenderScale` | auto | auto (screen resolution), 1 (the game's), 1.5, 2... |
| `KeepAspect` | 1 | Black bars to keep the aspect ratio; 0 = stretch. |
| `DpiAware` | 1 | Compatible with Windows scaling. |
| `MaxFps` | 0 | FPS limit; 0 = the monitor's. |
| `Anisotropy` | 16 | Anisotropic filtering: 0, 2, 4, 8 or 16. |
| `AlphaToCoverage` | 1 | Smooth edges on hair and leaves (with antialiasing). |
| `Sharpen` | 0.4 | Sharpening, 0 to 1. |
| `FontSharp` | 1 | Sharp game text at your screen's resolution (with d3d11): 0 = as before, 1 = maximum. |
| `PixelLighting` | 1 | Per-pixel lighting in 3D. |
| `Gamma` / `Contrast` / `Brightness` / `Saturation` | 1 / 1 / 0 / 1 | Colour adjustment. |
| `CloseGaps2D` | 0.5 | With antialiasing, covers thin seams between 2D scenery pieces. |
| `D3D9Videos` | 1 | 0 = skips the intro videos and cutscenes. |
| `VideoPlayer` | 1 | 1 = the mod plays the videos (Media Foundation); 0 = the game plays them (DirectShow). |
| `Width` / `Height` | auto / 768 | Game image size; `auto` from the monitor (up to 1840 on 21:9). |
| `UiCenter`, `MenuBackground`, `PortraitsRight` | 1 | Centred interface, full-screen menu backgrounds and portraits on the right. |
| `Groups` | — | Parts of the widescreen patch. Do not change. |

## [Menu]

`Enabled` (1), `Key` (empty = no key; F1 to F12), `Language` (es or en), `EscButton` (1, option in the Escape menu)
and `MainButton` (1, option in the main menu).

## [Fonts]

| Key | Default | What it does |
|---|---|---|
| `Text` | juego | Text font: `juego` (AntiquaSSK) or the name of an installed font or one from the `font` folder. |
| `Title` | juego | Font for titles, buttons and menus: `juego` (Carolingia) or the name of a font. |
| `Size` | 11 | Size of all the game's fonts, from 8 to 14 (11 = original). |

## [Language]

| Key | Default | What it does |
|---|---|---|
| `Game` | juego | Language of the game's texts: `juego` or a code (SP, DE, FR, IT, PL, HU, RU, CZ…) with its `scripts\<code>\global.res`. |
| `Voices` | juego | Language of the voices: `juego` or a code with its `pak\<code>\sound.pak`. |

## [Fps], [MiniMap], [Buffs]

Enabling, position, size and look of the FPS counter, the minimap and the buffs. In `[Buffs]`, `Show`, `Hide` and
`Permanent` take art numbers (1000 and up) or spell numbers (1 to 72) to force, hide or show a buff without time.

## [Keys]

| Key | Default | What it does |
|---|---|---|
| `QuickCast` | 1 | Autocast with keys 6 to 0. |
| `HoldMs` / `CastDelayMs` | 350 / 80 | Autocast timings (milliseconds). |
| `CooldownSeconds` | 1 | Cooldown seconds over the bar. |
| `Remap` | empty | Key mappings "from:to", e.g. `1:6,2:7,F1:1`. Easier from the menu. |

## [Items] and [Hud]

`AltToggle` (1), `MinQuality` (0 to 3), `Compare` (1, compare with equipped), `AutoGold` (1, gold on the way),
`HeroInfo` (1), `PotionCount` (1, potions left on their buttons) and `Quests` (1). See [Features](Features).

## [Debug]

Diagnostic tools. To play, keep everything at 0. `CrashLog=1` adds serious errors to the log: use it together with
`Log=1` if the game closes by itself.
