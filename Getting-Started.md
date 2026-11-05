# Getting started

This page covers installation and your first half hour: from waking up with the Artisan's Scroll to standing in front of the World 1 Seed.

<!-- gui -->
## The Scroll and the Journal

![The Artisan's Scroll](https://achedon12.github.io/matriochka/shots/gui_scroll.png)
![The Journal, objective](https://achedon12.github.io/matriochka/shots/gui_journal_0.png)
![The Journal, quests](https://achedon12.github.io/matriochka/shots/gui_journal_1.png)
![The HUD in World 2](https://achedon12.github.io/matriochka/shots/gui_hud_w2.png)
<!-- /gui -->

## Requirements

| Requirement | Version |
| --- | --- |
| Minecraft Java Edition | 26.3 |
| Fabric Loader | 0.20 or newer |
| Fabric API | any build for 26.3 |
| GeckoLib | 5.5.7 or newer |
| Java | 25 |
| Just Enough Items (optional) | any build for 26.3: every station gets a recipe page |

The mod must be installed on the server and on every client. Singleplayer works the same way, since the logic runs on the integrated server.

## Installation

### Fabric launcher or a custom profile

1. Install Fabric Loader 0.20 or newer for Minecraft 26.3 with the official Fabric installer.
2. Download the Matriochka jar from the [GitHub releases](https://github.com/achedon12/matriochka/releases), or from Modrinth or CurseForge once it is listed there.
3. Download Fabric API and GeckoLib 5.5.7 (or newer) for 26.3.
4. Put the three jars in the `mods` folder of your game directory and start the Fabric profile.

### Modrinth App or CurseForge App

Create a Fabric 26.3 instance, add Matriochka, and let the app pull Fabric API and GeckoLib as dependencies. If it does not, add them by hand.

### Lunar Client

Lunar Client loads Fabric mods through its Fabric profile. Select the 26.3 Fabric profile, add Matriochka, Fabric API and GeckoLib to it, then launch. Lunar Client support for each Minecraft version depends on Lunar itself, so check that 26.3 Fabric is offered before installing.

### Server

Install the Fabric server launcher for 26.3, drop the three jars in the server `mods` folder and start it once. A `config/matriochka.json` file is created (see [Configuration](Configuration)).

## The first 30 minutes

1. **Read the Scroll.** On your first join you receive the Artisan's Scroll and its five pages open once. You can reopen it at any time with a right-click. Opening it completes the quest "Read Between the Lines" (5 Return Threads).
2. **Gather iron and wood.** The first Seed needs 16 Iron Ingots and 16 Oak Logs. Diamond ore does not generate on the Surface (see [Progression gates](Progression-Gates)).
3. **Find the Guardian's Sanctuary.** It is a disc of polished deepslate with a ring of eight stone pillars around an altar. It generates in the overworld about once every 24 x 24 chunks, so the nearest one is usually a few hundred blocks away.
4. **Wake the Block Guardian.** Use the Guardian's Altar. The boss has 300 health and teaches the attack pattern of every boss: announce, execute, opening (see [Bosses](Bosses)).
5. **Collect the rewards.** The Guardian drops its Guardian Core, a Matrix Workbench and 4 World Soil 0. Everyone in the fight gets 100 souls, and your Scroll becomes the Artisan's Journal, which holds the quest book.
6. **Craft the World 1 Seed** at the Matrix Workbench: Guardian Core, 16 Iron Ingots, 16 Oak Logs. Ingredients are taken straight from your inventory.
7. **Plant it.** Place World Soil 0, till it with a hoe, and use the Seed on it. The World 1 Seed needs water within 4 blocks. When the condition is met it charges for 10 seconds, then becomes a World Block. What you feed the planted Seed and what lies around it decide its variant, calm or wild (see [World variants](World-Variants-and-Mutations)), and where you plant it matters: a World Block stays linked to the 8 blocks around it (see [Effects between the scales](Effects-Between-the-Scales)).
8. **Enter.** Use the World Block. You arrive on a Threshold platform inside World 1. Use the Threshold (or a Return Thread) to come back.

## Tips for the first world

- Toxin rises all the time in World 1, except in water or rain. Bring the Filter Mask as soon as you can (Spore Vat: 2 Chitin, 8 Spores, 2 String) and carry Antidotes.
- The boss arena is 160 blocks south (positive Z) of the Threshold. A path of lanterns leads to it.
- Craft a Soul Cradle (4 Oak Planks, 1 Wool Thread, 2 Roots) and place it inside the world, so a death sends you back in rather than out.
- You have no Doll of Life layer yet. Your first layer comes from the World 1 boss.
- Keep the Journal pages you find in structure chests: they are read in the Journal's Pages tab, and they tell the story (see [The Artisan's Journal](Artisans-Journal)).
- Water placed around the World 1 Block slows the toxin inside for 5 minutes.

Next: [Core loop](Core-Loop).
