# Boss attacks

Every boss attack has its own hand-made animation, in three parts that follow the attack's timing (see [Bosses](Bosses#timing-windows)):

- **Windup**, during the warning: the boss shows what is coming, and holds its last pose until the strike. This is the tell to read.
- **Strike**: the blow itself, when the damage lands.
- **Recover**: the boss stays open and spent for exactly as long as its opening lasts, while it takes extra damage.

Each boss also has its own phase change and its own fall, which plays out for two seconds. The Artisan's Shadow keeps its animations in step with the world whose timing it borrows; the Unfinished's are cut for the shortest tier, the one it fights on.

For each attack below: two in-game shots (the held windup pose, then the strike, both on a test floor) and the contact sheet of the animation. A contact sheet has one row per part (windup, strike, recover) and frames at regular times; `python3 tools/anim_preview.py` in the mod repository renders them.

Contents: [Block Guardian](#block-guardian), [Spore Queen](#spore-queen), [Ash Titan](#ash-titan), [Grand Jailer](#grand-jailer), [Storm King](#storm-king), [Light Eater](#light-eater), [Your Double](#your-double), [Pressure Leviathan](#pressure-leviathan), [Master of Seasons](#master-of-seasons), [Heart of the Terrain](#heart-of-the-terrain), [The Unfinished](#the-unfinished), [The Artisan's Shadow](#the-artisans-shadow)

## Block Guardian

Surface. Its attacks and their numbers: [Bosses](Bosses#block-guardian).

### Punch

The right fist cocks back past the hip while the left guards, then drives straight ahead.

[[images/boss-moves/block_guardian_punch_windup.jpg|alt=Block Guardian, Punch: windup]]
[[images/boss-moves/block_guardian_punch_strike.jpg|alt=Block Guardian, Punch: strike]]

[[images/boss-anims/block_guardian/punch.png|alt=Block Guardian, Punch: contact sheet]]

### Shockwave

A double fist raised overhead with the torn blocks rising, then the ground is struck.

[[images/boss-moves/block_guardian_shockwave_windup.jpg|alt=Block Guardian, Shockwave: windup]]
[[images/boss-moves/block_guardian_shockwave_strike.jpg|alt=Block Guardian, Shockwave: strike]]

[[images/boss-anims/block_guardian/shockwave.png|alt=Block Guardian, Shockwave: contact sheet]]

### Torn Block

It stoops, tears the front block out of the ground, heaves it overhead and hurls it.

[[images/boss-moves/block_guardian_torn_block_windup.jpg|alt=Block Guardian, Torn Block: windup]]
[[images/boss-moves/block_guardian_torn_block_strike.jpg|alt=Block Guardian, Torn Block: strike]]

[[images/boss-anims/block_guardian/torn_block.png|alt=Block Guardian, Torn Block: contact sheet]]

### Phase change and fall

**Phase:** it falls apart into the arena and rebuilds itself, bigger, with a roar. **Fall:** staggers, its knees give, and it crumbles face first; its blocks drop around it.

[[images/boss-anims/block_guardian/phase_death.png|alt=Block Guardian: phase change and fall]]

## Spore Queen

World 1. Its attacks and their numbers: [Bosses](Bosses#spore-queen).

### Root Snare

She rears up on her stilts, scythes high, and drives both into the ground before her.

[[images/boss-moves/spore_queen_root_snare_windup.jpg|alt=Spore Queen, Root Snare: windup]]
[[images/boss-moves/spore_queen_root_snare_strike.jpg|alt=Spore Queen, Root Snare: strike]]

[[images/boss-anims/spore_queen/root_snare.png|alt=Spore Queen, Root Snare: contact sheet]]

### Toxic Cloud

The egg sac swells and pumps over her back, then bursts its spores as the wings beat.

[[images/boss-moves/spore_queen_toxic_cloud_windup.jpg|alt=Spore Queen, Toxic Cloud: windup]]
[[images/boss-moves/spore_queen_toxic_cloud_strike.jpg|alt=Spore Queen, Toxic Cloud: strike]]

[[images/boss-anims/spore_queen/toxic_cloud.png|alt=Spore Queen, Toxic Cloud: contact sheet]]

### Call of Sporelings

Rearing, wings spread and quivering, she calls with her head thrown back while the sac pulses ever harder, then she slams it down to drop her brood.

[[images/boss-moves/spore_queen_call_of_sporelings_windup.jpg|alt=Spore Queen, Call of Sporelings: windup]]
[[images/boss-moves/spore_queen_call_of_sporelings_strike.jpg|alt=Spore Queen, Call of Sporelings: strike]]

[[images/boss-anims/spore_queen/call_of_sporelings.png|alt=Spore Queen, Call of Sporelings: contact sheet]]

### Phase change and fall

**Phase:** she folds her wings around her body into a cocoon and shivers inside it. **Fall:** the stilts give way and splay, she drops on her belly, the wings droop to the ground.

[[images/boss-anims/spore_queen/phase_death.png|alt=Spore Queen: phase change and fall]]

## Ash Titan

World 2. Its attacks and their numbers: [Bosses](Bosses#ash-titan).

### Hammer Blow

The beam hammer swings up over the right shoulder and chops down diagonally.

[[images/boss-moves/ash_titan_hammer_blow_windup.jpg|alt=Ash Titan, Hammer Blow: windup]]
[[images/boss-moves/ash_titan_hammer_blow_strike.jpg|alt=Ash Titan, Hammer Blow: strike]]

[[images/boss-anims/ash_titan/hammer_blow.png|alt=Ash Titan, Hammer Blow: contact sheet]]

### Ash Spray

The left hand digs into the furnace in its chest, then flings the burning ash ahead.

[[images/boss-moves/ash_titan_ash_spray_windup.jpg|alt=Ash Titan, Ash Spray: windup]]
[[images/boss-moves/ash_titan_ash_spray_strike.jpg|alt=Ash Titan, Ash Spray: strike]]

[[images/boss-anims/ash_titan/ash_spray.png|alt=Ash Titan, Ash Spray: contact sheet]]

### Rising Lava

Both hands lift the hammer high, the forge in its chest beats harder, and it drives the anvil head into the ground.

[[images/boss-moves/ash_titan_rising_lava_windup.jpg|alt=Ash Titan, Rising Lava: windup]]
[[images/boss-moves/ash_titan_rising_lava_strike.jpg|alt=Ash Titan, Rising Lava: strike]]

[[images/boss-anims/ash_titan/rising_lava.png|alt=Ash Titan, Rising Lava: contact sheet]]

### Phase change and fall

**Phase:** the armour melts open; it throws its arms back and roars, the heart blazing. **Fall:** it lets the hammer fall, drops to its knees and topples backwards, the forge going out.

[[images/boss-anims/ash_titan/phase_death.png|alt=Ash Titan: phase change and fall]]

## Grand Jailer

World 3. Its attacks and their numbers: [Bosses](Bosses#grand-jailer).

### Chain Pull

The chain in its left hand swings back, lashes out ahead, and is hauled in.

[[images/boss-moves/grand_jailer_chain_pull_windup.jpg|alt=Grand Jailer, Chain Pull: windup]]
[[images/boss-moves/grand_jailer_chain_pull_strike.jpg|alt=Grand Jailer, Chain Pull: strike]]

[[images/boss-anims/grand_jailer/chain_pull.png|alt=Grand Jailer, Chain Pull: contact sheet]]

### Floor Cage

The key-staff rises high, the keys whirl, and its butt is struck on the floor.

[[images/boss-moves/grand_jailer_floor_cage_windup.jpg|alt=Grand Jailer, Floor Cage: windup]]
[[images/boss-moves/grand_jailer_floor_cage_strike.jpg|alt=Grand Jailer, Floor Cage: strike]]

[[images/boss-anims/grand_jailer/floor_cage.png|alt=Grand Jailer, Floor Cage: contact sheet]]

### Moving Walls

Arms spread like opening doors, robe billowing, keys flung wide; then the arms swing shut before it like two walls closing.

[[images/boss-moves/grand_jailer_moving_walls_windup.jpg|alt=Grand Jailer, Moving Walls: windup]]
[[images/boss-moves/grand_jailer_moving_walls_strike.jpg|alt=Grand Jailer, Moving Walls: strike]]

[[images/boss-anims/grand_jailer/moving_walls.png|alt=Grand Jailer, Moving Walls: contact sheet]]

### Phase change and fall

**Phase:** the arena becomes a cell; it thrusts the key-staff forward and turns it like a key in a lock. **Fall:** the robe empties and settles, the staff topples, and the prisoner's soul rises free.

[[images/boss-anims/grand_jailer/phase_death.png|alt=Grand Jailer: phase change and fall]]

## Storm King

World 4. Its attacks and their numbers: [Bosses](Bosses#storm-king).

### Gust

Wings drawn back and high, then clapped forward in one beat that throws the air ahead.

[[images/boss-moves/storm_king_gust_windup.jpg|alt=Storm King, Gust: windup]]
[[images/boss-moves/storm_king_gust_strike.jpg|alt=Storm King, Gust: strike]]

[[images/boss-anims/storm_king/gust.png|alt=Storm King, Gust: contact sheet]]

### Called Lightning

The trident is raised to the sky, crackling, then pointed down at the target.

[[images/boss-moves/storm_king_called_lightning_windup.jpg|alt=Storm King, Called Lightning: windup]]
[[images/boss-moves/storm_king_called_lightning_strike.jpg|alt=Storm King, Called Lightning: strike]]

[[images/boss-anims/storm_king/called_lightning.png|alt=Storm King, Called Lightning: contact sheet]]

### Shattered Islet

It rises high, wings spread, both fists joined over its crown with the orb blazing, then dives and hammers the islet apart.

[[images/boss-moves/storm_king_shattered_islet_windup.jpg|alt=Storm King, Shattered Islet: windup]]
[[images/boss-moves/storm_king_shattered_islet_strike.jpg|alt=Storm King, Shattered Islet: strike]]

[[images/boss-anims/storm_king/shattered_islet.png|alt=Storm King, Shattered Islet: contact sheet]]

### Phase change and fall

**Phase:** a whirlwind; it spins twice on its funnel with arms flung wide and roars from its beard. **Fall:** the storm leaves it; wings fold, the funnel unravels and it spirals down.

[[images/boss-anims/storm_king/phase_death.png|alt=Storm King: phase change and fall]]

## Light Eater

World 5. Its attacks and their numbers: [Bosses](Bosses#light-eater).

### Claw in the Dark

A foreleg rises with the claws hooked, then rakes down and across.

[[images/boss-moves/light_eater_claw_in_the_dark_windup.jpg|alt=Light Eater, Claw in the Dark: windup]]
[[images/boss-moves/light_eater_claw_in_the_dark_strike.jpg|alt=Light Eater, Claw in the Dark: strike]]

[[images/boss-anims/light_eater/claw_in_the_dark.png|alt=Light Eater, Claw in the Dark: contact sheet]]

### Lights Out

It sits back, lifts its head and opens its maw wide, then gulps the light down.

[[images/boss-moves/light_eater_lights_out_windup.jpg|alt=Light Eater, Lights Out: windup]]
[[images/boss-moves/light_eater_lights_out_strike.jpg|alt=Light Eater, Lights Out: strike]]

[[images/boss-anims/light_eater/lights_out.png|alt=Light Eater, Lights Out: contact sheet]]

### Silent Charge

It sinks low and stalks, rump twitching, then pounces a full block forward.

[[images/boss-moves/light_eater_silent_charge_windup.jpg|alt=Light Eater, Silent Charge: windup]]
[[images/boss-moves/light_eater_silent_charge_strike.jpg|alt=Light Eater, Silent Charge: strike]]

[[images/boss-anims/light_eater/silent_charge.png|alt=Light Eater, Silent Charge: contact sheet]]

### Phase change and fall

**Phase:** it sits and howls, head raised, feelers waving, the swallowed light flaring. **Fall:** the legs splay, it drops on its belly, the head hits the ground and the light leaks out.

[[images/boss-anims/light_eater/phase_death.png|alt=Light Eater: phase change and fall]]

## Your Double

World 6. Its attacks and their numbers: [Bosses](Bosses#your-double).

### Copied Strike

Your own sword swing, mirrored: blade up past the shoulder, then a fast chop across.

[[images/boss-moves/your_double_copied_strike_windup.jpg|alt=Your Double, Copied Strike: windup]]
[[images/boss-moves/your_double_copied_strike_strike.jpg|alt=Your Double, Copied Strike: strike]]

[[images/boss-anims/your_double/copied_strike.png|alt=Your Double, Copied Strike: contact sheet]]

### Copied Weapon

Its open hand reaches for yours as if reading it, snatches it closed, and the glass copy of your blade lunges straight at you.

[[images/boss-moves/your_double_copied_weapon_windup.jpg|alt=Your Double, Copied Weapon: windup]]
[[images/boss-moves/your_double_copied_weapon_strike.jpg|alt=Your Double, Copied Weapon: strike]]

[[images/boss-anims/your_double/copied_weapon.png|alt=Your Double, Copied Weapon: contact sheet]]

### Gravity Flip

It floats up, palms raised, starts to tip backwards, and turns head over heels.

[[images/boss-moves/your_double_gravity_flip_windup.jpg|alt=Your Double, Gravity Flip: windup]]
[[images/boss-moves/your_double_gravity_flip_strike.jpg|alt=Your Double, Gravity Flip: strike]]

[[images/boss-anims/your_double/gravity_flip.png|alt=Your Double, Gravity Flip: contact sheet]]

### Phase change and fall

**Phase:** it adopts your style; a full turn on the spot with its arms open, then a mocking salute. **Fall:** it kneels, then shatters: head, arms, sword and the copies drift apart and wink out.

[[images/boss-anims/your_double/phase_death.png|alt=Your Double: phase change and fall]]

## Pressure Leviathan

World 7. Its attacks and their numbers: [Bosses](Bosses#pressure-leviathan).

### Tail Lash

It coils the tail round to one side, then whips it across in a wave that runs to the fluke.

[[images/boss-moves/pressure_leviathan_tail_lash_windup.jpg|alt=Pressure Leviathan, Tail Lash: windup]]
[[images/boss-moves/pressure_leviathan_tail_lash_strike.jpg|alt=Pressure Leviathan, Tail Lash: strike]]

[[images/boss-anims/pressure_leviathan/tail_lash.png|alt=Pressure Leviathan, Tail Lash: contact sheet]]

### Charge

It draws back into an S, jaw ajar, fins folded, then rams a block forward.

[[images/boss-moves/pressure_leviathan_charge_windup.jpg|alt=Pressure Leviathan, Charge: windup]]
[[images/boss-moves/pressure_leviathan_charge_strike.jpg|alt=Pressure Leviathan, Charge: strike]]

[[images/boss-anims/pressure_leviathan/charge.png|alt=Pressure Leviathan, Charge: contact sheet]]

### Abyssal Pull

It raises its head and opens its maw impossibly wide, the lure dangling bright, then inhales the sea in a bulge that runs down its whole body.

[[images/boss-moves/pressure_leviathan_abyssal_pull_windup.jpg|alt=Pressure Leviathan, Abyssal Pull: windup]]
[[images/boss-moves/pressure_leviathan_abyssal_pull_strike.jpg|alt=Pressure Leviathan, Abyssal Pull: strike]]

[[images/boss-anims/pressure_leviathan/abyssal_pull.png|alt=Pressure Leviathan, Abyssal Pull: contact sheet]]

### Phase change and fall

**Phase:** the depth worsens; it thrashes and barrel-rolls, the roll running down to its tail. **Fall:** it goes limp, rolls belly up and sinks, the jaw slack and the tail drooping.

[[images/boss-anims/pressure_leviathan/phase_death.png|alt=Pressure Leviathan: phase change and fall]]

## Master of Seasons

World 8. Its attacks and their numbers: [Bosses](Bosses#master-of-seasons).

### Seasonal Strike

The staff is drawn across the body, then swept out in a wide arc.

[[images/boss-moves/seasons_master_seasonal_strike_windup.jpg|alt=Master of Seasons, Seasonal Strike: windup]]
[[images/boss-moves/seasons_master_seasonal_strike_strike.jpg|alt=Master of Seasons, Seasonal Strike: strike]]

[[images/boss-anims/seasons_master/seasonal_strike.png|alt=Master of Seasons, Seasonal Strike: contact sheet]]

### Seasonal Ground

The staff lifts high, the year-ring tilts, and it is driven into the earth.

[[images/boss-moves/seasons_master_seasonal_ground_windup.jpg|alt=Master of Seasons, Seasonal Ground: windup]]
[[images/boss-moves/seasons_master_seasonal_ground_strike.jpg|alt=Master of Seasons, Seasonal Ground: strike]]

[[images/boss-anims/seasons_master/seasonal_ground.png|alt=Master of Seasons, Seasonal Ground: contact sheet]]

### Season Shift

The right arm sweeps round the dial like a clock hand while the year spins, then both hands drive down and out as the season turns.

[[images/boss-moves/seasons_master_season_shift_windup.jpg|alt=Master of Seasons, Season Shift: windup]]
[[images/boss-moves/seasons_master_season_shift_strike.jpg|alt=Master of Seasons, Season Shift: strike]]

[[images/boss-anims/seasons_master/season_shift.png|alt=Master of Seasons, Season Shift: contact sheet]]

### Phase change and fall

**Phase:** the seasons overlap; arms wide, it shakes its antlers on four beats, ring and halo whirling. **Fall:** it withers like an old tree: knees bend, it bows, and topples slowly to one side.

[[images/boss-anims/seasons_master/phase_death.png|alt=Master of Seasons: phase change and fall]]

## Heart of the Terrain

World 9. Its attacks and their numbers: [Bosses](Bosses#heart-of-the-terrain).

### Ground Wave

One boulder fist rises high and pounds the ground in front.

[[images/boss-moves/terrain_heart_boss_ground_wave_windup.jpg|alt=Heart of the Terrain, Ground Wave: windup]]
[[images/boss-moves/terrain_heart_boss_ground_wave_strike.jpg|alt=Heart of the Terrain, Ground Wave: strike]]

[[images/boss-anims/terrain_heart_boss/ground_wave.png|alt=Heart of the Terrain, Ground Wave: contact sheet]]

### Living Wall

Both arms dig into the ground under it while the heart swells, then rip upward and forward, raising the earth before it.

[[images/boss-moves/terrain_heart_boss_living_wall_windup.jpg|alt=Heart of the Terrain, Living Wall: windup]]
[[images/boss-moves/terrain_heart_boss_living_wall_strike.jpg|alt=Heart of the Terrain, Living Wall: strike]]

[[images/boss-anims/terrain_heart_boss/living_wall.png|alt=Heart of the Terrain, Living Wall: contact sheet]]

### Chasm

Three heavy beats, each harder, arms spread gripping the ground; then both fists are raised and brought down together to split the floor.

[[images/boss-moves/terrain_heart_boss_chasm_windup.jpg|alt=Heart of the Terrain, Chasm: windup]]
[[images/boss-moves/terrain_heart_boss_chasm_strike.jpg|alt=Heart of the Terrain, Chasm: strike]]

[[images/boss-anims/terrain_heart_boss/chasm.png|alt=Heart of the Terrain, Chasm: contact sheet]]

### Phase change and fall

**Phase:** it beats its own heart with its fists, left, right, left, right, and roars. **Fall:** the beats slow and fade, the heart deflates, the arms slump and the earth falls out of the air.

[[images/boss-anims/terrain_heart_boss/phase_death.png|alt=Heart of the Terrain: phase change and fall]]

## The Unfinished

World 10. Its attacks and their numbers: [Bosses](Bosses#the-unfinished).

### Shell Stroke (shown as Shell Attack)

The doll rocks back on its base, brush raised high, and paints a slash across the air.

[[images/boss-moves/the_unfinished_shell_stroke_windup.jpg|alt=The Unfinished, Shell Stroke: windup]]
[[images/boss-moves/the_unfinished_shell_stroke_strike.jpg|alt=The Unfinished, Shell Stroke: strike]]

[[images/boss-anims/the_unfinished/shell_stroke.png|alt=The Unfinished, Shell Stroke: contact sheet]]

### Shell Lift (shown as Shell Attack)

The top half lifts off and turns, the inner doll rises with its core blazing, arms up; then the lid slams back down and the whole doll rocks.

[[images/boss-moves/the_unfinished_shell_lift_windup.jpg|alt=The Unfinished, Shell Lift: windup]]
[[images/boss-moves/the_unfinished_shell_lift_strike.jpg|alt=The Unfinished, Shell Lift: strike]]

[[images/boss-anims/the_unfinished/shell_lift.png|alt=The Unfinished, Shell Lift: contact sheet]]

### Shell Burst (shown as Shell Attack)

It spins on its base faster and faster, the lid rising, arms flung out; then halts and the lid bursts up off the inner doll before crashing back.

[[images/boss-moves/the_unfinished_shell_burst_windup.jpg|alt=The Unfinished, Shell Burst: windup]]
[[images/boss-moves/the_unfinished_shell_burst_strike.jpg|alt=The Unfinished, Shell Burst: strike]]

[[images/boss-anims/the_unfinished/shell_burst.png|alt=The Unfinished, Shell Burst: contact sheet]]

### Phase change and fall

**Phase:** a shell breaks and a new face is painted: the lid rises, spins a full turn and settles. **Fall:** a tiny final form; the two halves of the last shell fall away and only a small doll is left.

[[images/boss-anims/the_unfinished/phase_death.png|alt=The Unfinished: phase change and fall]]

## The Artisan's Shadow

World 0. Its attacks and their numbers: [Bosses](Bosses#the-artisans-shadow-world-0).

### Unfinished Stroke

Chisel set against the air, hammer high; one sculptor's blow drives it forward.

[[images/boss-moves/artisan_shadow_unfinished_stroke_windup.jpg|alt=The Artisan's Shadow, Unfinished Stroke: windup]]
[[images/boss-moves/artisan_shadow_unfinished_stroke_strike.jpg|alt=The Artisan's Shadow, Unfinished Stroke: strike]]

[[images/boss-anims/artisan_shadow/unfinished_stroke.png|alt=The Artisan's Shadow, Unfinished Stroke: contact sheet]]

### Borrowed Law

The hammer rises like a gavel over an open palm, the doll halves gather above, and the verdict falls on the palm.

[[images/boss-moves/artisan_shadow_borrowed_law_windup.jpg|alt=The Artisan's Shadow, Borrowed Law: windup]]
[[images/boss-moves/artisan_shadow_borrowed_law_strike.jpg|alt=The Artisan's Shadow, Borrowed Law: strike]]

[[images/boss-anims/artisan_shadow/borrowed_law.png|alt=The Artisan's Shadow, Borrowed Law: contact sheet]]

### Ten Prisons at Once

Down on one knee, it taps the ground faster and faster as if nailing the walls of ten cells at once, then one two-handed blow.

[[images/boss-moves/artisan_shadow_ten_prisons_windup.jpg|alt=The Artisan's Shadow, Ten Prisons at Once: windup]]
[[images/boss-moves/artisan_shadow_ten_prisons_strike.jpg|alt=The Artisan's Shadow, Ten Prisons at Once: strike]]

[[images/boss-anims/artisan_shadow/ten_prisons.png|alt=The Artisan's Shadow, Ten Prisons at Once: contact sheet]]

### Phase change and fall

**Phase:** every seam gives way; head, arms and the doll halves burst apart, then stitch back together. **Fall:** it kneels, lays its hammer and chisel on the ground and bows its head.

[[images/boss-anims/artisan_shadow/phase_death.png|alt=The Artisan's Shadow: phase change and fall]]
