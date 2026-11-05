# Roadmap and known limitations

Matriochka 0.1.0 is an alpha. All ten worlds, their rules, creatures, bosses, stations and progression are playable, but a lot of the design document is still ahead. This page lists honestly what is placeholder, what is missing and what is known to misbehave.

## Placeholder art

- Every model, texture and animation is **procedurally generated** by `tools/gen.py` (`tools/models.py` for GeckoLib models and animations, `tools/paint.py` for textures, `tools/gui.py` for interface sprites). They are placeholders made to be replaced with hand-made art in Blockbench. The GeckoLib files in `src/main/resources/assets/matriochka/geckolib` open directly in Blockbench.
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
- The unstable state of a broken world (20 minutes with 50% more creatures) is recorded but has no effect.
- The Dusk Shade spawns at any time instead of only at dusk; Crawling Blocks and Mimics do not walk.

**Systems**

- The refuge doll: the `matriochka:refuge` dimension is registered, but there is no item or way to enter it and no interior.
- Layered armor and nesting chests that hold smaller chests (the Nesting Chest is a plain 27-slot chest).
- Food effects: the ten world dishes are plain food. Their effects (slower toxin, slower heat, quieter steps, gravity stability, longer breath) are checked by the rules but never set.
- The Drill mines one block at a time and burns no fuel.
- Storm Essence as an alternative charge for the Lightning Forge; fermentation-dependent results at the Spore Vat; property swapping at the Inverter.
- Karma: black markets, pact and mutual-help quests, villager reactions on the Surface. Only prices and refusals react to karma.
- Titles from quests are stored but not displayed.
- Soul gain bonus for Reaper gear, dodge for Prowler gear, boss materials for class upgrades.
- Multiplayer attack-speed scaling for bosses, the "take part in the last boss" rule, group leader commands, kicks and dissolution.
- Config: `mobHealthMultiplier`, `mobDamageMultiplier`, `maxGroupSize`, `screenShake` and `difficulty` are read but not applied. Difficulty modes (Story, Nightmare, Hardcore) and accessibility options do not exist yet.
- Diamond removal from vanilla chests and villager trades.
- Recipe viewer integration (EMI or JEI) and station automation.
- Dynamic music, cinematics and screen effects.
- Admin commands to list, repair, move or reset worlds, and to reset bosses.

## Known issues

- **Journal pages:** each structure always contains the same page number, so a world currently offers only 2 or 3 distinct pages out of 5. The "Find the 5 Journal pages" achievements cannot be earned.
- **Custom achievements:** 15 achievements rely on triggers that are not granted yet (see [Achievements](Achievements)).
- **Doll Peddler:** it does not spawn naturally, so the quest "The Peddler" needs `/summon matriochka:doll_peddler`.
- **Cracked Doll and config:** with `progressionGates` set to `false`, Cracked Dolls cannot be placed.
- **Rerolling a tool:** tools only have the Prospector class, but the Class Table still consumes the Chance Doll and the souls when you try to reroll one.
- **Guardian's Altar:** after the Guardian is beaten, the altar says "Sneak to wake it anyway" but wakes it even without sneaking.
- **Snare Flower rare drop:** its rare drop points to an item that does not exist, so it never drops.
- **World 8 day length:** the fast clock gives a day of about 6 minutes 40 seconds, not the 8 minutes written in the code comment and the design.
- **Soul Cradle and World Block protection:** any player can break them; cradles also work in boss arenas.
- **Seed duplicates:** several World Blocks of the same world can exist for one group (they all lead to the same parcel). The design wants a single access.

## Release plan (from the design)

1. Private alpha on worlds 1 to 3.
2. Closed beta up to World 10.
3. Public 1.0 with the ten worlds, published on Modrinth and CurseForge for Fabric, tested on Lunar Client, with a trailer, this wiki and a Discord.

The design's priorities: P0 proves the concept on World 1 (done in code), P1 builds the reusable systems (attack system, stations, gates, classes, karma), P2 finishes the game (World 0, endings, variants, mutations, layered armor, nesting chests, miniature preview, New Cycle, difficulty modes, accessibility, music). Much of P0 and P1 is in 0.1.0; most of P2 is not.
