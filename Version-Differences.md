# Version Differences

Both versions have the same features. Only these details differ.

| Topic | 1.12.2 | 1.20.1 | Details |
|---|---|---|---|
| Java | 8 | 17 | |
| Weapon mods | Any, by item ID (e.g. Vic's Modern Warfare) | Any by item ID, with TACZ shorthand fields and Point Blank support | [Weapons](Catalogs#weapons) |
| `gunNbtData` | No | Yes | [Weapons](Catalogs#weapons) |
| `tacz*` fields | No | Yes | [Weapons](Catalogs#weapons), [Attachments](Catalogs#attachments) |
| `nbtData` on attachments | No | Yes | [Attachments](Catalogs#attachments) |
| `damage` on equipment items | Yes | No | [Equipment items](Catalogs#equipment-items) |
| `secret` rarity | No | Yes | [Common fields](Catalogs#common-fields) |
| `perks` equipment catalog | No | Yes | [Equipment items](Catalogs#equipment-items) |
| NBT syntax | 1.12 format | 1.20 format | [Kits](Kits#kitsjson) |
| `getitemnbt` output | ID, damage, NBT | ID, NBT (click to copy) | [Commands](Commands) |

## Moving a config between versions

The file layout is the same, so you can copy `config/guncore/`. Then check:

1. Every item ID. Mods and vanilla IDs differ between the versions.
2. Every `nbtData` string.
3. `damage` values, which 1.20.1 ignores.

> [!WARNING]
> Don't copy `stats.db` between servers you don't want to share history.
