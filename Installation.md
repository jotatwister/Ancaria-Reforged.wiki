[Castellano](Instalacion) · **English**

# Installation

## Requirements

- **Sacred Gold, English version 2.0.2.28**, from Steam or GOG (GOG not tested yet). Other versions or languages of
  the executable are not recognised: the mod does nothing and the game starts as usual.
- **Windows 10 or 11** and a graphics card with **DirectX 11**.

## Install

1. Download the mod from [GitHub](https://github.com/jotatwister/Ancaria-Reforged/releases) (`Ancaria-Reforged-X.Y.Z.zip`) or from [Nexus Mods](https://www.nexusmods.com/sacred/mods/77).
2. Open the game folder, where `Sacred.exe` is:
   - **Steam:** right-click Sacred Gold → *Manage* → *Browse local files*.
   - **GOG Galaxy:** click the game → *Manage installation* → *Show folder*.
3. Copy **`ddraw.dll`** and **`SacredFix.ini`** there.
4. Start the game. The options are under **"Ancaria Reforged"**, in the main menu and in the Escape menu.

> If you had another `ddraw.dll` from a different fix (such as dgVoodoo or cnc-ddraw), remove it: there can only be one.

## Updating

Replace **only `ddraw.dll`**. Keep your `SacredFix.ini`: new options that are not in it use their default value and
can be changed from the options menu. With a 0.9.0 `SacredFix.ini`, F10 still opens the menu; to free it, clear the
key in the *Keys* tab (Del).

## Uninstalling

Delete `ddraw.dll`. To remove everything, also delete what the mod creates in the game folder:

| File or folder | What it is |
|---|---|
| `SacredFix.ini` | The settings |
| `SacredFix.ini.original` | Copy of `SacredFix.ini` before the first change from the menu |
| `SacredFix.log` | The log (only if you enabled it) |
| `SacredFix_cache`, `SacredFix_shaders` | Caches so the menu and graphics load faster |

The mod does not modify `Sacred.exe`, `Settings.cfg` or your saved games.
