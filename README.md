# pfQuest Forever

pfQuest Forever brings Shagu’s pfQuest to World of Warcraft: Forever. It adds quest pins to the world map and minimap, a quest tracker, route guidance, and a searchable in-game database.

This repository hosts the player guides and tracks bugs and feature requests.

- [Download pfQuest Forever on CurseForge](https://www.curseforge.com/wow/addons/pfquest-forever)
- [Report a bug or suggest a feature](https://github.com/rivi-s/pfQuest-Forever/issues)

## Installation

Install pfQuest Forever through the CurseForge app to get the required QuestieDB dependency automatically. For a manual install, download the Forever version of QuestieDB separately and place both addon folders directly inside the Forever client’s `Interface/AddOns` directory. [QuestieDB on CurseForge](https://www.curseforge.com/wow/addons/questiedb)

## Features

- See quest starters, objectives, and turn-ins on the world map and minimap. Adjust objective dot sizes separately for each map.
- Track quest progress, use quest items from the tracker, and choose which stops to include in your route.
- Search for quests, NPCs, objects, items, and vendors. Plot multiple results at once and save favorites.
- See shared quest progress on map pins when Blizzard provides party data. Enable **Show Shared Party Quest Pins** under **Settings → General**.
- Use pfQuest pins and routes with the optional OpenMap addon, including when it switches map views in combat. [OpenMap on CurseForge](https://www.curseforge.com/wow/addons/openmap)

## Player guides

- [Settings and controls](docs/settings-and-controls.md) covers display modes, quest filters, routes, the tracker, and the database browser.
- [Troubleshooting and compatibility](docs/troubleshooting.md) covers missing pins, Blizzard’s Quest Objectives setting, and common addon combinations.

## In-game commands

| Command | What it does |
| --- | --- |
| `/db` | Lists available commands |
| `/db show` | Opens the database browser |
| `/db config` | Opens settings |
| `/db tracker` | Toggles the quest tracker |
| `/db version` | Shows your pfQuest Forever and QuestieDB versions |

## Reporting an issue

Include the output of `/db version`, what happened, what you expected, and the steps to reproduce it. For a quest or map issue, include the quest name or ID, the zone, and whether OpenMap was enabled. Screenshots and Lua errors are welcome.

If you’ve confirmed the issue is missing or incorrect quest data, report it to QuestieDB. If you’re unsure, open an issue here and we’ll take a look. [pfQuest Forever issues](https://github.com/rivi-s/pfQuest-Forever/issues) · [QuestieDB issues](https://github.com/Questie/QuestieDB/issues)

## Credits

- **Shagu** created the original pfQuest. **txtsd** ported it to the Wrath client. [Original pfQuest](https://github.com/shagu/pfQuest) · [txtsd](https://github.com/txtsd)
- **Bennylavaa** contributed major map and questing features to the Turtle fork that helped shape pfQuest Forever. [Turtle fork](https://github.com/rivi-s/pfQuest-turtle)
- **QuestieDB contributors** provide and maintain the quest and location data. [QuestieDB](https://github.com/Questie/QuestieDB)
