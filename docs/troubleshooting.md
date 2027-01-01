# Troubleshooting and compatibility

## Quest pins or objective dots are missing

1. Run `/db version` and check that pfQuest can read the installed **Forever** edition of QuestieDB.
2. Open **Settings → Map**. Check **Map & Minimap Display**, the pin toggle for the affected map, and **Show Objective Dots** for that map.
3. Check the world map’s quest filter. Use **All Quests** to include the whole log, or check the quest in Blizzard’s quest log when using **Tracked Quests**.
4. In pfQuest **Map Options**, select **Restore Objective Dots** if you previously hid dots. If the area is unexplored, check **Hide Quest Pins in Unexplored Areas**.
5. For a missing available quest, check **Settings → Starters**, the map’s **Level Range**, and whether you’ve hidden the starter. Try searching for the quest by name in `/db show` to see which locations are recorded.

Dungeon navigation depends on the map and position data the Forever client exposes. Some instance maps can display a map image while pfQuest lacks the player position it needs for nearby pins or routes.

If the arrow says **Dungeon area**, it is using a Blizzard location because pfQuest has no recorded objective point for that quest. For example, *Mythology of the Titans* can point to the Scarlet Monastery grounds. The arrow can still guide you to the area while the map has no objective dot from pfQuest.

Quest objective dots can disappear when the objective is finished. To check recorded spawns separately, plot the creature in `/db show` or use its NPC ID. In Shen’dralas, `/db unit 11561` plots Undead Ravagers on the minimap near their recorded spawn points, even after you finish *Down the Scarlet Path*.

## Blizzard quest pins stay hidden in Mixed or Blizzard mode

Open Blizzard’s world map options and check **Quest Objectives**. Older pfQuest builds could leave this setting off. Selecting **Mixed** or **Blizzard** while it is off offers **Turn On** or **Keep Off**. Choose **Turn On** to restore the native pins.

## Quest Chain Browser is missing

Check **Settings → General → Enable Quest Chain Browser**. If the world-map tab works and the quest log shortcut is missing, also check **Show Quest Chain Shortcuts in Quest Log Rows**. You can open a quest directly by ID with `/db chain 783`. Saved browser pins return when you re-enable the browser.

## Creature loot preview is missing

Check **Show Drops on Creature Tooltips** under **Settings → Loot**, then check the minimum rate and the switches for unknown rates and Classic estimates. The first hover may take a moment while pfQuest indexes QuestieDB drops. In some dungeons, Forever withholds the creature ID from addons even out of combat, so the hover preview can be missing for a creature whose drops are recorded. Look it up in the database and use **Known Drops** from an available NPC search pin.

## A keybinding is missing or still active

Look for **pfQuest Forever** under **Options → Game → Keybindings**. If you just updated the addon, run `/reload` and reopen Options. Check **Current Binding** in **Settings → Advanced → Keybindings** to see both WoW and custom assignments. To remove a single action’s assignments, press **Clear** outside combat. **Reset Custom Keybindings** clears only the custom combos. Test action shortcuts with the chat box closed and while out of combat.

## Using other UI addons

### OpenMap

pfQuest can draw pins and routes on OpenMap’s stitched world map, including its alternate combat view. If you use **Blizzard Waypoints**, setting a waypoint may have to wait until combat ends. [OpenMap on CurseForge](https://www.curseforge.com/wow/addons/openmap)

### OpenMap MiniMap

Extended zoom integration works automatically with **OpenMap MiniMap 2.2.2 or later**. If pfQuest pins are missing at extended zoom, enable **Other Addons’ Icons** in OpenMap MiniMap, then check pfQuest’s minimap pin and category settings. The painted view shows pfQuest pins for your current zone. To report an issue, include the OpenMap MiniMap version and whether the pin appears at normal zoom. [OpenMap MiniMap on CurseForge](https://www.curseforge.com/wow/addons/openmap-minimap-the-openmap-companion)

OpenMap MiniMap’s built-in QuestieDB icons are optional. You can use them alongside pfQuest or turn off individual built-in categories if icons overlap. Keep **Other Addons’ Icons** enabled for pfQuest.

### shupaz ForeverQuestLog

Quest details use the classic **Show**, **Hide**, **Clean**, and **Reset** buttons by default. If you select the optional dropdown, look beside Search. **Shift-drag** moves it and **right-click** resets it. When shupaz replaces Blizzard’s map quest log, **Show Map** from the tracker quest popup opens the compact map beside the shupaz log. Enable **Show Database IDs** in pfQuest’s **General** settings to see quest IDs in shupaz quest-row tooltips.

### Kerzo Classic Quest Log

Kerzo supports the classic buttons and the optional dropdown. Right-click the dropdown to reset it to the toolbar above the quest text. If you use pfQuest’s optional collapsed-section filter, the tracker follows the log where you last changed a section. Opening or closing the Blizzard map keeps that choice. Each log keeps its own collapsed sections.

### EllesmereUI

Use one custom tracker at a time. To keep the pfQuest tracker, turn off **Enable EUI Quest Tracker** in EllesmereUI. To use EllesmereUI’s tracker with pfQuest’s map features, set pfQuest’s **Tracker Display** to **Blizzard**.

If a minimap drawer gets in the way of the pfQuest shortcut menu, `/db config` opens settings and `/db show` opens the database directly.

## Report an issue

Include the output of `/db version`, the addon versions involved, what you expected, and the shortest steps that reproduce it. For a map issue, include the quest name or ID, the zone and coordinates if available, the display mode, and whether it happens in combat. Screenshots and Lua errors help when available. [pfQuest Forever issues](https://github.com/rivi-s/pfQuest-Forever/issues)

When you’ve confirmed missing or incorrect QuestieDB data, include the quest, NPC, or object ID and the expected location in a QuestieDB report. [QuestieDB issues](https://github.com/Questie/QuestieDB/issues)

[Back to the README](../README.md) · [Settings and controls](settings-and-controls.md)
