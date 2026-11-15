[Castellano](Graficos) · **English**

# Graphics

## Renderer

- **Direct3D 11** (default): the mod's own renderer. If your PC cannot start it, the mod falls back to Direct3D 9 by
  itself.
- **Direct3D 9:** a fallback in case Direct3D 11 causes problems. It has fewer quality options.

## Display modes

| Mode | Use |
|---|---|
| **Borderless** (recommended) | A full-screen window: switch apps instantly and it does not minimise. |
| Window | With a frame, any size you like. |
| Fullscreen | Exclusive mode, at your monitor's resolution. It minimises when you switch apps and comes back by itself. |

## Resolution and widescreen

The game is shown at **1366×768** (more of the world on the sides than the original 1024×768) and the interface stays
centred at its original size. With *Game width = Monitor* it adapts to your screen's shape: 16:9 → 1366,
16:10 → 1229, 4:3 → 1024 and **21:9 → up to 1840** (the default). 32:9 (double-wide) screens stay at 1840 with bars.

**Internal resolution = Screen** renders at your monitor's resolution (1080p, 1440p, 4K): **the same view, sharper**.
*Game* renders at 1366×768 and stretches it; *1.5x* and *2x* are even sharper but cost more.

## Quality

- **Antialiasing:** smooths edges, including the interface and the 2D scenery.
- **Anisotropic filtering:** sharp textures at an angle; almost free.
- **Per-pixel lighting:** smooth shading on characters under torches and spells.
- **Sharpen and colour:** final image adjustments, to taste.

## What to pick for your PC

| PC | Recommendation |
|---|---|
| Laptop or integrated graphics | Antialiasing No or 2x, Internal resolution *Game*. |
| Average PC | The defaults (antialiasing 4x, resolution *Screen*). |
| Powerful graphics card | Antialiasing 8x; *1.5x* or *2x* if you have headroom. |
| 120/144 Hz monitor | FPS limit 60 if you prefer the original game's pace. |

If you get drops in towns when zoomed out, raise the *Object cache*.
