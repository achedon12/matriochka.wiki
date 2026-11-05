# World 7: Pressure Ocean

Pressure Ocean is world 7 of 10, in the expertise tier. Its rule is **Oxygen**. You open it with the World 7 Seed, made from the core of the World 6 boss (Your Double).

## At a glance

| | |
| --- | --- |
| Tier | Expertise |
| Rule | Oxygen |
| Station | Abyssal Press |
| Boss | Pressure Leviathan (3027 health, 35.8 damage) |
| Core | Leviathan Core |
| People | Diver |
| Seed | 1 Double Core, 8 Unstable Alloy, 4 Inverted Crystal |

## Opening the world

- **Seed recipe** (Matrix Workbench, after the World 6 boss (Your Double) is defeated): 1 Double Core, 8 Unstable Alloy, 4 Inverted Crystal.
- **Soil:** tilled World Soil 6.
- **Hatching condition:** Water within 4 blocks horizontally and 1 block vertically, as for World 1.
- **Arrival:** a Threshold platform at the centre of your group's parcel. The boss arena is 160 blocks south (positive Z).

## Terrain

An ocean with its sea level raised to y 150, so almost everything is deep water. Abyssal Sand, Trench Rock, seagrass and kelp.

| Block | Type | Drops |
| --- | --- | --- |
| Abyssal Sand | Soft (shovel) | itself |
| Trench Rock | Stone (pickaxe) | itself |
| Pressure Coral | Light level 13 | itself |
| Abyssal Salt Ore | Ore (pickaxe, correct tool needed) | Abyssal Salt |

## The rule: Oxygen

Oxygen and pressure. The mod keeps the vanilla air bar full and uses its own oxygen gauge (0 to 100) instead.

- **Underwater:** -2 oxygen per second (50 seconds of air). With the full **Diving** set: -0.33 per second (5 minutes).
- **Out of oxygen:** 2 drowning damage per second.
- **Pressure:** underwater below y 110 you take 1.5 damage per second. With the full Diving set the limit drops to y 40.
- **At the surface:** +10 oxygen per second. An **Oxygen Capsule** gives +60.
- Blade Schools (-3 per second), Pressure Jellies (-2 per second) and the Leviathan's attacks (-5 or -15) drain oxygen.
- The sea level is y 150; the Threshold is always placed at y 151 or higher.

## Creatures

Creatures spawn naturally in the world (regular ones in groups of 1 to 3, swarms in groups of 2 to 4, elites alone and rarer) and from spawners in combat structures. See the [Bestiary](Bestiary) for all fifty.

| Creature | Health | Damage | Traits | Behavior (as coded) | Drops |
| --- | --- | --- | --- | --- | --- |
| Abyssal Hunter | 157 | 20.9 | aquatic | Swims straight at you. | Abyssal Salt (60%) |
| Blade School | 73 | 11.9 | aquatic | Fast swimmer. Drains 3 oxygen per second when within 3 blocks. | Abyssal Salt (60%) |
| Pressure Jelly | 121 | 14.9 | aquatic | Within 7 blocks: Slowness II, Mining Fatigue II and -2 oxygen per second. | Pressure Pearl (60%) |
| Bell Crab | 242 | 17.9 | nesting | Plain melee attacker. Nesting: on death splits into 2 smaller copies (60% size, 40% health, 30% faster) that drop nothing. | Pressure Pearl (60%) |
| Trench Eel | 182 | 23.9 | elite, aquatic | Every 3.5 s at close range: Slowness VII (2.5 s) and Wither I (2 s). | Pressure Pearl (100%, 1-2) |

## Items

| Item | Kind | Rarity (souls) | Effect |
| --- | --- | --- | --- |
| Abyssal Salt | dust | rare (10) | Protects gear from pressure. |
| Pressure Pearl | gem | epic (30) | Diving suit and World 8 Seed. |
| Oxygen Capsule | consumable | common (1) | Refills oxygen. In code: Right-click: oxygen +60. |
| Thruster | thruster | epic (30) | Speeds you up underwater. In code: Right-click underwater: dash in the direction you look. 0.75 s cooldown. |
| Trench Trident | weapon | epic (30) | Sword-type weapon, about 23 attack damage. Gets a random class when crafted. |
| Diving Helmet | armor | epic (30) | 4 armor, 2.5 toughness, +2 max health. Resists pressure. (full set needed) |
| Diving Chestplate | armor | epic (30) | 9 armor, 2.5 toughness, +5 max health. Resists pressure. (full set needed) |
| Diving Leggings | armor | epic (30) | 7 armor, 2.5 toughness, +4 max health. Resists pressure. (full set needed) |
| Diving Boots | armor | epic (30) | 4 armor, 2.5 toughness, +2 max health. Resists pressure. (full set needed) |
| Apnea Kelp | food | common (1) | Oxygen +1 minute. In code: Food: 6 hunger, 0.8 saturation, always edible. The special effect is not applied yet. |

The World 7 Seed and the Hidden Doll 7 are listed on the [Items](Items) page.

## Station: Abyssal Press

Must be deep underwater. Crafted at the Matrix Workbench from 2 Piston (vanilla), 6 Unstable Alloy, 1 Inverted Crystal (World 6 boss defeated).

**How it works:** Must be deep underwater: water directly above the press and 8 blocks above it.

| Output | Ingredients | Unlocked |
| --- | --- | --- |
| Oxygen Capsule x3 | 4 Kelp (vanilla), 1 Abyssal Salt | Always |
| Thruster | 2 Pressure Pearl, 4 Unstable Alloy | Always |
| Pressure Pearl | 6 Abyssal Salt, 2 Prismarine Crystals (vanilla) | Always |
| Apnea Kelp x3 | 3 Dried Kelp (vanilla), 1 Abyssal Salt | Always |
| Trench Trident | 8 Abyssal Salt, 1 Stick (vanilla) | Always |
| Diving Helmet | 5 Abyssal Salt | Always |
| Diving Chestplate | 8 Abyssal Salt | Always |
| Diving Leggings | 7 Abyssal Salt | Always |
| Diving Boots | 4 Abyssal Salt | Always |

Every weapon, tool and armor piece crafted here gets a random class (see [Equipment classes](Equipment-Classes)).

## Boss: Pressure Leviathan

3027 health, 35.8 damage, phases at 66% and 33% of its health. Summon it with the Arena Altar. It drops Leviathan Core, 4 World Soil 7, and every player within 64 blocks gets 100 souls and credit for the kill.

| Attack | What the code does |
| --- | --- |
| Light: Tail Lash | Frontal strike: 60% damage within 3.2 blocks. Swims freely. |
| Medium: Charge | Charge (90% damage on impact) and -5 oxygen to every player within 20 blocks. |
| Signature: Abyssal Pull | Abyssal pull toward it from 18 blocks and -15 oxygen to every player within 20 blocks. |
| Final phase: Depth and oxygen worsen | Phase change only. |

Full mechanics, timings and multiplayer scaling: [Bosses](Bosses).

## Structures

Ten structure types generate in this world. Each is built procedurally from a layout and the world's palette.

| Structure | Role | Size | Rarity | Layout | Frequency | Contents |
| --- | --- | --- | --- | --- | --- | --- |
| Hunters' Trench | combat | large | common | chasm | about one per 26 x 26 chunks | a mob spawner (a regular creature of the world) and a loot chest |
| Dead Reef | combat | medium | common | ruin | about one per 18 x 18 chunks | a mob spawner (a regular creature of the world) and a loot chest |
| Sunken City | combat | large | rare | city | about one per 42 x 42 chunks | a mob spawner (a regular creature of the world) and a loot chest |
| Wreck | exploration | medium | common | wreck | about one per 18 x 18 chunks | two loot chests |
| Diving Bell | exploration | small | common | bell | about one per 18 x 18 chunks | two loot chests |
| Air Grotto | exploration | medium | common | cocoon | about one per 18 x 18 chunks | two loot chests |
| Abyssal Temple | story | large | unique | temple | about one per 72 x 72 chunks | a chest with a Journal Page, and a painted frieze |
| Sunken Lighthouse | story | medium | unique | lighthouse | about one per 64 x 64 chunks | a chest with a Journal Page, and a painted frieze |
| Pressure Station | utility | large | rare | lab | about one per 42 x 42 chunks | a member of the world's people |
| Vault of the Deep | secret | small | unique | vault | about one per 64 x 64 chunks | a chest with a Journal Page and the world's Hidden Doll |

## People: Diver

Station chiefs and mechanics who keep the pressure station running. They spawn naturally in small numbers and one stands in every utility structure of the world. Prices drop by 10% at karma +25 and rise by 10% at karma -25; at karma -50 or lower they refuse to trade one time in three (see [Souls and karma](Souls-and-Karma)).

| They want | They give |
| --- | --- |
| Abyssal Salt x3 | Oxygen Capsule x3 |
| Pressure Pearl x1 | Apnea Kelp x4 |

## Quests

Available once World 7 is open (that is, once the World 6 boss (Your Double) is defeated). See [Quests](Quests).

| Quest | Type | Description | Objective as coded | Reward |
| --- | --- | --- | --- | --- |
| Under Pressure | Guide | Craft a diving suit. | Craft Diving Chestplate | 8 Oxygen Capsule |
| Compress | Guide | Press something at the Abyssal Press. | Craft Pressure Pearl | 40 souls |
| The Silent Station | People | Repair 3 station cables. | Carry 6 Abyssal Salt (counted from your inventory, not taken) | 1 Thruster |
| The Wreck's Crew | People | Recover 3 crew plates. | Kill 10 Blade School | 40 souls |
| The Signal | Karma | Rescue the castaways (+10) or divert their oxygen (-10). | Choose Help (+10 karma) or Betray (-10 karma) in the Journal | 60 souls |
| One Breath | Challenge | Defeat a Trench Eel. | Kill 1 Trench Eel | Title: Cold Blood |

## Achievements

| Achievement | Type | Description | How it unlocks in the code | Reward |
| --- | --- | --- | --- | --- |
| Great Depth | progress | Open World 7. | Enter World 7. | 5 souls |
| Pressurized | progress | Craft a diving helmet. | Have Diving Helmet in your inventory. | 5 souls |
| Silence of the Trenches | progress | Defeat the Leviathan. | Land the killing blow on Pressure Leviathan. | 5 souls |
| Extreme Dive | explore | Reach the deepest trench. | Swim below y 30 in World 7. | 10 souls |
| Open Sea | explore | Visit the 10 structure types. | Step inside all 10 structure types of this world. | 10 souls |
| Wet Paper | explore | Find the 5 Journal pages. | Collect the 5 Journal Pages of this world. Not reachable yet: see [Achievements](Achievements). | 10 souls |
| School Scattered | combat | Kill 5 Blade Schools. | Land the killing blow on Blade School. | - |
| Last Breath | combat | Beat the Leviathan with under 5% oxygen. | Not granted by the code yet. | - |
| Forgotten Plate | hidden | Repair the old submarine. | Not granted by the code yet. | - |
| Drowned Doll | hidden | Find the hidden doll of the world. | Have Hidden Doll 7 in your inventory. | - |

Previous: [World 6](World-6) · Next: [World 8](World-8)
