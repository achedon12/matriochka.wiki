# Roadmap and known limitations

Matriochka is an alpha. All ten worlds, their rules, creatures, bosses, stations and progression are playable, but a lot of the design document is still ahead. This page lists honestly what is missing and what is known to misbehave.

## Art and sound

- Every creature and boss has its own model, built part by part in `tools/mobs_hd` and `tools/bosses_hd.py`, with its own animations and one animation per attack. The GeckoLib files in `src/main/resources/assets/matriochka/geckolib` open directly in Blockbench.
- Block and item textures and the interface sprites are painted by code (`tools/paint.py`, `tools/gui.py`).
- There is no custom music or sound yet; the mod reuses vanilla sounds.

## Not implemented yet

**Story and endgame**

- World 0, the nesting of the ten Hidden Dolls, and the three endings (Seal, Absorb, Set down the tools).
- New Cycle (replaying with stronger enemies after an ending).
- Journal page texts: pages exist as items but have no content.
- Boss mutations driven by karma or world variants.

**Worlds**

- The miniature world preview inside a World Block, and the scale model of your base on the Titanic Workbench in World 10. World 10 is not built at giant scale yet.
- Effects between the inside and the outside of a World Block (heat leaking out, a moved block causing a quake inside, redstone opening doors, and so on).
- World variants chosen while a Seed hatches, and karma variants at +100 / -100.
- World 3 halls do not move: only the warning message is shown.
- World 5 lights do not burn out; the darkness comes from periodic Darkness pulses.
- World 6 gravity is a levitation pulse, not a real change of gravity direction by zone.
- World 9 tremors loosen surface blocks around the player; whole 16 x 16 zones do not move or close.

**Systems**

- The refuge doll: the `matriochka:refuge` dimension is registered, but there is no item or way to enter it and no interior.
- Layered armor and nesting chests that hold smaller chests (the Nesting Chest is a plain 27-slot chest).
- The Drill mines one block at a time and burns no fuel.
- Storm Essence as an alternative charge for the Lightning Forge; fermentation-dependent results at the Spore Vat; property swapping at the Inverter.
- Karma: black markets, pact and mutual-help quests, villager reactions on the Surface. Only prices and refusals react to karma.
- Soul gain bonus for Reaper gear, dodge for Prowler gear, boss materials for class upgrades.
- Multiplayer attack-speed scaling for bosses, the "take part in the last boss" rule, group leader commands, kicks and dissolution.
- Diamond removal from villager trades (diamonds are already gone from surface ores and vanilla loot chests).
- Accessibility options, the "inventory kept" rule of the Story mode and permanent death in Hardcore (see [Configuration](Configuration) for what the modes do today).
- Recipe viewer integration (EMI or JEI) and station automation.
- Dynamic music, cinematics and screen effects.
- Admin commands to list, repair, move or reset worlds, and to reset bosses.

## Known issues

No known bug is open. Report anything odd on the [issue tracker](https://github.com/achedon12/matriochka/issues).

## Release plan (from the design)

1. Private alpha on worlds 1 to 3.
2. Closed beta up to World 10.
3. Public 1.0 with the ten worlds, published on Modrinth and CurseForge for Fabric, tested on Lunar Client, with a trailer, this wiki and a Discord.

The design's priorities: P0 proves the concept on World 1 (done in code), P1 builds the reusable systems (attack system, stations, gates, classes, karma), P2 finishes the game (World 0, endings, variants, mutations, layered armor, nesting chests, miniature preview, New Cycle, difficulty modes, accessibility, music). Much of P0 and P1 is in 0.1.0; most of P2 is not.
