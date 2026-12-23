# Commands

All commands start with `/guncore`. Commands marked **op** need operator permissions.

> [!TIP]
> Add `help` to any command or group to see its arguments, for example `/guncore kits help`.

## Everyone

| Command | What it does |
|---|---|
| `menu` | Opens the equipment and game menu (also the **M** key) |
| `stats [player]` | Opens your profile or another player's, online or offline. The console gets a printout |
| `help` | Lists the commands you can use |

## Menu permissions

| Everyone can | Only operators can |
|---|---|
| Choose equipment, teleport to a location, join a team, open profiles and leaderboards | Change the game mode and win condition, start, pause, end or reset a round, use the other admin buttons under **Game**, and change anything under **Settings** |

> [!NOTE]
> In Free For All there are no teams. An operator who joins a team switches the game to Team Deathmatch.

> [!TIP]
> On a singleplayer or LAN world, enable cheats to be an operator.

## Rounds (op)

| Command | What it does |
|---|---|
| `game <start\|end\|reset\|pause>` | Controls the current round |
| `mode <ffa\|tdm\|hostage>` | Sets the game mode |
| `mode_variant <time\|lives\|kills>` | Sets the win condition |
| `kill_only_lives <true\|false>` | Whether only deaths caused by a player cost a life |
| `kills\|lives\|deaths <add\|remove\|set> <player> <amount>` | Edits a player's round stats |
| `register_kill <victim> [killer]` | Registers a kill and a death. Without `killer`, the kill goes to whoever ran the command |
| `scoreboard` / `teams` | Prints current stats or team rosters |

## Equipment (op)

| Command | What it does |
|---|---|
| `equipment <kits\|builder>` | Switches the equipment mode. Not allowed during a round |
| `loadout_system <flexible\|rarity_score>` | Switches how loadouts are limited, see [Rarity Score](Equipment-Modes#rarity-score) |
| `mythics <true\|false>` | Enables or disables mythic items and kits |
| `same_equipment <true\|false>` | Allows the same item in several build-a-class slots |
| `announce_equipment <true\|false>` | Announces each player's selection in chat |
| `kits save <id>` | Saves your inventory, armor and offhand as a kit |
| `kits list` | Lists kit IDs |
| `kits give <id> [player]` | Gives a kit |
| `kits delete <id>` | Deletes a kit |

> [!WARNING]
> `kits save` replaces an existing kit with the same ID without asking.

## World and server (op)

| Command | What it does |
|---|---|
| `spawnpoint [player]` | Sets the spawnpoint, switches to survival and places bedrock underneath |
| `spawnpoint_all` | The same for every online player |
| `location add <map> <name> [<x> <y> <z>]` | Adds a location. Uses your position without coordinates (`~` works). Quote names with spaces |
| `world <gamerule> <true\|false>` | Sets a world gamerule and saves it |
| `world setup` | Resets gamerules to the defaults and applies them |
| `item_pickup <true\|false>` | Whether players can pick up items |
| `item_cleanup <true\|false>` | Removes dropped items and falling blocks on a timer |
| `clear_items` | Removes dropped items and falling blocks once |
| `getitemnbt` | Shows the held item's ID and NBT |
| `config_reload` | Reloads config from disk and refreshes menus |

> [!WARNING]
> `location add` rewrites the map's file. Keys that are not normal location fields are lost.

> [!NOTE]
> `getitemnbt` also prints the item's damage value on **1.12.2**. On **1.20.1**, click the NBT line to copy it.

## Dropping items

Items handed out by the equipment menu (not kit contents) can't be dropped while no round is running. During a round they can be thrown out.
