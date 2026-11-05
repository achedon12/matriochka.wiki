# Souls and karma

Souls are the mod's currency: they pay for class upgrades, rerolls, doll layers and cradle charges. Karma is a value from -100 to +100 that changes how the peoples of the worlds treat you. Both are stored on the player and survive death.

## Soul values

| Rarity | Souls |
| --- | --- |
| Common | 1 |
| Rare | 10 |
| Epic | 30 |
| Legendary | 100 |

Vanilla items use their own rarity: epic 30, rare 10, uncommon 3, common 1.

## Earning souls

| Source | Souls |
| --- | --- |
| Boss kill (every player within 64 blocks) | 100 |
| Elite creature kill | 5 |
| Progress achievement | 5 |
| Exploration achievement | 10 |
| Quest rewards | 10 to 100 |
| Soul Altar | the item's soul value x its stack size |

Your souls are shown on the HUD and with `/matriochka karma show`.

## The Soul Altar

Place an item on the altar and make a final choice. The item is consumed either way and you receive its souls.

- **Purify:** you gain karma.
- **Devour:** you lose karma.

Karma per use = max(0, souls / 10 - repeats / 4), where `repeats` counts how many times you have already used that same item type on the altar. An item worth 10 souls or more always gives at least 1 karma for its first four uses. Cores and Hidden Dolls are refused.

The altar also has a third button: **Doll layer: 50**, which buys back one Doll of Life layer for 50 souls (see [Doll of Life and death](Doll-of-Life-and-Death)).

## Karma quests

Each world has one karma quest. In the Journal's quest tab it shows **Help** and **Betray** buttons: Help adds the quest's karma (+5 or +10), Betray removes it. Both paths give the quest's soul reward. See [Quests](Quests).

## Karma tiers

| Karma | Effect in 0.1.0 |
| --- | --- |
| +25 or more | World peoples and the Doll Peddler sell 10% cheaper (at least 1 item off) |
| -24 to +24 | Normal prices |
| -25 or less | Prices 10% higher (at least 1 item more) |
| -50 or less | In worlds 1 to 10, people refuse to trade one time in three ("They turn away from you. Your karma precedes you.") |

The Journal's karma tab describes the planned tiers from the design: mutual-help quests and bright world variants on the positive side, black markets, pact quests and forbidden loot on the negative side, and world variants at +100 and -100. Those are not implemented yet, and vanilla villagers do not react to karma.

## Design notes

The design document balances about 300 souls per world (100 from the boss, 100 from structure chests, 50 from elites, 50 from the altar), which would let a player finish one level 5 set around World 8. In 0.1.0 structure chests do not give souls directly.
