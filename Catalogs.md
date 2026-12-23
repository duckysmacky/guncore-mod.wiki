# Catalogs

Catalogs define what players can pick. They are in `config/guncore/catalog/`.

There are two kinds:

- **Flat catalogs** (`kit-gadgets.json`, `armor.json`): one JSON array of entries.
- **Manifest catalogs** (`kits`, `primary-weapons`, `secondary-weapons`, `attachments`, `equipment`, `locations`): a manifest file such as `equipment.json`, plus a folder with one JSON array per catalog.

> [!WARNING]
> A file in a catalog folder is **ignored** unless the manifest lists it.

## Manifest format

```json
[
  {
    "catalog": "lethals",
    "enabled": true,
    "name": "Lethals",
    "icon": "minecraft:tnt",
    "description": ["&7Explosives and items made to kill"]
  }
]
```

This loads `equipment/lethals.json`. `name`, `icon` and `description` are optional.

## Common fields

Every entry has `enabled`, `name` and `descriptionLines`. Text supports `&` color codes. Set `enabled` to `false` to hide an entry without deleting it.

`rarity` is one of `common`, `uncommon`, `rare`, `epic`, `legendary`, `mythic`. **1.20.1** also has `secret`.

> [!NOTE]
> Invalid entries are skipped with a warning in the server log. Check the log if something is missing from the menu.

## Weapons

`primary-weapons/<category>.json` and `secondary-weapons/<category>.json`.

- Default primary categories: `assault_rifle`, `battle_rifle`, `dmr`, `lmg`, `smg`, `shotgun`, `sniper_rifle`, `special`.
- Default secondary categories: `pistol`, `melee`, `smg`, `shotgun`, `special`.

Primary guns go to hotbar slot 1, secondary guns to slot 2, with ammo above them. One gun can be in both.

By item ID (both versions):

```json
{
  "enabled": true,
  "name": "M4A1",
  "rarity": "rare",
  "gunItemId": "vicsmodernwarfare:m4a1",
  "ammoItemId": "vicsmodernwarfare:ammo_556x45",
  "ammoItemAmount": 90,
  "descriptionLines": ["&7A reliable assault rifle."]
}
```

| Field | Meaning |
|---|---|
| `gunItemId`, `ammoItemId` | Item registry IDs from your weapon mod |
| `ammoItemAmount` | How much ammo to give |
| `ammoNbtData` | Optional SNBT for the ammo, for example `"{Ammo:30}"` for a 30-round Modern Warfare Cubed magazine |
| `gunNbtData` | **1.20.1 only.** Optional SNBT for the gun |

**1.20.1:** Point Blank guns work with these fields, for example `pointblank:m4a1` and `pointblank:ammo556`.

**1.20.1:** TACZ guns have shorthand fields:

```json
{
  "enabled": true,
  "name": "Glock 17",
  "rarity": "common",
  "taczGunId": "tacz:glock_17",
  "taczFireMode": "SEMI",
  "taczAmmoId": "tacz:9mm",
  "ammoItemAmount": 32,
  "descriptionLines": ["&7The classic pistol."]
}
```

`taczFireMode` defaults to `SEMI`. Ammo fields can be left out for melee weapons.

> [!WARNING]
> The `tacz*` fields do nothing on **1.12.2**.

## Attachments

`attachments/<type>.json`. Default types: `sights`, `muzzles`, `foregrips`, `lasers`, `mounts`, `handguards`, `stocks`, `grips`, `receivers`, `conversions`, `magazines`, `skins`, `other`.

```json
{
  "enabled": true,
  "name": "ACOG Scope",
  "rarity": "rare",
  "itemId": "mw:acog",
  "compatibleWith": ["M4A1", "AK-47"],
  "descriptionLines": ["&74x magnified optic."]
}
```

> [!NOTE]
> `compatibleWith` is only shown in the tooltip. The mod does not check it.

**1.20.1:** attachments also accept `nbtData`, and TACZ attachments use `taczAttachmentId`:

```json
{
  "enabled": true,
  "name": "SRO Red Dot",
  "rarity": "uncommon",
  "taczAttachmentId": "tacz:sight_sro_dot",
  "descriptionLines": ["&7Compact reflex sight."]
}
```

## Equipment items

`equipment/<catalog>.json` (build-a-class) and `kit-gadgets.json` (kit mode) use the same format.

Default catalogs: `lethals`, `tacticals`, `gadgets`, `utility`, `consumables`, and on **1.20.1** also `perks`. To add your own, create the file and list it in `equipment.json`.

**1.12.2:**

```json
{
  "enabled": true,
  "name": "Rocket Launcher",
  "rarity": "epic",
  "itemId": "somemod:rocket_launcher",
  "itemAmount": 1,
  "damage": 0,
  "nbtData": "{Charged:1b}",
  "additionalItems": [
    { "id": "somemod:rocket", "amount": 8, "damage": 0, "nbtData": "{Type:\"he\"}" }
  ],
  "descriptionLines": ["&7Handle with care."]
}
```

**1.20.1:**

```json
{
  "enabled": true,
  "name": "Water Bucket",
  "rarity": "common",
  "itemId": "minecraft:water_bucket",
  "itemAmount": 1,
  "additionalItems": [
    { "id": "minecraft:bucket", "amount": 2 }
  ],
  "descriptionLines": ["&7A bucket filled with water."]
}
```

`nbtData` and `additionalItems` are optional.

> [!IMPORTANT]
> `damage` exists only on **1.12.2**, where it selects the item variant. On **1.20.1**, variants are separate item IDs and durability goes in `nbtData`.

## Armor

`armor.json`. Any piece can be left out.

```json
{
  "enabled": true,
  "name": "Iron Armor",
  "rarity": "common",
  "helmetItemId": "minecraft:iron_helmet",
  "chestplateItemId": "minecraft:iron_chestplate",
  "leggingsItemId": "minecraft:iron_leggings",
  "bootsItemId": "minecraft:iron_boots",
  "descriptionLines": ["&7The most basic armor."]
}
```

## Kit entries

`kits/<class>.json`. A kit entry is the menu button; its contents are in [kits.json](Kits).

```json
{
  "enabled": true,
  "name": "Hunter",
  "rarity": "common",
  "kitId": "hunter",
  "iconItemId": "minecraft:iron_sword",
  "variantIds": [],
  "descriptionLines": ["&7A balanced loadout."]
}
```

`kitId` is the `id` of a kit in `kits.json`. `variantIds` lists optional variants, given with `/guncore kits give <id>`.

## Maps and locations

`locations.json` lists the maps. `locations/<map>.json` lists the points on each map.

```json
{
  "enabled": true,
  "name": "Spawn",
  "coordinates": { "x": 0, "y": 80, "z": 0 },
  "descriptionLines": ["&7The main spawn point."]
}
```

`/guncore location add` writes these for you.
