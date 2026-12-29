# ZC Unlocked UI Expansion Pack 0.6.2 (beta)

**A UI expansion that gives STAR WARS Zero Company's customization screens search, filters and a cleaner
Armory.** The character part picker gets a FILTERS column with sources and armor categories, a name search and a
compact 4-column grid. The Armory's Change Weapon list gets its own box above the tooltip, and the Customize Weapon page
gets search and categories, with the lightsabers grouped by the game they come from. The Load screen gets playthrough
categories, save snapshots and a MOD SETTINGS page for your installed SDK mods, and the Change Specialization page keeps
its card rows inside their frames. Out of the box it uses the Mod Command theme; the game's own look and two more themes are one
line in `settings.ini`.

- Version 0.6.2 **beta** (the MOD SETTINGS page, the new customization layout and a redesigned Load screen), for game
  build 201250 (Steam).
- Author: Envian. Internally the ZC Ultimate UI Mod (folder `ZCUltimateUI`). A UE4SS Lua mod plus a small texture pak
  (`ZCUltimateUI_Textures_P`) for its frames; it replaces no game files.
- **ZC Unlocked is optional.** "ZC Unlocked" in the name is branding: the mod runs on its own. When ZC Unlocked is
  installed, its menu lists the mod and ZC Unlocked's add-on packs get their own categories.

**This is a beta.** Expect rough edges, especially in the features new in 0.6.0 (the MOD SETTINGS page and the new
customization layout). If something looks wrong, switch that feature off in `settings.ini` (see Settings) and send me
`ue4ss\ZCUltimateUI.log`.

## What you get
**Character customization** (the main menu's Character Databank, and the Den):
- **New layout (new in 0.6.0):** the whole UI sits in the left third of the screen, so the character gets the rest. The
  part panel shows **4 columns** of 64 px tiles, and a **FILTERS** column on its left lists the sources (All, Stock and
  one row per armor mod, with counts) and the armor categories, always open. It replaces the two drop-downs. Under the
  search box, chips show the filters in use, with **CLEAR** and a result count. The item card on the right shows only
  the item's name. When a page cannot be resized this way, the mod keeps the wider panel with its drop-downs and moves
  it to the left. `[PartPicker] Layout = classic` brings back the 0.5 layout, and `TooltipNameOnly = off` the game's
  full item card.
- **Category drop-down** (the classic layout): right of the panel. It lists **All**, **Stock** and **one category per installed armor mod**, each
  shown by the pack's title with its part count (for example the ZC Unlocked - Armor Expansion Pack I sets: Battlefront II
  Armor, Fallen Order Armor (JFO), Clone Legion Armor (Stock), Squadrons Armor, Jedi Survivor Armor, Vader Armor, Nadayukie
  Armor). Category and search work together, and the category is remembered per
  slot for the session.
- **Search:** a search box above the parts. Type part of a name (`clone`, `helmet`) or a mod's name (`jfo`); every word must
  match. The **X** clears it, and so does Esc while you are typing.
- **Tile size:** 64 px tiles on every page, 4 per row in the new, narrower layout and 6 in the classic one. The game uses
  large tiles (4 per row) on pages without sub-tabs and 64 px tiles on pages with them.
- **"None" stays in every category:** the empty tile and the game's own "no part" choices (No Helmet, no hair, and so on)
  stay at the top of every category and every search.
- **Armor categories (new in 0.5.0):** a second drop-down, **CATEGORIES**, under the source drop-down on armor pages. It is
  a checkbox list of Faction, Role, Era, Legion, Environment and Character (for example Empire, Clone Trooper, Phase 1,
  501st, Snow). Tick several to narrow the list: a part must carry every ticked category. It works with the source
  drop-down and the search, and the search also matches category names (`phase 1`, `501st`). It covers the parts of the
  Envian armor packs.
- Hotkeys (changed in 0.6.0, none uses Ctrl now): **Alt+Left / Alt+Right** step through the categories, **Alt+0** to
  **Alt+9** pick a FILTERS source row, and **Alt+Backspace** clears every filter. `[Hotkeys]` in `settings.ini` sets
  each key.
- The first open of the customization screen in a session is quicker: the mod spreads its setup over several frames.

**Armory, Change Weapon:**
- The weapon list on the left sits in a **framed box that ends just above the weapon tooltip**, and it scrolls inside the
  box with its own scrollbar. With big weapon packs installed, no weapon sits behind the tooltip anymore.

**Armory, Customize Weapon (MODEL tab):**
- **Search** above the model list, and a **category drop-down** beside it: **All**, **Stock**, and **one per weapon mod**.
- **Lightsabers by source game:** the ZC Ultimate Saber Weapon Pack's sabers are split into **Battlefront II**,
  **Jedi: Fallen Order**, **Jedi: Survivor** and the pack's other (community) sabers.
- The weapon's own default model stays in every category, and the equipped model stays selected.

**Load screen (new in 0.5.0)**, in the main menu and in game:
- **Playthrough categories:** the left column lists categories (Default, Manual Saves, then your own, with counts). Click
  one to open it and pick a save. The middle shows a big picture of the save, its details (location, cycle, date, time,
  campaign, Ironman) and LOAD / DELETE buttons, which always ask you to confirm first. Double-click a save to load it (it
  asks too). The game's own save list keeps working underneath, so Enter, Delete and the gamepad buttons act on the save
  you picked; Enter and the gamepad button load at once, as in the game. Your categories are kept in
  `ue4ss\Mods\ZCUltimateUI\playthroughs.json` on this PC only (not Steam Cloud); your .sav files are never touched.
- **Save snapshots:** at each manual save the mod takes a head portrait and a full-body picture of your lead character
  Hawks, and the Load screen shows them beside the save's screenshot. Older saves and autosaves show none. The pictures
  are PNG files in `ue4ss\Mods\ZCUltimateUI\snapshots` (about 1 MB per save; delete them whenever you like; pictures of
  deleted saves stay until you do). Expect a short hitch just after a manual save.
- **A cleaner design (new in 0.6.0):** every panel lines up on one spacing grid with one set of text sizes, a save row
  shows its name first with the date and time in a column on the right, and the details card is easier to read.
  `[Playthroughs] DateSide = left` puts the date first again.
- **MOD SETTINGS page (new in 0.6.0):** a MOD SETTINGS button on the Load screen toolbar opens a page with the player
  options of every installed ZCSDK mod that has any, one section per mod: ON / OFF switches, lists and number steppers
  (for example the saber pack's "Unlock all crystals"). A change is saved at once to that mod's own `settings.ini`; only
  the changed line is touched, and a missing file is made from the mod's `settings.default.ini`. Rows say when a change
  applies after a restart, at the next HQ load or at the next mission. BACK returns to your saves. With ZC Unlocked in use, an option it holds
  a value for in its own menu is read-only here ("Set in ZC Unlocked's menu"), because its value wins; without ZC
  Unlocked every row can be changed. The mod reads the SDK mods' manifest files as plain data and never runs them.
  `[ModSettings] Enabled = 0` removes the button.

**Change Specialization page (new in 0.5.0):** the spec abilities list and the spec panel stay in the left third of the
screen, with a clear gap before the spec options on the right. Since 0.6.0 the three card rows (the talent abilities,
Spec 1 and Spec 2) sit inside their frames with even padding, and a row with more cards than fit scrolls (mouse wheel or
the left / right keys, with a gray scrollbar inside the frame) instead of running into the abilities. Cards keep their
size; `[SpecPage] FitOptions = scale` makes them shrink instead. `[SpecPage]` also sets the column width and the gap.

**Tactical action wheel (new in 0.5.1):** the stock wheel shows at most 4 class abilities and drops the rest. The mod
raises the class slice to 10 buttons (`[Wheel] ClassButtons`, 4 to 12) and narrows the arcs so the whole wheel still fits.
Class buttons 5 and up are picked with the mouse or the stick; the number keys still reach class abilities 1 to 4. When
the ZCSDK Runtime's loader (1.8.44 or newer) is installed with its own wheel fix on, the mod stands aside.
`[Wheel] Mode = off` leaves the wheel as the game builds it.

**Themes (new in 0.5.0):** `[Theme] Theme` in `settings.ini` sets one look for every screen the mod draws:
- `modcommand`: dark glass, holo-blue accents and cut corners (what ships switched on since 0.6.0);
- `default`: the game's own buttons, fonts and colors;
- `modcommandx`: gunmetal, armor green and ochre gold;
- `redline`: near-black blue, thin warm-white outlines and a red accent, all four corners cut.
A `[Theme.<name>]` section changes any theme's colors; the file lists the color names.

With the ZC Unlocked expansion packs and the blaster and saber packs installed, hundreds of parts and weapons stay easy to
find. The expansion also works without any of them.

## Requirements
- STAR WARS Zero Company on **Steam**, game build 201250.
- **UE4SS for Star Wars Zero Company 3.0.1** ([Nexus mod 9](https://www.nexusmods.com/starwarszerocompany/mods/9), by
  Vercadi): required. Install it first.
- **Optional: [ZC Unlocked](https://www.nexusmods.com/starwarszerocompany/mods/34)** by SmexyXey. This mod does not need
  it. With ZC Unlocked 1.4.73 or newer installed, the ZC Unlocked menu lists this mod, and ZC Unlocked's add-on packs get
  their own categories.
- **Optional: the ZCSDK Runtime** (https://github.com/EnvianMods/ZCSDK-Runtime-Release). This mod does not need it. When the
  Runtime is installed, its loader's log lists every installed SDK mod, so each mod gets its own named category and the
  MOD SETTINGS page lists their options. Without it,
  every Envian pack still shows its name, and any other mod's parts are grouped by their mod's folder, or under Other Mods
  when they have no clear folder.

## Install
The expansion has **two parts**, and the zip holds both in their game folders:
- the UE4SS mod folder `SWZeroCompany\Binaries\Win64\ue4ss\Mods\ZCUltimateUI\`: the scripts, `settings.ini`,
  `enabled.txt`, `modinfo.json` (its name and version for Mod Command) and `addon.ini` (its optional entry in the ZC
  Unlocked menu);
- the texture pak `SWZeroCompany\Content\Paks\~mods\ZCUltimateUI_Textures_P.pak` (with its `.ucas` and `.utoc`), which the
  game loads at startup. It draws the frames of the styled themes. Without it the mod still works and draws flat frames.

Install UE4SS first: install [UE4SS for Star Wars Zero Company](https://www.nexusmods.com/starwarszerocompany/mods/9) as its
page describes, so `dwmapi.dll` and a `ue4ss` folder sit next to `SWZeroCompany.exe` in `SWZeroCompany\Binaries\Win64\`.

Then this expansion, either way (the game closed):
- **Mod Command:** install `ZCUltimateUIMod_v0.6.2.zip` as the main file. Mod Command makes two entries from it: the mod
  folder goes to `ue4ss\Mods\ZCUltimateUI\` and the texture pak goes to `Content\Paks\~mods`. Keep both switched on.
- **By hand:** extract `ZCUltimateUIMod_v0.6.2.zip` into the game's install folder, the one that holds the `SWZeroCompany`
  folder (for Steam usually `steamapps\common\Star Wars Zero Company`). Let it merge with the folders already there, so
  that you have both `SWZeroCompany\Binaries\Win64\ue4ss\Mods\ZCUltimateUI\Scripts\main.lua` and
  `SWZeroCompany\Content\Paks\~mods\ZCUltimateUI_Textures_P.pak` (plus `.ucas` and `.utoc`). The `~mods` folder is created
  if you do not have one yet. Do **not** extract it into `Win64` or `ue4ss\Mods`.

Start the game. The mod's `enabled.txt` makes UE4SS load it. If your `ue4ss\Mods\mods.txt` has a line `ZCUltimateUI : 0`,
change the 0 to 1 or delete that line. If you use ZC Unlocked, its menu also lists the expansion; that entry is only a
listing, and the mod runs the same with or without ZC Unlocked.

**Check it worked:** the part picker shows the FILTERS column, the search box and 4 tiles per row. If nothing changes, check
`SWZeroCompany\Binaries\Win64\ue4ss\ZCUltimateUI.log`.

**Updating:** install the new zip the same way. If you installed an older version by hand, delete
`050_ZCA_ZCUltimateUI_P.pak`, `.ucas` and `.utoc` from `ue4ss\Mods\ZCUltimateUI\`: since 0.5.0 the textures live in
`~mods`. Updating replaces `settings.ini`, by hand or with Mod Command, so note your own changes first. Your
save categories and snapshots stay. (0.5.0 adds `[Theme]` and
`[Playthroughs]` and drops `[Gate]`; 0.5.1 adds `[Wheel]`; 0.6.0 adds `[ModSettings]`, `[Hotkeys]` and
`[PartPicker] Layout` / `TooltipNameOnly`.)

**Uninstall:** remove both entries in Mod Command, or with the game closed delete the folder
`SWZeroCompany\Binaries\Win64\ue4ss\Mods\ZCUltimateUI` and the three files `ZCUltimateUI_Textures_P.pak`, `.ucas` and
`.utoc` from `SWZeroCompany\Content\Paks\~mods`. The zip also puts a small `modinfo.json` there (the pak's name for Mod
Command); the game ignores it, and you can delete it too.
The mod saves nothing in your game saves, so nothing else changes. Deleting the folder also deletes your save categories
(`playthroughs.json`) and snapshots; copy them first if you want to keep them.

## Settings
`ue4ss\Mods\ZCUltimateUI\settings.ini` is read once when the game starts, and every line in it is explained in the file.
- **Kill switches.** Each of the seven features can be switched off on its own; `off` leaves that screen exactly as the game
  draws it:
  - `[PartPicker] Enabled = off`: character customization stays stock.
  - `[Armory] Enabled = off`: the Change Weapon list stays stock.
  - `[Weapons] Enabled = off`: the Customize Weapon page stays stock.
  - `[Playthroughs] Enabled = off`: the Load screen stays stock. `Snapshots = off` stops the save pictures.
  - `[SpecPage] Enabled = off`: the Change Specialization page stays stock.
  - `[Wheel] Mode = off`: the tactical action wheel stays stock.
  - `[ModSettings] Enabled = 0`: no MOD SETTINGS button, and the mod never writes another mod's settings file.
- `[Theme] Theme`: `default`, `modcommand`, `modcommandx` or `redline` (see What you get).
- `[PartPicker] Layout`: `v2` (the new layout with the FILTERS column, the default) or `classic` (the 0.5 layout with the
  drop-downs). `TooltipNameOnly = off` shows the game's full item card.
- `[PartPicker] ArmorCategories`: `off` hides the CATEGORIES drop-down; `CategoryPersist = on` keeps the ticks when you
  change slot.
- `[PartPicker] TileSize`: 64 by default; `0` keeps the game's tile size.
- `[PartPicker] Categories` / `Search` (and `[Weapons] Categories` / `Search`): switch the drop-down or the search box off.
- `[PartPicker] SearchPersist = on`: keep the search when you change slot.
- `[PartPicker] HideSingle` / `[Weapons] HideSingle`: `on` hides the drop-down (not the FILTERS column) on pages that only hold stock parts. Off by
  default since 0.4.1: the drop-down always shows, even when it only lists All and Stock.
- `[PartPicker] Hotkeys` / `EscKey`: switch the category keys and the Esc key off.
- `[Hotkeys]`: every key of the mod (Alt+Left / Alt+Right, Alt+0..9, Alt+Backspace by default). Avoid the keys the
  game itself uses; the file lists them.
- `[Names]` and `[WeaponNames]`: your own names for the categories, e.g. `SWBF2_Armour = Battlefront II`. `[Names]` also
  takes a folder path or a folder name, to give another mod its own category, e.g. `/Game/Customizations = Aftermath`.
- `[Layout] ListMaxRows` / `ListScroll`: how many rows the drop-down list shows before it scrolls (10), and `off` for the
  0.4.0 columns instead.
- `[SourceTags]`: which name tags, such as "(JFO)", put a lightsaber into which source-game category.
- `[PartPicker] LogLevel`: 0 for a short log, 2 for a detailed one when you report a problem.

## Compatibility
- **ZC Unlocked:** optional. The mod runs with or without it. With it, the mod only changes which items a list shows, so
  ZC Unlocked's own list fixes keep working.
- **ZC Unlocked expansion packs** (such as Armor Expansion Pack I): each gets its own category. They are not required.
- **The ZCSDK Runtime's loader and its ROWFIX:** unchanged. The loader works the same with or without this mod; this mod only
  adds to the screens and never takes over anything the loader does.
- **Without the ZCSDK Runtime:** works (see Requirements).
- **Every armor and weapon mod** gets its category automatically; nothing has to be set up per mod.
- Another mod that rebuilds the same screens (the part picker, Change Weapon or Customize Weapon) may conflict. Switch the
  matching feature off in `settings.ini` to rule this mod out.

## Known limits
- **Gamepad:** the d-pad cannot reach the search box, the FILTERS column and the drop-downs yet; use the mouse and keyboard for them.
- **Esc:** UE4SS hotkeys do not stop the game from seeing the key, so Esc may also do the game's own Back. Set
  `EscKey = off` if that gets in the way.
- The first Customize Weapon page of a session does one short lookup (about a tenth of a second) to set itself up.

## Credits
- **ZC Unlocked** by SmexyXey (optional).
- **UE4SS for Star Wars Zero Company** by Vercadi, built on **UE4SS** by its authors.
- **STAR WARS Zero Company** by Bit Reactor / Electronic Arts.

## Sources and legal
The mod draws the game's own widgets, fonts, colors and icons while the game runs; it ships no game files. STAR WARS Zero
Company © Electronic Arts / Bit Reactor. Star Wars © Lucasfilm Ltd. / Disney. This is a non-commercial, fan-made mod, not
affiliated with or endorsed by any of them.

Free to use in your own games and videos. Please check with me (Envian) first before re-uploading, modifying, or including any part of this mod in another mod.

## Changelog
- **0.6.2 (beta)**: bug-fix update. Fixed: a freeze on the Load screen, a possible crash when pressing the mod's hotkeys, overwritten saves losing
  their category, and the part list jumping to the top after equipping. Locked or damaged settings files are never
  overwritten. LOAD and double-click ask you to confirm first. More armor parts have categories.
- **0.6.1 (beta)**: fixed the redesigned Load screen and its MOD SETTINGS button never appearing on some PCs.
- **0.6.0 (beta)**: new MOD SETTINGS page on the Load screen for the player options of your installed SDK mods. New
  customization layout: a FILTERS column with sources and categories, filter chips with CLEAR and a result count, 4
  columns of tiles and a name-only item card. A redesigned Load screen. The Change Specialization card rows sit inside
  their frames and scroll when they hold more cards than fit. The hotkeys moved from Ctrl to Alt and can be set in
  `[Hotkeys]`. The first open of the customization screen is quicker.
- **0.5.1 (beta)**: the tactical action wheel shows up to 10 class abilities (it dropped all past 4). Fixed: going back
  to the Style tab from a color tab lost the source you had picked.
- **0.5.0 (beta)**: feature update for game build 199049. New: themes, armor categories, playthrough categories and save
  snapshots on the Load screen, a tidier Change Specialization page. The texture pak moved to `Content\Paks\~mods` as `ZCUltimateUI_Textures_P`. ZC Unlocked
  is now optional. Fixed: the source drop-down could stay empty and grayed out. (Includes the fixes first staged as 0.4.2,
  which was never released on its own.)
- **0.4.1 (beta)**: bug-fix update. Fixed: the search box and drop-down now appear as soon as the customization screen
  opens; the category drop-down now always shows, and ZC Unlocked add-on armor gets its own categories.
- **0.4.0 (beta)**: first public release, as ZC Unlocked - UI Expansion Pack I: search, category drop-downs and smaller tiles
  in character customization; the Armory's Change Weapon list in a box above the tooltip; search and categories on the
  Customize Weapon page, with the lightsabers grouped by source game. Requires ZC Unlocked.
