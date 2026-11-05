# Commands

All commands live under `/matriochka`. Group and karma display commands are open to everyone; everything else needs permission level 2 (operators, or cheats enabled in singleplayer).

| Command | Permission | Effect |
| --- | --- | --- |
| `/matriochka group info` | everyone | Shows the number of members and the defeated bosses as a bit field (bit 0 = Block Guardian, bit n = World n boss) |
| `/matriochka group invite <player>` | everyone | Invites a player to your group |
| `/matriochka group join` | everyone | Joins the group of your last invitation, if it is not full (8) |
| `/matriochka group leave` | everyone | Leaves your group |
| `/matriochka karma show` | everyone | Shows your karma and souls |
| `/matriochka karma add <player> <amount>` | op | Adds karma (-200 to 200); karma stays between -100 and 100 |
| `/matriochka karma soul <player> <amount>` | op | Gives souls (0 to 100000) |
| `/matriochka progression set <world>` | op | Marks the Block Guardian and every boss up to `<world>` (0 to 10) as defeated for your group. It cannot remove progression |
| `/matriochka world enter <world>` | op | Teleports you into world 1 to 10, on your group's Threshold. Your current position becomes the return point |
| `/matriochka world leave` | op | Leaves the current world through your stored return point |
| `/matriochka boss <id>` | op | Summons a boss 6 blocks in front of you, with multiplayer health scaling |
| `/matriochka station <id>` | op | Places a station block 2 blocks in front of you and opens it |
| `/matriochka debug` | op | Shows the current world, parcel index, gauges (toxin / heat / noise / oxygen) and doll layers |

## Boss ids

| Boss | Id |
| --- | --- |
| Block Guardian | `block_guardian` |
| Spore Queen | `spore_queen` |
| Ash Titan | `ash_titan` |
| Grand Jailer | `grand_jailer` |
| Storm King | `storm_king` |
| Light Eater | `light_eater` |
| Your Double | `your_double` |
| Pressure Leviathan | `pressure_leviathan` |
| Master of Seasons | `seasons_master` |
| Heart of the Terrain | `terrain_heart_boss` |
| The Unfinished | `the_unfinished` |

## Station ids

| Station | Id |
| --- | --- |
| Matrix Workbench | `matrix_workbench` |
| Class Table | `class_table` |
| Soul Altar | `soul_altar` |
| Spore Vat | `spore_vat` |
| Ash Foundry | `ash_foundry` |
| Jailer's Table | `jailer_table` |
| Lightning Forge | `lightning_forge` |
| Dark Altar | `dark_altar` |
| Inverter | `inverter` |
| Abyssal Press | `abyssal_press` |
| Time Workshop | `time_workshop` |
| Terrain Anchor | `terrain_anchor` |
| Final Loom | `final_loom` |

## Useful vanilla commands

- Entities: `/summon matriochka:<id>` works for every creature, boss and person, for example `/summon matriochka:doll_peddler`.
- Items: `/give @s matriochka:<id>`, for example `/give @s matriochka:seed_1`.
- The design also lists world repair, move and reset commands and a boss reset command; they are not implemented.
