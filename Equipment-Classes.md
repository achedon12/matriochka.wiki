# Equipment classes

Every weapon, tool and armor piece receives a random class when it is crafted, whether at a Matriochka station or a vanilla crafting table. The Class Table raises the class level, and a Chance Doll rerolls the class. Bonuses are written into the item's attribute modifiers on the server and shown in its tooltip.

## The six classes

| Class | Can appear on | Design intent | What the code gives (at level L, multiplier m = 1 + bonus) |
| --- | --- | --- | --- |
| Guardian | Armor | Armor, knockback resistance | Armor + max(1, 15% of the piece's armor) x m; knockback resistance + 0.04 x m |
| Berserker | Weapons, armor | Damage, attack speed | Weapon: attack damage + max(1, 8% of its damage) x m, attack speed + 0.08 x m. Armor: +3% x m attack damage |
| Prowler | Weapons, armor | Movement speed, dodge | +3% x m movement speed (no dodge yet) |
| Reaper | Weapons, armor | Life steal, soul gain | Luck + 0.5 x m, and life steal: each Reaper item heals you for 3% x m of the damage you deal. Killing a creature also heals a share of its health. No extra soul gain yet |
| Survivor | Weapons, armor | World effect resistance, recovery | Max health + 1 x m, and each Survivor item reduces gauge changes (toxin, heat, noise) by 6% x m, capped at 60% in total |
| Prospector | Tools | Mining speed, ore luck | Mining efficiency + 3 x m, luck + 0.5 x m |

Pools: armor rolls among Guardian, Berserker, Prowler, Reaper and Survivor; weapons among Berserker, Prowler, Reaper and Survivor; tools are always Prospector. An item counts as a weapon if it has the weapon component or is a sword or axe, and as a tool if it has the tool component (pickaxes, shovels, hoes, the Drill).

## Levels

| Level | Bonus | Upgrade cost (souls) | Allowed once |
| --- | --- | --- | --- |
| 1 | +0% | - | Start |
| 2 | +10% | 10 | World 2 boss defeated |
| 3 | +20% | 30 | World 4 boss defeated |
| 4 | +35% | 90 | World 6 boss defeated |
| 5 | +50% | 270 | World 8 boss defeated |

Going from level 1 to level 5 costs 400 souls in total (10 + 30 + 90 + 270). The level cap follows your group's highest defeated boss: level 2 after World 2, 3 after World 4, 4 after World 6, 5 after World 8. Creative players ignore the cap. The design also asks for a boss material per upgrade; the code only charges souls.

## Rerolling

The **Reroll** button of the Class Table consumes one Chance Doll and souls, and draws a new class that is always different from the current one. The level is kept. The soul cost doubles with each change on the same item:

| Change | Souls |
| --- | --- |
| 1st | 20 |
| 2nd | 40 |
| 3rd | 80 |
| 4th | 160 |
| nth | 20 x 2^(n-1) |

The Chance Doll is crafted at the Matrix Workbench (2 Oak Planks, 1 Red Dye, 2 Gold Ingots) or bought from the Doll Peddler for 6 Emeralds.

Tools only have one class, so they cannot be rerolled. In 0.1.0 the table still takes the doll and the souls if you try (see [Roadmap](Roadmap)).

## Stored data

Each item stores its class, level and number of changes in a `matriochka:gear` component, which survives repairs and trades.
