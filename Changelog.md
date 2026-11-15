[Castellano](Versiones) · **English**

# Changelog

## 0.9.1 (beta)

**What's new**
- **Item comparison:** next to an item's tooltip, the one you have equipped in that slot, marked "Equipped".
- **Gold on the way:** picked up automatically, without bending down or clicking (single player only).
- **Cursor on the attacked enemy** while you approach (with the game's *follow enemy*).
- **"Ancaria Reforged" option in the main menu and the Escape menu.** F10 is now free (a key can be set).
- **Choose your font** for the game's and the mod's texts and titles, with sizes from 8 to 14.
- **21:9 ultrawide:** the "Monitor" width goes up to 1840 and is the default; fixed flat grass on the sides of wide
  screens.
- **Exclusive fullscreen with Direct3D 9:** no longer crashes at startup; it uses the monitor's resolution.
- The minimap and quests hide while the inventory, a merchant or another left-side window is open.

## 0.9.0 (beta) — first public release

**Renderer and image**
- Own Direct3D 11 renderer, with Direct3D 9 as a fallback; borderless, window and fullscreen modes.
- 1366×768 widescreen (or based on the monitor), with a centred interface and full-screen menus.
- Rendering at the monitor's resolution, antialiasing, anisotropic filtering, per-pixel lighting, sharpening and
  colour adjustment.

**Fixes**
- Startup hang with a black window, 16-bit colour on modern Windows, missing video mode, crashes with Alt+Tab and
  videos.
- FPS drops in towns when zoomed out.
- The window no longer minimises or turns black when switching apps.
- Accurate mouse with black bars and while the camera moves.
- Thin lines between scenery pieces with antialiasing.

**Interface**
- Always-on minimap, active buffs with their time, level and survival bonus, active quests.
- Loot names pinned with Alt and a quality filter.
- Autocast, cooldown seconds and rebindable keys.
- F10 menu styled like the game's book, in English or Spanish, explaining every option.

**Compatibility**
- Steam and GOG (GOG, the same build, not tested yet).
