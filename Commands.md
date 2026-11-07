# Commands

All commands live under `/matriochka`. Group commands, the trial commands and the karma and cycle display commands are open to everyone (some group commands only to the leader); everything else needs permission level 2 (operators, or cheats enabled in singleplayer).

| Command | Permission | Effect |
| --- | --- | --- |
| `/matriochka group info` | everyone | Shows the members, the leader and the defeated bosses as a bit field (bit 0 = Block Guardian, bit n = World n boss) |
| `/matriochka group leader` | everyone | Shows who leads your group |
| `/matriochka group invite <player>` | leader | Invites a player to your group |
| `/matriochka group join` | everyone | Joins the group of your last invitation, if it is not full (8 by default) |
| `/matriochka group leave` | everyone | Leaves your group |
| `/matriochka group kick <player>` | leader | Sends a member out of the group |
| `/matriochka group transfer <player>` | leader | Hands the lead to another member |
| `/matriochka group disband` | leader | Dissolves the group |
| `/matriochka karma show` | everyone | Shows your karma and souls |
| `/matriochka cycle show` | everyone | Shows your group's cycle |
| `/matriochka difficulty` | everyone | Shows the server's Matriochka difficulty |
| `/matriochka difficulty <story\|normal\|nightmare\|hardcore>` | op | Sets the difficulty for the whole server and writes it to `config/matriochka.json` (see [Configuration](Configuration)); bosses woken after it use it |
| `/matriochka karma add <player> <amount>` | op | Adds karma (-200 to 200); karma stays between -100 and 100 |
| `/matriochka karma soul <player> <amount>` | op | Gives souls (0 to 100000) |
| `/matriochka progression show <player>` | op | Shows the highest boss beaten by the player's group |
| `/matriochka progression set <world>` | op | Marks the Block Guardian and every boss up to `<world>` (0 to 10) as defeated for your group. It cannot remove progression |
| `/matriochka world enter <world>` | op | Teleports you into world 1 to 10, on your group's Threshold. Your current position becomes the return point |
| `/matriochka world zero` | op | Teleports you into [World 0](World-0) |
| `/matriochka world leave` | op | Leaves the current world through your stored return point |
| `/matriochka world list` | op | Lists every group: leader, members, state (active, disbanded, disbanded over 30 days), and each world it opened: World Block position, parcel, boss beaten or not |
| `/matriochka world repair <player> <world>` | op | Rebuilds the Threshold platform and the boss stage of that player's group's world |
| `/matriochka world move <player> <world>` | op | Moves the group's World Block to where the command runs; players inside will come out there. The world inside quakes |
| `/matriochka world reset <player> <world>` | op | Deletes the world for that group: players inside are sent out, the World Block disappears, the world gets a fresh parcel and its boss counts as not beaten |
| `/matriochka boss <id>` | op | Summons a boss 6 blocks in front of you, with multiplayer health scaling |
| `/matriochka boss reset <player> <world>` | op | Forgets that the group beat that boss (0 to 10), removes awake bosses in its parcel and re-arms the lair heart |
| `/matriochka lair rearm` | op | Re-arms the lair heart of the world you stand in, so its boss can wake again |
| `/matriochka lair tp` | op | Teleports you to the forecourt of the lair of the world you stand in |
| `/matriochka station <id>` | op | Places a station block 2 blocks in front of you and opens it |
| `/matriochka ending <seal\|absorb\|tools>` | op | Plays an ending for you, with its lasting consequence (see [Endings and the New Cycle](Endings-and-New-Cycle)) |
| `/matriochka cycle begin` | op | Starts your group's next cycle |
| `/matriochka trials start <trial>` | everyone | Starts a trial (`w1` to `w10` or `gauntlet`) for you and the members of your group within 24 blocks, once you have seen an ending. See [Trials](Trials) |
| `/matriochka trials leave` | everyone | Leaves the trial you are in |
| `/matriochka trials top <trial>` | everyone | Shows the server's ten best groups for that trial |
| `/matriochka event <invasion\|surge\|merchant>` | op | Starts a [world event](World-Events) where you stand, in a world |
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
| The Artisan's Shadow (World 0) | `artisan_shadow` |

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
