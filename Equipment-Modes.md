# Equipment Modes

Switch with `/guncore equipment <kits|builder>`. The **Equipment** button in the menu follows the active mode.

| Mode | Players pick |
|---|---|
| `builder` (default) | Primary weapon, secondary weapon, attachments, armor, and the slots of the active preset |
| `kits` | A kit, primary weapon, secondary weapon, attachments and a gadget |

In build-a-class, **Restore selection** gives back everything you picked (for example after a round) and **Reset selection** removes it.

> [!NOTE]
> Equipment can't be changed while a round is running. Paused and not-started rounds are fine.

Every selection list has **Deselect** and **Select random** buttons. Deselecting a kit empties the kit's slots and gives back your weapons, gadget and attachments.

## Build-a-class presets

`menus/equipment_slots.json` defines the equipment slots. Each preset lists as many slots as you need, and the menu adds pages for them.

```json
{
  "default": [
    { "type": "catalog", "catalogs": ["lethals"] },
    { "type": "catalog", "catalogs": ["tacticals"] },
    { "type": "catalog", "catalogs": ["utility", "consumables"], "max": 2 },
    { "type": "flex" },
    {
      "type": "items",
      "name": "Base items",
      "items": [
        { "enabled": true, "name": "Cooked Beef", "itemId": "minecraft:cooked_beef", "itemAmount": 64, "descriptionLines": [] }
      ]
    }
  ]
}
```

| Slot type | Contents |
|---|---|
| `catalog` | One or more equipment catalogs |
| `flex` | All enabled equipment catalogs |
| `items` | A fixed list given with one button, without `rarity` or `additionalItems` |

Optional for any slot:

| Key | Meaning |
|---|---|
| `name`, `icon`, `description` | Override the button's look |
| `max` | How many items can be picked in the slot. Default `1` |

The active preset is `equipment.buildPreset` in `settings.json`, or pick it in **Settings -> Equipment**.

> [!WARNING]
> Switching presets resets every player's selection. It isn't allowed during a round.

> [!NOTE]
> The same item can't be picked in two slots unless `equipment.allowSameEquipment` is on. What counts as the same item is set by `sameItemDetection` in [config.json](Configuration#configjson).

### Where items go

- Slots 1-7 start in hotbar columns 3-9. Slots 8-14 start one row higher, and so on up to the top row. Slots from 29 use any free space.
- Picks in one column stack upwards. Extra items go right above their pick.
- An unrelated item in the way is moved to a free cell. If nothing fits, the pick is rejected with a warning.
- Deselecting removes only the items that pick gave.

## Attachments

Attachments are grouped by type. You can pick several, each once, up to `equipment.maxAttachments`. Click again to deselect. They go to the first free inventory slot.

## Rarity Score

By default (`flexible`) there are no limits. With `/guncore loadout_system rarity_score`, every pick costs points by rarity, and a loadout can't go over the preset's maximum. The menu shows the current score.

- **Kit mode:** the kit, both weapons, the gadget and attachments count.
- **Build-a-class:** every slot and attachment counts.

Scores come from `equipment.rarityPresets` in `settings.json`. Pick a preset in **Settings -> Equipment**. In the built-in presets common items cost `0`, and two mythics always exceed the maximum.

To add a preset, add an entry to `equipment.rarityPresets` and reload. Missing values come from the built-in preset with the same name, or from `balanced`.

> [!TIP]
> `/guncore mythics false` turns off mythic items and kits, with or without Rarity Score.
