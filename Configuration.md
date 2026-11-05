# Configuration

The mod reads `config/matriochka.json` when the game or server starts. If the file does not exist it is created with the default values. If it cannot be read, the defaults are used and a warning is logged.

## Default file

```json
{
  "progressionGates": true,
  "mobHealthMultiplier": 1.0,
  "mobDamageMultiplier": 1.0,
  "maxGroupSize": 8,
  "screenShake": true,
  "difficulty": "normal"
}
```

## Options

| Option | Default | Used in 0.1.0 | Effect |
| --- | --- | --- | --- |
| `progressionGates` | `true` | yes | Blocks enchanting tables and anvils before the World 2 boss, and the Nether and End before the World 2 and World 8 bosses. See [Progression gates](Progression-Gates) |
| `mobHealthMultiplier` | `1.0` | no | Planned: multiplies creature health |
| `mobDamageMultiplier` | `1.0` | no | Planned: multiplies creature damage |
| `maxGroupSize` | `8` | no | Planned: group size limit. The limit is hard-coded to 8 for now |
| `screenShake` | `true` | no | Planned: screen shake toggle (no shake effect exists yet) |
| `difficulty` | `"normal"` | no | Planned: Story, Normal, Nightmare and Hardcore modes from the design |

## Caveat

With `progressionGates` set to `false`, Cracked Dolls cannot be placed, because their placement is handled by the same event hook that checks the gates. Keep the gates on, or restore a broken world by planting a new Seed, until this is fixed.

## Planned difficulty modes (design)

| Mode | Enemy damage | On death | Other rules |
| --- | --- | --- | --- |
| Story | x0.7 | Inventory kept | To discover the content |
| Normal | x1 | Death chest | The reference |
| Nightmare | x1.3 | Death chest | One charge per Soul Cradle |
| Hardcore | x1.3 | Permanent death | A broken world is deleted |

These modes are not implemented yet.
