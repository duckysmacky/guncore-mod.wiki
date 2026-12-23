# Configuration

All config lives on the **server**, in `config/guncore/`. Files are created with example content on the first start. Clients receive what they need over the network and never read local files.

```
config/guncore/
|-- config.json             mod behaviour (file only)
|-- settings.json           game, world and equipment settings (also edited in game)
|-- kits.json               kit contents, see Kits
|-- stats.db                player profiles, written by the mod
|-- menus/
|   `-- equipment_slots.json    build-a-class presets
`-- catalog/                what players can pick, see Catalogs
```

After editing files, run `/guncore config_reload` or restart.

> [!TIP]
> Each version has an example config taken from a real server: [1.12.2](https://github.com/duckysmacky/guncore-mod/tree/1.12.2/example_config), [1.20.1](https://github.com/duckysmacky/guncore-mod/tree/1.20.1/example_config). They reference many other mods, so copy them only if you install those mods too. The item IDs show which ones.

## config.json

Options for how the mod behaves. Missing or invalid values are filled in on load.

| Key | Meaning |
|---|---|
| `kitsOverrideInventory` | Whether giving a kit clears the inventory, armor and offhand first. Default `false`: only the kit's slots are overwritten |
| `sameItemDetection` | How two catalog entries are judged to be the same item. Default `item` |
| `allowSameItemsInSlot` | Whether matching items from several catalogs are all listed in one build-a-class slot. Default `false`: only the first is kept |

> [!WARNING]
> With `kitsOverrideInventory` set to `true`, giving a kit deletes everything the player carries.

`sameItemDetection` values (all but `catalog` ignore which catalog the entry is in):

| Value | Entries match when they have |
|---|---|
| `item` | The same `itemId` and `nbtData` (and `damage` on 1.12.2) |
| `name` | The same `name`, ignoring case |
| `exact` | The same `name`, `rarity`, `itemId`, `itemAmount`, `nbtData`, `additionalItems` (and `damage` on 1.12.2) |
| `catalog` | The same catalog and `name` |

## settings.json

Game settings. Missing values are filled with defaults.

> [!WARNING]
> The mod rewrites this file whenever a setting changes in game or by command. After editing it by hand, run `/guncore config_reload` **before** you change any setting in game, or your edit is overwritten.

### Game

| Key | Meaning |
|---|---|
| `game.mode` | `FFA`, `TDM` or `HOSTAGE` |
| `game.variant` | Win condition: `TIME`, `LIVES` or `KILLS` |
| `game.killOnlyLifeLoss` | Whether only player kills cost a life |
| `game.ffa`, `game.tdm`, `game.hostage` | `roundLengthSec`, `startingLives`, `killTarget` for each mode |
| `game.statsByUsername` | Stores lifetime stats by username instead of account UUID. Default `false` |

The per-mode values can also be set in **Settings -> Game**: click a value and type the new number in chat (round time in minutes, or `cancel`).

> [!NOTE]
> `statsByUsername` helps when the same players join both online-mode and offline-mode servers. Restart after enabling it, so existing stats are merged by name. Turning it off does not split them again.

### Equipment

| Key | Meaning |
|---|---|
| `equipment.mode` | `kits` or `builder` |
| `equipment.loadoutSystem` | `flexible` or `rarity_score` |
| `equipment.rarityPreset`, `equipment.rarityPresets` | Rarity Score presets, see [Rarity Score](Equipment-Modes#rarity-score) |
| `equipment.buildPreset` | Active preset from `menus/equipment_slots.json` |
| `equipment.mythicsEnabled` | Whether mythic items and kits can be picked |
| `equipment.announceEquipment` | Whether selections are announced. Default `true` |
| `equipment.maxAttachments` | Attachments per player. Default `3` |
| `equipment.allowSameEquipment` | Whether one item can fill several build-a-class slots. Default `false` |

### World

| Key | Meaning |
|---|---|
| `world.itemPickup` | Whether players can pick up items. Default `true` |
| `world.itemCleanup` | Removes dropped items and falling blocks on a timer. Default `false` |
| `world.itemCleanupIntervalSec` | Timer interval in seconds. Default `30` |
| `world.gamerules` | Gamerules, applied on server start and on reload |

> [!NOTE]
> `keepInventory` is always `true` and can't be changed.
