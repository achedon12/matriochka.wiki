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

| Mode | Creature and boss damage | Death | Soul Cradles | Doll of Life | World Blocks |
| --- | --- | --- | --- | --- | --- |
| `story` | x0.7 | The inventory and experience are kept | 3 charges | Saves you | A broken block leaves a Cracked Doll |
| `normal` | x1 | Death chest in the worlds | 3 charges | Saves you | A broken block leaves a Cracked Doll |
| `nightmare` | x1.3 | Death chest in the worlds | 1 charge | Saves you | A broken block leaves a Cracked Doll |
| `hardcore` | x1.3 | Permanent: you come back as a spectator | 1 charge | Never saves you | A broken block deletes its world for the group |

- **Story:** on death, nothing drops. Your inventory and experience wait on your player until you respawn, so a server stop in between loses nothing.
- **Hardcore:** a death is final for that player (creative players excepted).

The difficulty multiplies with `mobDamageMultiplier`. In a [New Cycle](Endings-and-New-Cycle#new-cycle), creatures and bosses also gain +50% health and +25% damage per cycle, on top of these settings. Cracked Dolls can be placed whatever the value of `progressionGates`.
