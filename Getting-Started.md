# Getting Started

## 1. Install

1. Install Forge for your Minecraft version on the server and on every client.
2. Download the Guncore jar that matches that version.
3. Put it in the `mods` folder on the server and on every client.
4. Add the weapon mods you want to use.

## 2. Start the server once

The first start creates `config/guncore/` with example files. The examples use only vanilla items, so the mod works before you set anything up.

Open the menu in game with **M** or `/guncore menu`.

> [!NOTE]
> All config is on the **server**. Players never edit config files: the server sends them what they need.

## 3. Add your guns

Hold a gun and run `/guncore getitemnbt` to see its item ID and NBT. Then add it to a weapon catalog, for example `config/guncore/catalog/primary-weapons/assault_rifle.json`. The file is a JSON array of entries.

**1.12.2** (Vic's Modern Warfare IDs):

```json
[
  {
    "enabled": true,
    "name": "M4A1",
    "rarity": "rare",
    "gunItemId": "vicsmodernwarfare:m4a1",
    "ammoItemId": "vicsmodernwarfare:ammo_556x45",
    "ammoItemAmount": 90,
    "descriptionLines": ["&7A reliable assault rifle."]
  }
]
```

**1.20.1** (TACZ IDs):

```json
[
  {
    "enabled": true,
    "name": "Glock 17",
    "rarity": "common",
    "taczGunId": "tacz:glock_17",
    "taczAmmoId": "tacz:9mm",
    "ammoItemAmount": 32,
    "descriptionLines": ["&7The classic pistol."]
  }
]
```

Apply the change with `/guncore config_reload`. No restart is needed.

> [!WARNING]
> An entry with a missing required field is skipped. If a gun does not show in the menu, check the server log.

## 4. Add map locations

Stand where players should appear and run:

```
/guncore location add default "Blue spawn"
```

Players teleport there from the **Locations** menu.

## 5. Pick the equipment mode

- `/guncore equipment builder` (default): each player builds a loadout slot by slot.
- `/guncore equipment kits`: each player picks a premade kit. To make one, see [Kits](Kits).

See [Equipment Modes](Equipment-Modes).

## 6. Run a round

1. Pick a game mode: `/guncore mode <ffa|tdm|hostage>`.
2. Pick a win condition: `/guncore mode_variant <time|lives|kills>`.
3. In team modes, each player joins a team in the menu under **Game**. Only operators can use the other buttons there, see [Menu permissions](Commands#menu-permissions).
4. Players choose equipment under **Equipment**.
5. Stand everyone at their spawn and run `/guncore spawnpoint_all`.
6. Start with `/guncore game start`.

Round length, lives and kill target are under **Settings -> Game** in the menu.

> [!WARNING]
> `/guncore spawnpoint` and `spawnpoint_all` place a bedrock block under the player and switch them to survival.

> [!NOTE]
> `/guncore game end` saves player stats. `/guncore game reset` discards the round without saving.
