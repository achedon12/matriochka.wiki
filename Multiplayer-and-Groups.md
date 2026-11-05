# Multiplayer and groups

Matriochka plays the same in singleplayer and on servers. Progression belongs to a group: a Seed opens a world for the whole group, and a boss beaten by the group stays beaten for everyone in it.

## Groups

- Every player starts in a group of one.
- Up to **8 players** per group (hard-coded in 0.1.0; the config value `maxGroupSize` is not read yet).
- A group shares: defeated bosses, unlocked recipes and Seeds, world parcels and World Blocks, class level caps and gates.
- Each player keeps their own: souls, karma, Doll of Life layers, quests, achievements, journal pages, Soul Cradles, inventory.

## Commands

| Command | Who | Effect |
| --- | --- | --- |
| `/matriochka group info` | everyone | Members count and defeated bosses (as a bit field, bit 0 = Block Guardian) |
| `/matriochka group invite <player>` | everyone | Sends an invitation to your current group |
| `/matriochka group join` | everyone | Accepts the last invitation you received |
| `/matriochka group leave` | everyone | Leaves your group and puts you back in a group of one |

Any member can invite. There is no kick, no leader command and no dissolution yet; the stored leader only changes when the leader leaves.

## What joining or leaving does

- **Joining** moves you into the other group: you now use its progression, its parcels and its World Blocks. Your own souls, karma, doll and quests come with you.
- **Leaving** sends you back to your personal group, with whatever progression that personal group had before. You keep your items.
- World Blocks check the group of their owner. A player from another group cannot use your World Block (creative players can).

## Bosses in multiplayer

- Boss health is multiplied by 1 + 0.6 x (players - 1), counting players within 48 blocks of the altar when the boss is summoned.
- Every player within 64 blocks when the boss dies gets the kill, 100 souls, the doll layer and marks the boss as defeated for their own group. Players from different groups can fight together and all progress.
- The design's attack speed scaling and the rule that a new member must take part in the last boss to get the next world's gear are not implemented.

## Parcels

Each group gets its own 3000 x 3000 block parcel in each of the ten worlds, so two groups never meet inside a world. The parcel of a group has the same index in every world.

## Design ideas not implemented yet

The design imagines a player staying "giant" outside to protect the block while friends explore inside, with the block shaking at the surface during a boss fight and the outside player able to shake it on purpose. Effects between the inside and the outside of a World Block are not implemented in 0.1.0.
