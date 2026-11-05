# Blocks and stations

This page lists the structural blocks of the mod, the thirteen crafting stations with their conditions and recipes, and the terrain blocks of each world.

<!-- gui -->
## The stations in game

![Matrix Workbench](https://achedon12.github.io/matriochka/shots/gui_station_matrix_workbench.png)
![Spore Vat](https://achedon12.github.io/matriochka/shots/gui_station_spore_vat.png)
![Ash Foundry](https://achedon12.github.io/matriochka/shots/gui_station_ash_foundry.png)
![Jailer Table](https://achedon12.github.io/matriochka/shots/gui_station_jailer_table.png)
![Lightning Forge](https://achedon12.github.io/matriochka/shots/gui_station_lightning_forge.png)
![Dark Altar](https://achedon12.github.io/matriochka/shots/gui_station_dark_altar.png)
![Inverter](https://achedon12.github.io/matriochka/shots/gui_station_inverter.png)
![Abyssal Press](https://achedon12.github.io/matriochka/shots/gui_station_abyssal_press.png)
![Time Workshop](https://achedon12.github.io/matriochka/shots/gui_station_time_workshop.png)
![Terrain Anchor](https://achedon12.github.io/matriochka/shots/gui_station_terrain_anchor.png)
![Final Loom](https://achedon12.github.io/matriochka/shots/gui_station_final_loom.png)
![Soul Altar](https://achedon12.github.io/matriochka/shots/gui_station_soul_altar.png)
![Class Table](https://achedon12.github.io/matriochka/shots/gui_station_class_table.png)
<!-- /gui -->

## Structural blocks

| Block | What it does |
| --- | --- |
| World Soil 0 to 9 | Tilled with a hoe, it accepts the next world's Seed. See [Core loop](Core-Loop#world-soil). |
| Planted Seed | The growing seed. Not obtainable as an item. |
| World Block | Holds a world. Use it to enter. Only its group can break it; breaking it drops a Cracked Doll and leaves the world unstable for 20 minutes (half as many creatures again). A group has one World Block per world: a second Seed of the same world waits until the first block is broken. Light level 9, immovable by pistons, huge blast resistance. |
| Threshold | The exit platform inside each world. Use it to leave. Unbreakable, light level 12. |
| Soul Cradle | Respawn point inside a world, 3 charges. See [Doll of Life and death](Doll-of-Life-and-Death#soul-cradle). |
| Death Chest | Holds your items after a death inside a world. Unbreakable; using it gives everything back and removes it. |
| Nesting Chest | A 27-slot chest (World 2 boss). Its contents drop when it is broken. Nesting one chest in another is not implemented. |
| Guardian's Altar | Wakes the Block Guardian. Found in the Guardian's Sanctuary. Unbreakable. |
| Arena Altar | Wakes the world's boss. Found in the middle of each boss arena. Unbreakable. |
| Sealed Door | World 3 dungeon door. Unbreakable; opens with a Dungeon Key (always) or a Lockpick Kit (50%). |
| Painted Wood | Decoration. 8 Oak Planks and 1 Red Dye give 8. |
| Lacquer Block | Decoration. 4 Painted Wood and 1 Honeycomb give 4. |

## Stations

All stations share one screen: the recipe list on the left (only the recipes you have unlocked), the station's condition (Ready / Not ready) and a craft button. Ingredients are taken from your inventory; creative players craft for free and ignore conditions.

| Station | World | Mechanic | How to get it |
| --- | --- | --- | --- |
| Matrix Workbench | Surface | Crafts Seeds; recipes unlock with cores. | Dropped by the Block Guardian |
| Class Table | Surface | Upgrades an item's class. | 1 Smithing Table (vanilla), 6 Iron Ingot (vanilla) (Block Guardian defeated) |
| Soul Altar | Surface | Purify or devour an item. | 4 Crying Obsidian (vanilla), 4 Gold Ingot (vanilla) (Block Guardian defeated) |
| Spore Vat | World 1 | Result depends on fermentation time. | 1 Cauldron (vanilla), 4 Iron Ingot (vanilla) (Block Guardian defeated) |
| Ash Foundry | World 2 | Keep the temperature in the green. | 1 Blast Furnace (vanilla), 4 Sporite, 2 Chitin (World 1 boss defeated) |
| Jailer's Table | World 3 | Reproduce the lock pattern. | 1 Smithing Table (vanilla), 4 Ash Ingot (World 2 boss defeated) |
| Lightning Forge | World 4 | Needs a lightning strike or storm essence. | 2 Lightning Rod (vanilla), 4 Ash Ingot, 4 Sealed Fragment (World 3 boss defeated) |
| Dark Altar | World 5 | Works only in complete darkness. | 4 Obsidian (vanilla), 4 Celestial Crystal, 2 Storm Essence (World 4 boss defeated) |
| Inverter | World 6 | Every gain comes with a flaw. | 2 Observer (vanilla), 6 Shadow Shard (World 5 boss defeated) |
| Abyssal Press | World 7 | Must be deep underwater. | 2 Piston (vanilla), 6 Unstable Alloy, 1 Inverted Crystal (World 6 boss defeated) |
| Time Workshop | World 8 | Accepts recipes at dawn and dusk. | 2 Clock (vanilla), 6 Abyssal Salt, 1 Pressure Pearl (World 7 boss defeated) |
| Terrain Anchor | World 9 | Stabilizes the ground (radius 16). | 1 Anvil (vanilla), 8 Temporal Sand, 1 Season Fragment (World 8 boss defeated) |
| Final Loom | World 10 | Weaves materials from every world. | 1 Loom (vanilla), 8 Terrain Fragment, 1 Terrain Heart (World 9 boss defeated) |

### Matrix Workbench

The base crafting station. It makes Seeds, the other stations and the utility items.

| Output | Ingredients | Unlocked |
| --- | --- | --- |
| World 1 Seed | 1 Guardian Core, 16 Iron Ingot (vanilla), 16 Oak Log (vanilla) | Block Guardian defeated |
| World 2 Seed | 1 Queen Core, 8 Sporite, 16 Spores | World 1 boss defeated |
| World 3 Seed | 1 Titan Core, 8 Ash Ingot, 16 Blazing Rock | World 2 boss defeated |
| World 4 Seed | 1 Jailer Core, 8 Dungeon Key, 8 Sealed Fragment | World 3 boss defeated |
| World 5 Seed | 1 Storm King Core, 8 Storm Essence, 8 Celestial Crystal | World 4 boss defeated |
| World 6 Seed | 1 Light Eater Core, 8 Shadow Shard, 4 Diamond Fragment | World 5 boss defeated |
| World 7 Seed | 1 Double Core, 8 Unstable Alloy, 4 Inverted Crystal | World 6 boss defeated |
| World 8 Seed | 1 Leviathan Core, 4 Pressure Pearl, 8 Abyssal Salt | World 7 boss defeated |
| World 9 Seed | 1 Seasons Core, 8 Temporal Sand, 4 Season Fragment | World 8 boss defeated |
| World 10 Seed | 1 Terrain Core, 1 Terrain Heart, 1 Key of the Last Doll | World 9 boss defeated |
| Soul Cradle | 4 Oak Planks (vanilla), 1 Wool Thread, 2 Roots | Always |
| Wool Thread x4 | 1 White Wool (vanilla) | Always |
| Return Thread x2 | 2 Wool Thread, 1 Ender Pearl (vanilla) | Always |
| Chance Doll | 2 Oak Planks (vanilla), 1 Red Dye (vanilla), 2 Gold Ingot (vanilla) | Always |
| Artisan's Scroll | 3 Paper (vanilla) | Always |
| Class Table | 1 Smithing Table (vanilla), 6 Iron Ingot (vanilla) | Block Guardian defeated |
| Soul Altar | 4 Crying Obsidian (vanilla), 4 Gold Ingot (vanilla) | Block Guardian defeated |
| Nesting Chest | 2 Chest (vanilla), 2 Ash Ingot | World 2 boss defeated |
| Painted Wood x8 | 8 Oak Planks (vanilla), 1 Red Dye (vanilla) | Always |
| Lacquer Block x4 | 4 Painted Wood, 1 Honeycomb (vanilla) | Always |
| Spore Vat | 1 Cauldron (vanilla), 4 Iron Ingot (vanilla) | Block Guardian defeated |
| Ash Foundry | 1 Blast Furnace (vanilla), 4 Sporite, 2 Chitin | World 1 boss defeated |
| Jailer's Table | 1 Smithing Table (vanilla), 4 Ash Ingot | World 2 boss defeated |
| Lightning Forge | 2 Lightning Rod (vanilla), 4 Ash Ingot, 4 Sealed Fragment | World 3 boss defeated |
| Dark Altar | 4 Obsidian (vanilla), 4 Celestial Crystal, 2 Storm Essence | World 4 boss defeated |
| Inverter | 2 Observer (vanilla), 6 Shadow Shard | World 5 boss defeated |
| Abyssal Press | 2 Piston (vanilla), 6 Unstable Alloy, 1 Inverted Crystal | World 6 boss defeated |
| Time Workshop | 2 Clock (vanilla), 6 Abyssal Salt, 1 Pressure Pearl | World 7 boss defeated |
| Terrain Anchor | 1 Anvil (vanilla), 8 Temporal Sand, 1 Season Fragment | World 8 boss defeated |
| Final Loom | 1 Loom (vanilla), 8 Terrain Fragment, 1 Terrain Heart | World 9 boss defeated |
| World Soil 0 x4 | 4 Dirt (vanilla), 1 Bone Meal (vanilla) | Block Guardian defeated |
| World Soil 1 x4 | 4 Dirt (vanilla), 1 Spores | World 1 boss defeated |
| World Soil 2 x4 | 4 Dirt (vanilla), 1 Spores | World 2 boss defeated |
| World Soil 3 x4 | 4 Dirt (vanilla), 1 Spores | World 3 boss defeated |
| World Soil 4 x4 | 4 Dirt (vanilla), 1 Spores | World 4 boss defeated |
| World Soil 5 x4 | 4 Dirt (vanilla), 1 Spores | World 5 boss defeated |
| World Soil 6 x4 | 4 Dirt (vanilla), 1 Spores | World 6 boss defeated |
| World Soil 7 x4 | 4 Dirt (vanilla), 1 Spores | World 7 boss defeated |
| World Soil 8 x4 | 4 Dirt (vanilla), 1 Spores | World 8 boss defeated |
| World Soil 9 x4 | 4 Dirt (vanilla), 1 Spores | World 9 boss defeated |

### Class Table

Place a weapon, tool or armor piece in its slot, then **Upgrade class** (costs souls) or **Reroll** (costs a Chance Doll and souls). An item without a class gets one for free on its first upgrade. Details: [Equipment classes](Equipment-Classes).

### Soul Altar

Place an item, then **Purify** (+karma) or **Devour** (-karma), or buy back a Doll of Life layer for 50 souls. Details: [Souls and karma](Souls-and-Karma).

### World stations

#### Spore Vat (World 1)

Always ready. The vat ferments one step per second, up to 600 (10 minutes). The Filter Mask needs at least 60 steps (one minute) and every craft empties the vat. Other recipes ignore the fermentation.

| Output | Ingredients | Unlocked |
| --- | --- | --- |
| Antidote x2 | 4 Spores, 2 Glass Bottle (vanilla) | Always |
| Filter Mask | 2 Chitin, 8 Spores, 2 String (vanilla) | Always |
| Root Broth x2 | 3 Roots, 2 Bowl (vanilla) | Always |
| Sporite Sword | 8 Chitin, 1 Stick (vanilla) | Always |
| Chitin Helmet | 5 Chitin | Always |
| Chitin Chestplate | 8 Chitin | Always |
| Chitin Leggings | 7 Chitin | Always |
| Chitin Boots | 4 Chitin | Always |
| Sporite Sword | 8 Sporite, 1 Roots | Always |

#### Ash Foundry (World 2)

Needs 1 to 3 heat sources touching one of its six faces (lava, magma block, fire, soul fire or campfire). With 3 sources, each craft has a 1 in 4 chance to blow the foundry up (explosion power 2.5).

| Output | Ingredients | Unlocked |
| --- | --- | --- |
| Ash Ingot | 1 Giant Ore, 1 Blazing Rock | Always |
| Cooling Water x2 | 2 Ice (vanilla), 2 Glass Bottle (vanilla) | Always |
| Drill | 6 Ash Ingot, 4 Blazing Rock, 4 Redstone (vanilla) | Always |
| Ice Bread x2 | 2 Bread (vanilla), 1 Ice (vanilla) | Always |
| Ash Hammer | 8 Ash Ingot, 1 Stick (vanilla) | Always |
| Thermal Helmet | 5 Ash Ingot | Always |
| Thermal Chestplate | 8 Ash Ingot | Always |
| Thermal Leggings | 7 Ash Ingot | Always |
| Thermal Boots | 4 Ash Ingot | Always |

#### Jailer's Table (World 3)

A three-pin lock pattern (pins 0 to 3) is rolled for the table. Press the pins in the right order; a wrong pin resets the input. The pattern changes after every craft.

| Output | Ingredients | Unlocked |
| --- | --- | --- |
| Labyrinth Map | 4 Paper (vanilla), 1 Sealed Fragment | Always |
| Lockpick Kit x2 | 4 Iron Nugget (vanilla), 1 Sealed Fragment | Always |
| Portable Trap x2 | 2 Iron Ingot (vanilla), 1 Sealed Fragment | Always |
| Dungeon Key | 3 Sealed Fragment, 4 Gold Nugget (vanilla) | Always |
| Cell Ration x2 | 1 Bread (vanilla), 1 Cooked Beef (vanilla) | Always |
| Jailer's Blade | 8 Sealed Fragment, 1 Stick (vanilla) | Always |
| Jailer Helmet | 5 Sealed Fragment | Always |
| Jailer Chestplate | 8 Sealed Fragment | Always |
| Jailer Leggings | 7 Sealed Fragment | Always |
| Jailer Boots | 4 Sealed Fragment | Always |

#### Lightning Forge (World 4)

Stores charge: +1 every 10 seconds during a thunderstorm when the sky is open above it, up to 8. Each craft uses 1 charge. The design mentions Storm Essence as an alternative charge, but the code does not accept it.

| Output | Ingredients | Unlocked |
| --- | --- | --- |
| Glider | 8 Ray Membrane, 4 Stick (vanilla), 2 Storm Essence | Always |
| Grappling Hook | 2 Celestial Crystal, 8 String (vanilla), 3 Iron Ingot (vanilla) | Always |
| Cloud Fruit x2 | 2 Apple (vanilla), 1 Storm Essence | Always |
| Lightning Lance | 8 Celestial Crystal, 1 Stick (vanilla) | Always |
| Celestial Helmet | 5 Celestial Crystal | Always |
| Celestial Chestplate | 8 Celestial Crystal | Always |
| Celestial Leggings | 7 Celestial Crystal | Always |
| Celestial Boots | 4 Celestial Crystal | Always |

#### Dark Altar (World 5)

Works only in complete darkness: the light level above the altar must be 0.

| Output | Ingredients | Unlocked |
| --- | --- | --- |
| Solar Lantern | 4 Storm Essence, 1 Lantern (vanilla), 2 Gold Ingot (vanilla) | Always |
| Sonar | 4 Shadow Shard, 2 Amethyst Shard (vanilla) | Always |
| Silence Balm x3 | 1 Shadow Shard, 1 Honey Bottle (vanilla) | Always |
| Diamond (vanilla) | 4 Diamond Fragment | Always |
| Mute Mushroom x2 | 2 Brown Mushroom (vanilla), 1 Shadow Shard | Always |
| Shadow Blade | 8 Shadow Shard, 1 Stick (vanilla) | Always |
| Nocturnal Helmet | 5 Shadow Shard | Always |
| Nocturnal Chestplate | 8 Shadow Shard | Always |
| Nocturnal Leggings | 7 Shadow Shard | Always |
| Nocturnal Boots | 4 Shadow Shard | Always |

#### Inverter (World 6)

Every gain has a flaw: anything with durability comes out already 25% worn.

| Output | Ingredients | Unlocked |
| --- | --- | --- |
| Gravity Boots | 6 Unstable Alloy, 2 Inverted Crystal | Always |
| Stabilizer x3 | 1 Unstable Alloy, 2 Quartz (vanilla) | Always |
| Flipped Apple x2 | 2 Apple (vanilla), 1 Inverted Crystal | Always |
| Mirror Blade | 8 Unstable Alloy, 1 Stick (vanilla) | Always |
| Mirror Helmet | 5 Unstable Alloy | Always |
| Mirror Chestplate | 8 Unstable Alloy | Always |
| Mirror Leggings | 7 Unstable Alloy | Always |
| Mirror Boots | 4 Unstable Alloy | Always |

#### Abyssal Press (World 7)

Must be deep underwater: water directly above the press and 8 blocks above it.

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

#### Time Workshop (World 8)

Accepts recipes only at dawn (time 22500 to 1500) or dusk (11500 to 13500) on the clock of the world it stands in. Inside World 8 that clock runs three times faster.

| Output | Ingredients | Unlocked |
| --- | --- | --- |
| Hourglass | 6 Temporal Sand, 2 Glass (vanilla), 1 Season Fragment | Always |
| Season Preserve x3 | 1 Season Fragment, 3 Glass Bottle (vanilla) | Always |
| Season Jam x2 | 4 Sweet Berries (vanilla), 1 Temporal Sand | Always |
| Scythe of Seasons | 8 Temporal Sand, 1 Stick (vanilla) | Always |
| Seasonal Helmet | 5 Temporal Sand | Always |
| Seasonal Chestplate | 8 Temporal Sand | Always |
| Seasonal Leggings | 7 Temporal Sand | Always |
| Seasonal Boots | 4 Temporal Sand | Always |

#### Terrain Anchor (World 9)

No condition to craft. Once placed, it protects everything within 16 blocks horizontally and 6 vertically from World 9 tremors, and stops Foundation Eaters within 6 blocks.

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

#### Final Loom (World 10)

No condition. It combines the final materials with gear from earlier worlds.

| Output | Ingredients | Unlocked |
| --- | --- | --- |
| Artisan's Blade | 8 Artisan's Thread, 1 Artisan's Shard, 1 Sporite Sword | Always |
| Artisan Helmet | 5 Artisan's Thread, 1 Chitin Helmet | Always |
| Artisan Chestplate | 8 Artisan's Thread, 1 Celestial Chestplate | Always |
| Artisan Leggings | 7 Artisan's Thread, 1 Diving Leggings | Always |
| Artisan Boots | 4 Artisan's Thread, 1 Gravity Boots | Always |
| Workshop Feast | 1 Root Broth, 1 Ice Bread, 1 Cloud Fruit, 1 Season Jam | Always |

## Terrain blocks

Ores need the correct tool. Stone, brick and station blocks are mined with a pickaxe, moss, sand and soils with a shovel, wood with an axe. Every world also generates its glowing block in small patches.

### World 1: Toxic Jungle

| Block | Type | Drops |
| --- | --- | --- |
| Spore Moss | Soft (shovel) | itself |
| Rootstone | Stone (pickaxe) | itself |
| Spore Bloom | Light level 13 | itself |
| Sporite Ore | Ore (pickaxe, correct tool needed) | Sporite |
### World 2: Giant Veins

| Block | Type | Drops |
| --- | --- | --- |
| Ashrock | Stone (pickaxe) | itself |
| Ember Stone | Light level 13 | itself |
| Giant Vein | Giant ore (pickaxe, correct tool needed) | Giant Ore |
| Blazing Rock Ore | Ore (pickaxe, correct tool needed) | Blazing Rock |
### World 3: Endless Dungeon

| Block | Type | Drops |
| --- | --- | --- |
| Dungeon Brick | Brick (pickaxe) | itself |
| Sealed Brick | Unbreakable | itself |
| Cold Lamp | Light level 13 | itself |
| Sealed Ore | Ore (pickaxe, correct tool needed) | Sealed Fragment |
### World 4: Storm Archipelago

| Block | Type | Drops |
| --- | --- | --- |
| Skygrass | Soft (shovel) | itself |
| Cloudstone | Stone (pickaxe) | itself |
| Storm Glass | Light level 13 | itself |
| Celestial Crystal Ore | Ore (pickaxe, correct tool needed) | Celestial Crystal |
### World 5: Lightless Deep

| Block | Type | Drops |
| --- | --- | --- |
| Umbral Stone | Stone (pickaxe) | itself |
| Umbral Moss | Soft (shovel) | itself |
| Faint Glow | Light level 13 | itself |
| Diamond Fragment Ore | Ore (pickaxe, correct tool needed) | Diamond Fragment |
### World 6: Upside Realm

| Block | Type | Drops |
| --- | --- | --- |
| Inverted Stone | Stone (pickaxe) | itself |
| Mirror Glass | Glass, see-through | itself |
| Prism Moss | Soft (shovel) | itself |
| Unstable Alloy Ore | Ore (pickaxe, correct tool needed) | Unstable Alloy |
### World 7: Pressure Ocean

| Block | Type | Drops |
| --- | --- | --- |
| Abyssal Sand | Soft (shovel) | itself |
| Trench Rock | Stone (pickaxe) | itself |
| Pressure Coral | Light level 13 | itself |
| Abyssal Salt Ore | Ore (pickaxe, correct tool needed) | Abyssal Salt |
### World 8: Hastened Seasons

| Block | Type | Drops |
| --- | --- | --- |
| Chrono Grass | Soft (shovel) | itself |
| Hourstone | Stone (pickaxe) | itself |
| Temporal Sand Block | Soft (shovel) | itself |
| Season Ore | Ore (pickaxe, correct tool needed) | Season Fragment |
### World 9: Restless Ground

| Block | Type | Drops |
| --- | --- | --- |
| Living Rock | Stone (pickaxe) | itself |
| Flesh Stone | Soft (shovel) | itself |
| Pulse Vein | Light level 13 | itself |
| Terrain Ore | Ore (pickaxe, correct tool needed) | Terrain Fragment |
### World 10: The Giant Workshop

| Block | Type | Drops |
| --- | --- | --- |
| Giant Plank | Wood (axe) | itself |
| Workshop Felt | Soft (shovel) | itself |
| Lacquer Glow | Light level 13 | itself |
| Thread Spool | Ore (pickaxe, correct tool needed) | Artisan's Thread |
