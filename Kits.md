# Kits

A kit is a saved set of items given in one click. Kits need two things:

1. The **contents** in `config/guncore/kits.json`.
2. A **menu entry** in `catalog/kits/<class>.json`, see [Kit entries](Catalogs#kit-entries).

## Make a kit in game

1. Arrange your inventory, armor and offhand as the kit should be.
2. Run `/guncore kits save hunter`.
3. Add an entry with `"kitId": "hunter"` to a kit catalog.
4. Run `/guncore config_reload`.

Empty slots are not saved.

## kits.json

A JSON array, one object per kit. IDs must be unique.

> [!WARNING]
> `/guncore kits save` and `delete` rewrite the whole file. Comments and unknown keys are lost.

**1.12.2:**

```json
[
  {
    "id": "hunter",
    "inventory": {
      "0:1": { "id": "minecraft:iron_sword", "amount": 1 },
      "0:2": { "id": "minecraft:bow", "amount": 1, "nbtData": "{ench:[{id:48s,lvl:2s}]}" },
      "1:2": { "id": "minecraft:arrow", "amount": 32 },
      "0:9": { "id": "minecraft:wool", "amount": 64, "damage": 14 }
    },
    "armor": {
      "helmet": { "id": "minecraft:leather_helmet", "amount": 1 }
    },
    "offhand": { "id": "minecraft:shield", "amount": 1 }
  }
]
```

**1.20.1:**

```json
[
  {
    "id": "hunter",
    "inventory": {
      "0:1": { "id": "minecraft:iron_sword", "amount": 1 },
      "0:2": { "id": "minecraft:bow", "amount": 1, "nbtData": "{Enchantments:[{id:\"minecraft:power\",lvl:2s}]}" },
      "1:2": { "id": "minecraft:arrow", "amount": 32 },
      "0:9": { "id": "minecraft:red_wool", "amount": 64 }
    },
    "armor": {
      "helmet": { "id": "minecraft:leather_helmet", "amount": 1 }
    },
    "offhand": { "id": "minecraft:shield", "amount": 1 }
  }
]
```

> [!IMPORTANT]
> NBT syntax differs between the versions. Don't copy `nbtData` from one to the other: use `/guncore getitemnbt` on the version you play.

- Inventory keys are `"<line>:<column>"`. Line `0` is the hotbar, `1` is the row right above it, `3` is the top row. Columns go from `1` (left) to `9` (right).
- `armor` accepts `helmet`, `chestplate`, `leggings` and `boots`.
- `inventory`, `armor` and `offhand` are all optional. Slots a kit doesn't define stay as they are, unless `kitsOverrideInventory` is on in [config.json](Configuration#configjson).
- Invalid slots and unknown item IDs are logged on load and skipped.
