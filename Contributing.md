# Contributing

Matriochka is open source under the MIT License (code only; models, textures and other art assets are all rights reserved by achedon12). This page explains how the project is built and where to make changes.

## Requirements

- Java 25 (the Gradle build targets release 25).
- Python 3 for the content generator.
- The vanilla world generation templates ship in `tools/vanilla`; `MC_DATA` can point to another extracted 26.3 data folder.
- For the sounds only: numpy and ffmpeg with libvorbis, needed only when a sound recipe changed (see [Sounds](Sounds#changing-a-sound)).

## Project layout

```
tools/              content table and generators
  content.py        single source of truth: worlds, items, blocks, mobs, bosses, structures, quests, achievements, classes
  ui_lang.py        hand-written interface strings (English and French)
  gen.py            generator: textures, models, lang files, data packs, Content.java
  models.py         GeckoLib model and animation generator
  paint.py          procedural texture painter
  gui.py            interface sprites
  sound.py          sound table: ids, subtitles, world music and ambience
  sfx.py, music.py, synth.py   sound recipes, the folk composer and the synthesizer
  site.py           website data (English and French)
src/main/java       server and common logic: worlds, rules, bosses, stations, karma, classes
src/client/java     renderers, HUD, Journal and station screens
src/gametest/java   showcase client game test
design/             original design notes (French)
```

## Regenerating content

Everything that comes from the content table is generated. Edit `tools/content.py` (or `tools/ui_lang.py` for interface text), then run from the repository root:

```sh
python3 tools/gen.py
```

It rewrites the textures, GeckoLib models and animations, the `en_us` and `fr_fr` lang files, the dimensions, biomes, structures, advancements and loot tables, and `src/main/java/fr/achedon12/matriochka/content/Content.java`. Do not edit generated files by hand; your changes would be overwritten.

Hand-written logic lives in Java: recipes in `content/Recipes.java`, world rules in `rules/WorldRules.java`, hatching conditions in `block/Blocks2.java`, the boss attack system in `entity/MatrioBoss.java`, creature behaviors in `entity/MatrioMob.java`, item uses in `item/MatrioItem.java`, commands in `command/MatrioCommand.java`, config in `world/Config.java`.

## Building and running

```sh
./gradlew build              # builds the mod jar into build/libs
./gradlew runClient          # starts a development client
./gradlew runClientGameTest  # showcase test: visits every world, wakes every boss, saves screenshots
./gradlew runClientGameTest -Prules   # the moving worlds: halls, burning lights, gravity columns, shifting ground
./gradlew runClientGameTest -Pstory   # hidden dolls, World 0, endings and the New Cycle
./gradlew runClientGameTest -Pscale   # variants, mutations, effects between the scales and the Maquette
./gradlew runClient -Pjei            # a development client with Just Enough Items
```

The showcase test creates a creative world, opens the Scroll and Journal, opens five stations, then enters worlds 1 to 10 and summons each boss, saving 1920 x 1080 screenshots. It doubles as a smoke test.

## Replacing placeholder art

The generated models are placeholders. To replace one:

1. Open `src/main/resources/assets/matriochka/geckolib/models/entity/<id>.geo.json` in Blockbench (GeckoLib plugin).
2. Keep the animation names the code triggers: the default walk and idle animations, `attack.strike` for creatures, and `attack.charge`, `attack.slam`, `attack.cast`, `attack.strike`, `misc.phase` and `misc.rest` for bosses.
3. Export the model, animation and texture over the generated files, and remove that entity from the generator if you do not want it overwritten on the next `gen.py` run.

## Translations

All text goes through lang files. Content names come from the `en` and `fr` fields of `tools/content.py`, interface strings from `tools/ui_lang.py`. To add a language, extend the generator to write another lang file.

## Reporting bugs

Open an issue on [GitHub](https://github.com/achedon12/matriochka/issues) with the Minecraft, Fabric Loader, Fabric API and GeckoLib versions, what you did, what you expected and the log. The [Roadmap](Roadmap) lists the known issues.
