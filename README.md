# ZC Unlocked - UI Expansion Pack I 0.4.1 (beta)

**A ZC Unlocked expansion that gives STAR WARS Zero Company's customization screens search, categories and a cleaner
Armory.** The character part picker gets a category drop-down, a name search and smaller tiles. The Armory's Change
Weapon list gets its own box above the tooltip, and the Customize Weapon page gets search and categories, with the
lightsabers grouped by the game they come from. Every control uses the game's own look: its fonts, colors, text field
and arrows.

- Version 0.4.1 **beta** (a bug-fix update), for game build 197649 (Steam).
- Author: Envian. Internally the ZC Ultimate UI Mod (folder `ZCUltimateUI`). A UE4SS Lua mod: it adds no game files and
  replaces none.
- **Requires ZC Unlocked:** needs ZC Unlocked 1.4.73 or newer. It is a ZC Unlocked expansion and does not work without it.

**This is a beta.** Every feature has run in the game, but this is the first public build, so expect rough
edges. If something looks wrong, switch that feature off in `settings.ini` (see Settings) and send me
`ue4ss\ZCUltimateUI.log`.

## What you get
**Character customization** (the main menu's Character Databank, and the Den):
- **Category drop-down:** right of the panel. It lists **All**, **Stock** and **one category per installed armor mod**, each
  shown by the pack's title with its part count (for example the ZC Unlocked - Armor Expansion Pack I sets: Battlefront II
  Armor, Fallen Order Armor (JFO), Clone Legion Armor (Stock), Squadrons Armor, Jedi Survivor Armor, Vader Armor, Nadayukie
  Armor). Category and search work together, and the category is remembered per
  slot for the session.
- **Search:** a search box above the parts. Type part of a name (`clone`, `helmet`) or a mod's name (`jfo`); every word must
  match. The **X** clears it, and so does Esc while you are typing.
- **Smaller tiles:** 6 parts per row instead of 4, so a page shows more at once.
- **"None" stays in every category:** the empty tile and the game's own "no part" choices (No Helmet, no hair, and so on)
  stay at the top of every category and every search.
- Hotkeys: **Ctrl+Left / Ctrl+Right** step through the categories.

**Armory, Change Weapon:**
- The weapon list on the left sits in a **framed box that ends just above the weapon tooltip**, and it scrolls inside the
  box with its own scrollbar. With big weapon packs installed, no weapon sits behind the tooltip anymore.

**Armory, Customize Weapon (MODEL tab):**
- **Search** above the model list, and a **category drop-down** beside it: **All**, **Stock**, and **one per weapon mod**.
- **Lightsabers by source game:** the ZC Ultimate Saber Weapon Pack's sabers are split into **Battlefront II**,
  **Jedi: Fallen Order**, **Jedi: Survivor** and the pack's other (community) sabers.
- The weapon's own default model stays in every category, and the equipped model stays selected.

With the ZC Unlocked expansion packs and the blaster and saber packs installed, hundreds of parts and weapons stay easy to
find. The expansion also works without any of them.

## Requirements
- STAR WARS Zero Company on **Steam**, game build 197649.
- **UE4SS for Star Wars Zero Company 3.0.1** ([Nexus mod 9](https://www.nexusmods.com/starwarszerocompany/mods/9), by
  Vercadi): required. Install it first.
- **[ZC Unlocked](https://www.nexusmods.com/starwarszerocompany/mods/34)** by SmexyXey: required; needs ZC Unlocked 1.4.73 or newer. Install it before this expansion.
- **Optional: the ZCSDK Runtime** (https://github.com/EnvianMods/ZCSDK-Runtime-Release). This mod does not need it. When the
  Runtime is installed, its loader's log lists every installed SDK mod, so each mod gets its own named category. Without it,
  every Envian pack still shows its name, and any other mod's parts are grouped by their mod's folder, or under Other Mods
  when they have no clear folder.

## Install
The expansion is **one folder**, `ue4ss\Mods\ZCUltimateUI\`: the scripts, `settings.ini`, `modinfo.json` (its name and version
for Mod Command), and `addon.ini`, its entry in ZC Unlocked (ZC Unlocked finds it there on its own).

Install UE4SS and ZC Unlocked first:
1. **UE4SS:** install [UE4SS for Star Wars Zero Company](https://www.nexusmods.com/starwarszerocompany/mods/9) as its page
   describes, so `dwmapi.dll` and a `ue4ss` folder sit next to `SWZeroCompany.exe` in `SWZeroCompany\Binaries\Win64\`.
2. **ZC Unlocked:** install it as its page describes.

Then this expansion, either way (the game closed):
- **Mod Command:** install `ZCUltimateUIMod_v0.4.1.zip`. It goes to `ue4ss\Mods\ZCUltimateUI\` with everything in it.
- **By hand:** extract `ZCUltimateUIMod_v0.4.1.zip` into the **same** `SWZeroCompany\Binaries\Win64\` folder. Its `ue4ss`
  folder merges into UE4SS's, so that you have `SWZeroCompany\Binaries\Win64\ue4ss\Mods\ZCUltimateUI\Scripts\main.lua` and
  `...\ue4ss\Mods\ZCUltimateUI\addon.ini`. Do **not** extract it into `ue4ss\Mods`.

Start the game. The mod's `enabled.txt` makes UE4SS load it. If your `ue4ss\Mods\mods.txt` has a line `ZCUltimateUI : 0`,
change the 0 to 1 or delete that line. ZC Unlocked's own menu lists the expansion with an on/off switch.

**Check it worked:** the part picker shows the search box and 6 tiles per row. If nothing changes, make sure ZC Unlocked
is installed and enabled, and check `SWZeroCompany\Binaries\Win64\ue4ss\ZCUltimateUI.log`.

**Updating:** install the new zip the same way. Extracting by hand replaces `settings.ini`, so note your own changes first.

**Uninstall:** remove it in Mod Command, or with the game closed delete `SWZeroCompany\Binaries\Win64\ue4ss\Mods\ZCUltimateUI`.
The mod saves nothing in your game saves, so nothing else changes.

## Settings
`ue4ss\Mods\ZCUltimateUI\settings.ini` is read once when the game starts, and every line in it is explained in the file.
- **Kill switches.** Each of the three features can be switched off on its own; `off` leaves that screen exactly as the game
  draws it:
  - `[PartPicker] Enabled = off`: character customization stays stock.
  - `[Armory] Enabled = off`: the Change Weapon list stays stock.
  - `[Weapons] Enabled = off`: the Customize Weapon page stays stock.
- `[PartPicker] TileSize`: 64 by default; `0` keeps the game's tile size.
- `[PartPicker] Categories` / `Search` (and `[Weapons] Categories` / `Search`): switch the drop-down or the search box off.
- `[PartPicker] SearchPersist = on`: keep the search when you change slot.
- `[PartPicker] HideSingle` / `[Weapons] HideSingle`: `on` hides the drop-down on pages that only hold stock parts. Off by
  default since 0.4.1: the drop-down always shows, even when it only lists All and Stock.
- `[PartPicker] Hotkeys` / `EscKey`: the Ctrl+Left / Ctrl+Right and Esc keys.
- `[Names]` and `[WeaponNames]`: your own names for the categories, e.g. `SWBF2_Armour = Battlefront II`. `[Names]` also
  takes a folder path or a folder name, to give another mod its own category, e.g. `/Game/Customizations = Aftermath`.
- `[Layout] ListMaxRows` / `ListScroll`: how many rows the drop-down list shows before it scrolls (10), and `off` for the
  0.4.0 columns instead.
- `[SourceTags]`: which name tags, such as "(JFO)", put a lightsaber into which source-game category.
- `[PartPicker] LogLevel`: 0 for a short log, 2 for a detailed one when you report a problem.

## Compatibility
- **ZC Unlocked:** required, and built to run alongside it. The mod only changes which items a list shows, so ZC Unlocked's
  own list fixes keep working.
- **ZC Unlocked expansion packs** (such as Armor Expansion Pack I): each gets its own category. They are not required.
- **The ZCSDK Runtime's loader and its ROWFIX:** unchanged. The loader works the same with or without this mod; this mod only
  adds to the screens and never takes over anything the loader does.
- **Without the ZCSDK Runtime:** works (see Requirements).
- **Every armor and weapon mod** gets its category automatically; nothing has to be set up per mod.
- Another mod that rebuilds the same screens (the part picker, Change Weapon or Customize Weapon) may conflict. Switch the
  matching feature off in `settings.ini` to rule this mod out.

## Known limits
- **Gamepad:** the d-pad cannot reach the new search box and drop-downs yet; use the mouse and keyboard for them.
- **Esc:** UE4SS hotkeys do not stop the game from seeing the key, so Esc may also do the game's own Back. Set
  `EscKey = off` if that gets in the way.
- The first Customize Weapon page of a session does one short lookup (about a tenth of a second) to set itself up.

## Credits
- **Envian**: the mod's author.
- **ZC Unlocked** by SmexyXey (required).
- **UE4SS for Star Wars Zero Company** by Vercadi, built on **UE4SS** by its authors.
- **STAR WARS Zero Company** by Bit Reactor / Electronic Arts.

## Sources and legal
The mod draws the game's own widgets, fonts, colors and icons while the game runs; it ships no game files. STAR WARS Zero
Company © Electronic Arts / Bit Reactor. Star Wars © Lucasfilm Ltd. / Disney. This is a non-commercial, fan-made mod, not
affiliated with or endorsed by any of them.

Free to use in your own games and videos. Please check with me (Envian) first before re-uploading, modifying, or including any part of this mod in another mod.

## Changelog
- **0.4.1 (beta)**: bug-fix update. Fixed: the search box and drop-down now appear as soon as the customization screen
  opens; the category drop-down now always shows, and ZC Unlocked add-on armor gets its own categories.
- **0.4.0 (beta)**: first public release, as ZC Unlocked - UI Expansion Pack I: search, category drop-downs and smaller tiles
  in character customization; the Armory's Change Weapon list in a box above the tooltip; search and categories on the
  Customize Weapon page, with the lightsabers grouped by source game. Requires ZC Unlocked.
