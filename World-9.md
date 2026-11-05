# World 9: Restless Ground

Restless Ground is world 9 of 10, in the expertise tier. Its rule is **Tremor**. You open it with the World 9 Seed, made from the core of the World 8 boss (Master of Seasons).

## At a glance

| | |
| --- | --- |
| Tier | Expertise |
| Rule | Tremor |
| Station | Terrain Anchor |
| Boss | Heart of the Terrain (5516 health, 51.6 damage) |
| Core | Terrain Core |
| People | Anchored |
| Seed | 1 Seasons Core, 8 Temporal Sand, 4 Season Fragment |

## Opening the world

- **Seed recipe** (Matrix Workbench, after the World 8 boss (Master of Seasons) is defeated): 1 Seasons Core, 8 Temporal Sand, 4 Season Fragment.
- **Soil:** tilled World Soil 8.
- **Hatching condition:** A redstone signal powering the seed or the World Soil under it, as for World 3.
- **Arrival:** a Threshold platform at the centre of your group's parcel. The boss arena is 160 blocks south (positive Z).

## Terrain

Amplified terrain of Flesh Stone and Living Rock, with dead bushes.

| Block | Type | Drops |
| --- | --- | --- |
| Living Rock | Stone (pickaxe) | itself |
| Flesh Stone | Soft (shovel) | itself |
| Pulse Vein | Light level 13 | itself |
| Terrain Ore | Ore (pickaxe, correct tool needed) | Terrain Fragment |

## The rule: Tremor

The ground moves every 60 seconds.

- A warning appears 3 seconds before.
- A tremor pushes you in a random direction, gives Nausea for 5 seconds and turns up to 4 surface blocks within 6 blocks of you into falling blocks (blocks with hardness under 4, never block entities). Unanchored builds slowly crumble.
- **Protection:** an **Anchor** (10 minutes, consumed), **Grip Boots** (feet slot), or a placed **Terrain Anchor** within 16 blocks horizontally and 6 vertically.
- Foundation Eaters eat the block under them unless a Terrain Anchor is within 6 blocks.
- **Elytra** stop working here until the World 8 boss is beaten.

## Creatures

Creatures spawn naturally in the world (regular ones in groups of 1 to 3, swarms in groups of 2 to 4, elites alone and rarer) and from spawners in combat structures. See the [Bestiary](Bestiary) for all fifty.

| Creature | Health | Damage | Traits | Behavior (as coded) | Drops |
| --- | --- | --- | --- | --- | --- |
| Crawling Block | 331 | 25.8 | - | Invisible and motionless until you come within 3.5 blocks. Does not walk after revealing itself. | Terrain Fragment (60%) |
| Mimic | 287 | 30.1 | - | Invisible and motionless until you come within 3.5 blocks. Does not walk after revealing itself. | Terrain Fragment (60%) |
| Foundation Eater | 309 | 21.5 | - | Every 1.25 s eats the block under it (hardness under 5) unless a Terrain Anchor is within 6 blocks. | Terrain Fragment (60%) |
| Earth Hand | 265 | 34.4 | - | Every 3.5 s at close range: Slowness VII (2.5 s) and Wither I (2 s). | Terrain Fragment (60%) |
| Walking Column | 496 | 34.4 | elite, nesting | Every 4.5 s, when you are within 6 blocks, slams the ground: full damage and a launch to everything within 4 blocks. Nesting: on death splits into 2 smaller copies (60% size, 40% health, 30% faster) that drop nothing. | Terrain Fragment (100%, 1-2), Terrain Heart (5%) |

## Items

| Item | Kind | Rarity (souls) | Effect |
| --- | --- | --- | --- |
| Terrain Fragment | resource | rare (10) | Base of World 9 gear. |
| Terrain Heart | resource | legendary (100) | World 10 Seed. |
| Anchor | anchor | rare (10) | Calms the ground (radius 4). In code: Right-click: immune to World 9 tremors for 10 minutes. Consumed. |
| Grip Boots | boots | epic (30) | No falls from moving ground. In code: Feet slot. Immune to World 9 tremors. |
| Seismic Mace | weapon | legendary (100) | Sword-type weapon, about 33 attack damage. Gets a random class when crafted. |
| Living Rock Helmet | armor | legendary (100) | 5 armor, 3.5 toughness, +3 max health |
| Living Rock Chestplate | armor | legendary (100) | 11 armor, 3.5 toughness, +8 max health |
| Living Rock Leggings | armor | legendary (100) | 8 armor, 3.5 toughness, +6 max health |
| Living Rock Boots | armor | legendary (100) | 4 armor, 3.5 toughness, +3 max health |
| Key of the Last Doll | key | - | World 10 Seed. In code: Dropped by the Heart of the Terrain. Ingredient of the World 10 Seed. |
| Anchor Bread | food | common (1) | Less knockback for 5 minutes. In code: Food: 6 hunger, 0.8 saturation, always edible. The special effect is not applied yet. |

The World 9 Seed and the Hidden Doll 9 are listed on the [Items](Items) page.

## Station: Terrain Anchor

Stabilizes the ground (radius 16). Crafted at the Matrix Workbench from 1 Anvil (vanilla), 8 Temporal Sand, 1 Season Fragment (World 8 boss defeated).

**How it works:** No condition to craft. Once placed, it protects everything within 16 blocks horizontally and 6 vertically from World 9 tremors, and stops Foundation Eaters within 6 blocks.

| Output | Ingredients | Unlocked |
| --- | --- | --- |
| Anchor x4 | 2 Terrain Fragment, 2 Iron Ingot (vanilla) | Always |
| Grip Boots | 6 Terrain Fragment, 1 Leather Boots (vanilla) | Always |
| Anchor Bread x2 | 2 Bread (vanilla), 1 Terrain Fragment | Always |
| Seismic Mace | 8 Terrain Fragment, 1 Stick (vanilla) | Always |
| Living Rock Helmet | 5 Terrain Fragment | Always |
| Living Rock Chestplate | 8 Terrain Fragment | Always |
| Living Rock Leggings | 7 Terrain Fragment | Always |
| Living Rock Boots | 4 Terrain Fragment | Always |

Every weapon, tool and armor piece crafted here gets a random class (see [Equipment classes](Equipment-Classes)).

## Boss: Heart of the Terrain

5516 health, 51.6 damage, phases at 66% and 33% of its health. Summon it with the Arena Altar. It drops Terrain Core, 4 World Soil 9, Key of the Last Doll, and every player within 64 blocks gets 100 souls and credit for the kill.

| Attack | What the code does |
| --- | --- |
| Light: Ground Wave | Frontal strike: 60% damage within 3.2 blocks. |
| Medium: Living Wall | Ground wave: a 13-block line toward you, 60% damage and a launch. |
| Signature: Chasm | Chasm at the aimed spot: 100% damage and Slowness V for 3 seconds within 4 blocks. |
| Final phase: The floor vanishes in sections | Phase change only. |

Full mechanics, timings and multiplayer scaling: [Bosses](Bosses).

## Structures

Ten structure types generate in this world. Each is built procedurally from a layout and the world's palette.

| Structure | Role | Size | Rarity | Layout | Frequency | Contents |
| --- | --- | --- | --- | --- | --- | --- |
| Walking Tower | combat | large | rare | tower | about one per 42 x 42 chunks | a mob spawner (a regular creature of the world) and a loot chest |
| Mobile Fortress | combat | large | rare | fort | about one per 42 x 42 chunks | a mob spawner (a regular creature of the world) and a loot chest |
| Terrain Arena | combat | medium | common | arena | about one per 18 x 18 chunks | a mob spawner (a regular creature of the world) and a loot chest |
| Moving Ruin | exploration | medium | common | ruin | about one per 18 x 18 chunks | two loot chests |
| Living Chasm | exploration | large | rare | chasm | about one per 42 x 42 chunks | two loot chests |
| Mimic Nest | exploration | medium | common | nest | about one per 18 x 18 chunks | two loot chests |
| Buried Village | story | medium | unique | village | about one per 64 x 64 chunks | a chest with a Journal Page, and a painted frieze |
| Beating Vein | story | medium | unique | shrine | about one per 64 x 64 chunks | a chest with a Journal Page, and a painted frieze |
| Anchored Fort | utility | large | rare | fort | about one per 42 x 42 chunks | a member of the world's people |
| Stable Sanctuary | secret | small | unique | vault | about one per 64 x 64 chunks | a chest with a Journal Page and the world's Hidden Doll |

## People: Anchored

Anchorers and surveyors, the only people who can keep a wall standing. They spawn naturally in small numbers and one stands in every utility structure of the world. Prices drop by 10% at karma +25 and rise by 10% at karma -25; at karma -50 or lower they refuse to trade one time in three (see [Souls and karma](Souls-and-Karma)).

| They want | They give |
| --- | --- |
| Terrain Fragment x3 | Anchor x2 |
| Terrain Fragment x5 | Anchor Bread x3 |

## Quests

Available once World 9 is open (that is, once the World 8 boss (Master of Seasons) is defeated). See [Quests](Quests).

| Quest | Type | Description | Objective as coded | Reward |
| --- | --- | --- | --- | --- |
| Keep Your Footing | Guide | Craft a Terrain Anchor. | Craft Terrain Anchor | 16 Anchor |
| The Ground Plan | Guide | Discover 5 zones. | Carry 16 Terrain Fragment (counted from your inventory, not taken) | 50 souls |
| The Drifting Fort | People | Stabilize 3 walls of the fort. | Carry 3 Anchor (counted from your inventory, not taken) | 1 Grip Boots |
| The Surveyor | People | Measure a living chasm. | Kill 5 Foundation Eater | 50 souls |
| The Vein | Karma | Heal the beating vein (+10) or drain it (-10). | Choose Help (+10 karma) or Betray (-10 karma) in the Journal | 80 souls |
| Unanchored | Challenge | Defeat a Walking Column. | Kill 1 Walking Column | Title: Untethered |

## Achievements

| Achievement | Type | Description | How it unlocks in the code | Reward |
| --- | --- | --- | --- | --- |
| Slippery Ground | progress | Open World 9. | Enter World 9. | 5 souls |
| Fixed Point | progress | Craft a Terrain Anchor. | Have Terrain Anchor in your inventory. | 5 souls |
| That Traveler Was You | progress | Defeat the Heart of the Terrain. | Land the killing blow on Heart of the Terrain. | 5 souls |
| Surveyor | explore | Find a living chasm. | Step inside a Living Chasm. | 10 souls |
| Unstable Ground | explore | Visit the 10 structure types. | Step inside all 10 structure types of this world. | 10 souls |
| Displaced Page | explore | Find the 5 Journal pages. | Collect the 5 Journal Pages of this world. Not reachable yet: see [Achievements](Achievements). | 10 souls |
| Mimic Unmasked | combat | Kill a Mimic. | Land the killing blow on Mimic. | - |
| Anchorless | combat | Beat the Heart without placing an anchor. | Not granted by the code yet. | - |
| My Base Walks | hidden | See a building moved by the ground. | Be near a block knocked loose by a World 9 tremor. | - |
| Moving Doll | hidden | Find the hidden doll of the world. | Have Hidden Doll 9 in your inventory. | - |

Previous: [World 8](World-8) · Next: [World 10](World-10)
