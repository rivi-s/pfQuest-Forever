# Settings and controls

Type `/db config` to open pfQuest Forever settings. **Quick Setup** offers pfQuest, Mixed, and Blizzard presets. You can also set the map and tracker displays independently.

## Choose a display mode

| Mode | Map & Minimap Display | Tracker Display |
| --- | --- | --- |
| **pfQuest** | Shows pfQuest quest pins and suppresses Blizzard’s quest overlays on the world map. | Shows the pfQuest tracker and hides the Blizzard tracker. |
| **Mixed** | Shows pfQuest pins alongside Blizzard quest markers. | Shows pfQuest quest rows and keeps other objectives, such as achievements, in Blizzard’s tracker. |
| **Blizzard** | Uses Blizzard’s quest markers. | Uses Blizzard’s tracker. |

Change the map mode under **Settings → Map → Map & Minimap Display**. Change the tracker mode under **Settings → Tracker → Tracker Display**. The database browser is available in all three modes.

## Choose which quests to show

Use the quest filter on the world map.

- **Tracked Quests** is the default. Check a quest in your quest log to show it in pfQuest.
- **All Quests** shows the full accepted quest log in the pfQuest tracker and plots available locations for those quests on the map. This works even when the quest log’s watch list is full.
- **Current Zone Only** limits the map display to the current zone. Click a quest in the pfQuest tracker to focus it.

Use **Show**, **Hide**, **Clean**, and **Reset** in the quest details in Blizzard, shupaz, or Kerzo. Turn off **Use Classic Quest Log Buttons** under **Settings → General** to use the dropdown there. **Show Quest Log Controls** turns the controls on or off.

Right-click a quest in the pfQuest tracker to open its quest popup. The popup uses the **pfQuest** dropdown, with actions including **Show on Map**, **Focus Quest**, and **Hide/Show Objective Dots**. **Shift-drag** the dropdown to move it and **right-click** it to reset its position.

To restore dots you hid earlier, open the pfQuest **Map Options** dropdown and choose **Restore Objective Dots**. It preserves your custom dot colors. Hidden available quest starters have a separate restore option.

## Browse quest chains and zones

- Select a quest and click the arrow tab on the world map or use the **Chain** shortcut in your quest log. `/db chain 783` opens a chain by quest ID. The browser docks beside the map when it fits and floats when space is tight.
- **Chain** shows prerequisites, follow-ups, and completion status. Skippable lead-ins appear as **[Optional]** under **Related quests**. Expand a branch to see more steps and hover a quest for its description and objectives.
- **Zone** groups quests into chains, puts chains you can act on first, and dims completed branches. Use **Settings → Starters → Zone Quest Browser** to filter by class, race, profession requirements, or season.
- Click **Plot** to save a quest’s pins on the map. You can plot several quests, and their pins stay after `/reload`. Click **Unpin** to remove one. **Ctrl-click** by default plots an unmet prerequisite and skips optional lead-ins.
- Under **Settings → General**, turn off **Show Quest Chain Shortcuts in Quest Log Rows** to hide those shortcuts. **Enable Quest Chain Browser** controls the whole browser and its pins. Re-enabling it restores your saved plots.

## Adjust pins and routes

- Use **Settings → Map** to enable world map or minimap pins, adjust objective dot sizes, and choose whether to hide quest pins in unexplored areas.
- Use **Settings → Starters** to enable **Show Available Quest Starters**, choose starter types, and set the level filter. On the map’s **Level Range** dropdown, select one difficulty color and use the arrow to switch between **And Higher** and **And Lower**. Select two colors to show the range between them.
- Under **Settings → Routes**, turn on **Show Quest Route**. Enable **Show Route on Minimap** or **Show Navigation Arrow** for the views you want, then choose which quest stops to include.
- When an active quest has no pfQuest objective locations, the navigation arrow can use a location from Blizzard when available. A **Dungeon area** destination can mark the grounds around a dungeon. This fallback is for the arrow only.
- Enable **Settings → Routes → Show Corpse Arrow While a Ghost** to navigate to your corpse. It works with the default Blizzard UI. After resurrection, the arrow resumes quest navigation if enabled.
- With **OpenMap MiniMap 2.2.2 or later**, keep **Other Addons’ Icons** enabled in OpenMap MiniMap. The extended view shows pfQuest pins and tooltips for your current zone, including enabled database categories and plotted searches. The painted route is a gold line to the same destination as the normal dotted route. [OpenMap MiniMap compatibility](troubleshooting.md#openmap-minimap)
- Under **Settings → General**, enable **Show Shared Party Quest Pins** to see party progress where Blizzard provides it. **Show Party Pins for Quests You Don’t Have** can show objectives learned from a party member’s target or a tooltip you hover. These pins can linger briefly after a target changes.

## Tracker, automation, and party chat

- Enable **Settings → Tracker → Hide Quests in Collapsed Quest Log Sections** to hide those rows from the pfQuest tracker. Expanding a section brings them back. Quest watches and map pins stay active. The tracker follows the log where you last changed a section, and each log keeps its own collapsed sections. Blizzard’s automatic zone changes preserve your manual choices.
- Under **Settings → Tracker**, opt in separately to **Automatically Accept Quests** and **Automatically Turn In Quests**. Hold **Shift** when opening a quest dialog to bypass either option. Choose your quest when the NPC offers other interactions. World-object offers, repeatable quests, quests with gold costs, and reward choices stay manual.
- Under **Settings → Tracker → Party Chat Announcements**, opt in separately to ready turn-ins, finished objectives, and remaining objectives. Finished objective messages can link items when available.

## Recipes and database

- Track a recipe from your profession window, then open **Recipes** in the pfQuest tracker. **Right-click** a recipe to open it or **Shift-right-click** to untrack it.
- Type `/db show` to search for quests, NPCs, objects, items, and vendors. Click a result to plot it. **Alt-click** to focus the map, **Shift-click** to link a supported result in chat, and **right-click** an item result to inspect it.

## Creature loot tooltips and Known Drops

- Under **Settings → Loot**, enable **Show Drops on Creature Tooltips**. The preview shows up to four drops by default. Set **Maximum Tooltip Drops** from 1 to 10, choose a minimum rate, and toggle unknown rates and labeled Classic estimates. The preview is off by default.
- Enable **Hold Shift for Expanded Drop List** to see up to 15 matching drops with the same rate filters. Release Shift to return to your usual limit. If you change the modifier in Advanced, the setting and tooltip hint show the new combo.
- **Alt+Shift-click** a rare mob pin by default to open the full **Known Drops** panel. To use this shortcut on ordinary NPC search pins, enable **Known Drops on NPC Search Pins**. The panel has its own filters. [Missing loot previews](troubleshooting.md#creature-loot-preview-is-missing)

## Customize shortcuts and keybindings

- Open **Advanced** from the bottom of pfQuest Settings. The **Modifiers** tab changes the keys you hold for actions such as expanding loot, dragging controls, or bypassing quest automation. Choose a modifier or enter a custom combo such as `Z+X+C`. Hold the listed keys together. **Reset Modifier Defaults** restores the original shortcuts.
- Open **Options → Game → Keybindings → pfQuest Forever** to assign standard WoW bindings for the database, tracker, journal, selected quest chain, navigation arrow, next route stop, or pfQuest settings.
- The **Advanced → Keybindings** tab shows the current WoW and custom assignments. To add an account-wide custom combo, type it in **Custom Combo** and press Enter. Custom combos accept up to three letters or digits with optional Ctrl, Alt, or Shift. Action shortcuts run outside combat, and WoW’s existing bindings still apply to the keys in a custom combo.
- **Clear** removes both the Blizzard binding and the custom combo for that action from their active settings. **Reset Custom Keybindings** clears all custom action combos and keeps Blizzard’s assignments. Opening the database by key leaves the search field blank and keeps your plotted pins.

[Back to the README](../README.md) · [Troubleshooting and compatibility](troubleshooting.md)
