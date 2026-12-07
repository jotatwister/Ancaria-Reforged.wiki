[Castellano](Funciones) · **English**

# Features

All of them are enabled, disabled and tuned in the [Options menu](Options-menu).

## Minimap

A round minimap always visible in the top-left corner, with its own zoom. The Tab map still works as usual. It hides
during cutscenes, when windows cover the world and while the inventory, a merchant or another left-side window is
open (like the quest list).

## Active buffs

Next to the hero's portrait you see the icons of active effects (buffs, auras and transformations) with a veil showing
the time left. Only arts and spells that have a duration in the game are shown; time only runs while you play, not
while paused. Summons are not shown, because the game does not tell when they die.

## Potions

Each potion button of the bar shows how many of that kind you have left in the inventory; nothing is shown when you
have none. The Mentor potion and the Undead Bane potion also appear in the buff bar, with their icon and remaining time.

## Level and survival bonus

To the left of the portrait you see the hero's **level** and **survival bonus**, calculated exactly as in the character
sheet, without opening it.

## Active quests

Below the minimap, the **title and current objective** of each quest in progress: main quests in gold and side quests
in blue. The one the compass follows (the one you mark in the quest log) comes right after the main quests, with a
golden background. Completed and failed quests are not shown. The texts are the game's, in its language.

## Loot names with Alt

- **A short tap of Alt** pins the names of items on the ground, and you can click them to pick them up. Another tap
  removes them.
- **Holding Alt** inverts the mode while held: without pinned names it shows them, with pinned names it hides them.
- **Quality filter:** with pinned names, choose what is shown: all, blue and up (magic), yellow and up (rare) or only
  green and gold (set and unique). Gold coins are always shown.
- Alt+Tab, Alt+F4 or Alt+click do not count as a tap.

## Item comparison

When you hover an item (backpack, chest, merchant, blacksmith, trade...), the tooltip of the item you have **equipped**
in that slot appears next to it, made by the game itself and marked "Equipped" in gold. For rings or weapons both
equipped ones are shown. If that slot is empty, or the item is already equipped, nothing is shown.

## Gold pickup on the way

Gold is picked up just by walking past it, without bending down or clicking. Other items are picked up as usual.
Single player only: the game does not allow it online.

## Cursor on the enemy

With the game's *follow enemy* option on, when you attack an enemy the cursor stays on it while you approach, even if
it moves (the original only compensated the camera and the cursor fell behind).

## Font and size

The *Game* tab picks the font for texts and for titles (any font installed in Windows, or a `.ttf`/`.otf` copied into
the game's `font` folder) and its size, from 8 to 14 (11 is the original). It changes all the game's and the mod's
texts. It applies after restarting. With big sizes, some text may not fit its box.

## Language of texts and voices

The Steam/GOG version only ships English. With the files of another version of the game (or of a language pack):
- **Texts:** copy its `global.res` to `scripts\<code>\global.res` (SP Spanish, DE German, FR, IT, PL, HU, RU, CZ…).
- **Voices:** copy its `sound.pak` to `pak\<code>\sound.pak`, without replacing the original.

Then choose *Game language* and *Game voices* in the *Game* tab and restart. They can be mixed (for example, Czech
texts with English voices). The mod does not include any game file. The game's fonts lack some letters of a few
languages (ě, č, ř…): Windows uses a similar font instead; if you prefer, pick one under *Text font*.

## Autocast

The combat art keys (**6 to 0**) cast the art at once towards the cursor, without selecting it and pressing the right
button. It does not act while the chat is open.

## Cooldown seconds

Each art on cooldown in the bar shows the seconds left. They stay below the game's tooltips and the cursor.

## Keys

The *Keys* tab of the menu rebinds the offline in-game shortcuts, and also the menu key. For example, to have the arts
on 1 to 5 and the weapons on F1 to F5. The change applies at once. The menu has no key by default (it opens from
the game's menus), but one can be set.

## Window and Alt+Tab

In *Borderless* and *Window* modes, the game **no longer minimises** when you switch apps: it stays visible with the
last image, paused as usual.
