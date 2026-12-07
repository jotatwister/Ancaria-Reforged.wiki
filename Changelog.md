[Castellano](Versiones) · **English**

# Changelog

## 0.9.6 (beta)

**Fixes**
- **Videos no longer stay black:** the mod plays them with its own player (Media Foundation) instead of the game's
  (DirectShow), which left a black screen on many PCs, or the intro video over the loading bar
  (`[Display] VideoPlayer`).
- **Quest log and arts without seams or frames:** the cross-shaped seams on the quest log parchment, the frames around
  the art icons and some small lines are gone, with any settings (with or without antialiasing, at any resolution).
- **Fewer crashes:** random crashes inside the graphics driver; the game uses the renderer from several threads at
  once, and the calls are now serialised.
- **Compass marker on the world map:** pressing the pin no longer shows duplicated buttons or a black zoomed view, and
  you can place the marker.

**New**
- **Followed quest highlighted** in the quest list: shown right after the main quests, with a golden background.

## 0.9.5 (beta)

**Fixes**
- **Game texts in your language work again:** the 0.9.4 download was built without part of the mod and the game
  stayed in English.

**New**
- **Potion counter** on each potion button of the bar (`[Hud] PotionCount`).
- **Potion effects in the buff bar:** Mentor potion and Undead Bane potion, with their icon and remaining time.

## 0.9.4 (beta)

**Fixes**
- **Crash when zoomed out near large bodies of water** (Silver Creek bridge, coasts) with widescreen: the game's list of
  visible water tiles only had room for 1750 and was never checked. It now has room for many more and a limit
  (`WaterTiles`, `WaterTilesMax`). Tested at 16:9 and 21:9.

## 0.9.3 (beta)

**Fixes**
- **Mounting the horse with widescreen:** the screen used to flicker and the hero stayed next to the horse. The game now
  calculates with its original projection and only the image is drawn in widescreen (16:9, 16:10 and 21:9; Direct3D 11 and 9).
- **The cursor follows the enemy with ranged weapons too**, also between shots; if you move the mouse, it stops following.

## 0.9.2 (beta)

**What's new**
- **Game texts in another language:** with the `global.res` of another version of the game (or of a language pack) in
  `scripts\<code>\global.res`. The Steam/GOG version had English built in and ignored other languages.
- **Voices in another language:** with the `sound.pak` of another version in `pak\<code>\sound.pak`, leaving the original untouched.
- **Sharp text:** the game's letters are drawn at your screen's resolution instead of being stretched.
- **Fixed:** stray dashes next to the letters and FPS drops with fonts that have very wide symbols (such as the one for Czech).
- "Level", "Survival Bonus" and "Current" use the game's own texts, so they follow its language.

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
