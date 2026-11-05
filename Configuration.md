# Configuration

The mod reads `config/matriochka.json` when the game or server starts. If the file does not exist it is created with the default values. If it cannot be read, the defaults are used and a warning is logged.

## Default file

```json
{
  "progressionGates": true,
  "mobHealthMultiplier": 1.0,
  "mobDamageMultiplier": 1.0,
  "maxGroupSize": 8,
  "difficulty": "normal"
}
```

## Options

| Option | Default | Effect |
| --- | --- | --- |
| `progressionGates` | `true` | Blocks enchanting tables and anvils before the World 2 boss, and the Nether and End before the World 2 and World 8 bosses. See [Progression gates](Progression-Gates) |
| `mobHealthMultiplier` | `1.0` | Multiplies the health of every Matriochka creature and boss |
| `mobDamageMultiplier` | `1.0` | Multiplies the damage of every Matriochka creature and boss |
| `maxGroupSize` | `8` | How many players a group can hold |
| `difficulty` | `"normal"` | `story`, `normal`, `nightmare` or `hardcore`, see below |

The multipliers apply to a creature the first time it thinks after spawning, and to a boss when it is summoned. Changing them does not touch creatures that already exist.

## Difficulty modes

| Mode | Creature and boss damage | Soul Cradles | Doll of Life |
| --- | --- | --- | --- |
| `story` | x0.7 | 3 charges | Saves you |
| `normal` | x1 | 3 charges | Saves you |
| `nightmare` | x1.3 | 1 charge | Saves you |
| `hardcore` | x1.3 | 1 charge | Never saves you |

The difficulty multiplies with `mobDamageMultiplier`. Cracked Dolls can be placed whatever the value of `progressionGates`.
