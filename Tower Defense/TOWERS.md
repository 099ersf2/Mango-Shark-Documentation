# Towers and placement

!!! info "Status"

    On the owner's models in `ReplicatedStorage.Assets.Towers`. Played in Studio 2026-12-29: placing, upgrading,
    targeting and selling, with Sniper, Snowballer and Pyromancer. The other towers and the abilities ran only in a
    server simulation.

## At a glance

| | |
| --- | --- |
| Module | `ServerScriptService.Modules.Systems.TowerDefense.TowerService` (units: `UnitService`) |
| Placement rules | `ReplicatedStorage.Modules.Shared.TowerDefense.Placement` (server and client use the same check) |
| Models helper | `ReplicatedStorage.Modules.Shared.TowerDefense.Models` (clones and stands the owner's models) |
| Client | `Client.TowerDefense.Build` (hotbar, placing), `Client.TowerDefense.Picker` (which tower a click meant), `Client.TowerDefense.TowerPanel` (selected tower) |
| Stats | `ReplicatedStorage.Content.TowerDefense.Towers`, one ModuleScript per tower; units in `Content.TowerDefense.Units` |
| Models | `ReplicatedStorage.Assets.Towers.<Folder>.<Model>`, one model per level |
| Packets | `Packets.TowerDefense.Place / Upgrade / Sell / Target / Ability`, `UnreliablePackets.TDShot` |

## Stats live in modules, not attributes

Every number (cost, damage, range, cooldown, splash, burn, freeze, income, units) is in the tower's own module in
`Content.TowerDefense.Towers`. Nothing is read from model attributes. The models still have the attributes they came
with (`Range`, `Damage`, `PlacementCost`…). The game ignores them, so changing one does nothing. Change the module.

## The towers

| Tower | Folder | Cost | Levels | Attack | Heights | Ability (level) |
| --- | --- | --- | --- | --- | --- | --- |
| Pyromancer | `Pyromancer` | $100 | 5 | Continuous splash flame, burns | Ground, hill | Firestorm: everything in range burns 3× for 5 s (4) |
| Snowballer | `Snowballer` | $125 | 5 | Splash, freezes 0.25–0.65 s | Any | Deep Freeze: freezes everything in range 2.5 s, bosses 0.75 s (3) |
| Mortar | `Mortar` | $125 | 4 | Splash, long range; shells land after 1.15 s where the target will be | Cliff only | Barrage: 5 shells (3) |
| Farm | `Farm` | $250 | 5 | None: pays $75–850 after each wave | Ground only | — |
| DJ Booth | `DJ` | $300 | 5 | Support: towers in range attack 10–30% faster, see camo from 3 | Any | Drop the Beat: +50% for 10 s (3) |
| Military Base | `Base` | $400 | 4 | Spawner: sends Hummers up the path during waves | Ground only | Reinforcements: 2 Hummers now (3) |
| Sniper | `Sniper` | $200 | 5 | One enemy, very hard, far away | Hill, cliff | Headshot: 6× damage to the strongest in range (3) |
| Sunkeeper | `Sunkeeper` | $900 | 5 | Splash, burns | Ground, hill | — |
| Moon Reaper | `MoonReaper` | $1,900 | 5 | Splash, slows 15–30% | Ground, hill | — |

Sunkeeper and Moon Reaper only come from [daily rewards](DAILY.md). They take turns with up to four attacks, and new ones arrive at
levels 2, 3 and 5. Their models are built by `Models/daily-towers/build.py`.

Most level-1 stats come from the attributes the models had. Later levels and the upgrade costs are Claude's first
pass. Tune them in the modules. Selling gives back `SELL_REFUND` (60%) of everything spent on the tower. The
`Mortar` folder's models are spelled `MoaterLvl1`–`MoaterLvl4`, and the modules use that spelling.

On 2026-12-29 Pyromancer and Snowballer got more range and later-level damage, and Mortar more damage, because mixed
defenses kept losing to the wave 10 boss in simulated matches. They no longer match the models' attributes.

Three towers also have an Infinite version with its own stats and powers: [Infinite towers](SHOP.md#infinite-towers).

### Combos

Mortar and Sniper are `Heavy`. A heavy hit sets off what another tower started:

| Combo | On | Does |
| --- | --- | --- |
| Shatter | An enemy that is frozen, or thawed under 1.25 s ago | 50% more damage |
| Flashpoint | A burning enemy | Twice the burn it had left, at once |

The numbers are `BRITTLE_TIME`, `SHATTER_BONUS` and `FLASHPOINT` in `Config`. Set `Heavy = true` on any tower to let it
set them off.

### Score

Each tower counts what it dealt and beat (attributes `DamageDone`, `Kills`). The panel shows it, and the results
screen names the top tower.

### Hummers (Military Base units)

Stats are in `Content.TowerDefense.Units`. Models are in `Assets.Units.Hummer` (`HummerLvl1`–`HummerLvl3`).

- A Hummer drives from the base toward the enemies' spawn.
- Each enemy it touches takes damage equal to the Hummer's health left, and the Hummer loses that enemy's health
  plus shield. At 0 health it's gone.
- The level-3 Hummer also shoots the nearest enemy in 15 studs, for 2 damage every 0.25 s.
- A base keeps up to `MaxAlive` Hummers out at once. Kills by Hummers count for the base's owner.
- The `Assets.Units.Car` folder (driver and gunner rigs) isn't used. The Hummer models already include their driver.

## Classic models

The seven Classic characters were remodeled on 2026-12-30. They are made in Blender by `Models/classic` (its README has the steps and
asset ids), have 4,000 to 17,000 triangles per level, and share one palette picture, which also holds the face.

| In a level's model | Is |
| --- | --- |
| `Space` | The middle of the tower on the ground |
| `Body`, `Glow` | The painted part, and the Neon part. `Visuals.Motion` needs both, so low levels have a tiny hidden `Glow` |
| `Barrel`, `Arm`, `Snow` | The Minigunner's spinning barrel; the Snowballer's throwing arm and snowball |
| `Flame` | The Pyromancer's pale inner flame. A skin tints it (`Models.Paint`) |
| `Torso`, `Head`, `ArmL`, `ArmR`, `Ball` | The DJ and the disco ball, moved by `Visuals.Dance`. Its joints are constants there |
| Attribute `Muzzle` | Where shots leave the model |

## Anime models

Levels 1 to 5 of Galaxor, Glint, Lagoro, Sylvar and Zarek were remodeled on 2026-12-30 by `Models/anime` (its README has the steps and
asset ids). They have 7,000 to 16,000 triangles per level and one palette picture. Their feet are at 0 and their heads end at 3.12 studs,
like the Classic characters'; only hair and hats go higher.

| In a level's model | Is |
| --- | --- |
| `Space`, `Body`, `Glow` | As in the Classic models |
| `Light` | Flames and lights in more than one color: the palette with an emissive mask (SurfaceAppearance) |
| `Fist` | Lagoro's left fist. `Visuals.Fist` sends a copy of it to the enemy from the attribute `Socket`, his wrist |

The Infinite versions have [models of their own](SHOP.md#the-anime-infinites). Infinite Lagoro has a `Fist` too. The old level 6 models are
no longer used.

## Adding a tower

1. Put its models in `ReplicatedStorage.Assets.Towers.<Folder>`, one per level. The model can be built facing any
   way. The game stands it on the center of its `Space` part (or of its bounding box), resting on its lowest visible
   part. Invisible parts (`Aoe`, `Space`) are fine.
2. Add a ModuleScript to `Content.TowerDefense.Towers`, named after the tower's `Id`. Copy `Pyromancer` or
   `Snowballer` as a start. Set `ModelFolder` to the folder, and each level's `Model` to that level's model name.
3. Set `Attack` to `Single`, `Splash`, `Income`, `Support` or `Spawner`, and `Heights` to where it may stand.
   `Base` is half its width and depth in studs where it touches the ground, facing +X. Placement uses this and
   `Room`: studs around its middle that other towers' `Room` stays out of (1.5 when left out; 3 for wings, 2 for a wide weapon).
   `Footprint` only sizes its effects.
4. Give its `Universe` a `Scene` picture ([Interface](UI.md)). The header of `Content.TowerDefense.Towers` lists every field. `Order` sets its place in the hotbar.
5. A new ability also needs its code in `TowerService` (`useAbility`) and an effect in `Client.TowerDefense.Visuals`.
   Everything else needs no code.

## Placement and height

The map has three height levels, set by the `Height` attribute of each part in `Workspace.TowerDefense.Map.Placement`:

| Height | Parts | Range |
| --- | --- | --- |
| 0 Ground | `Ground` | ×1 |
| 1 Hill | `HillA`…`HillG` (top 4 studs up) | ×1.15 |
| 2 Cliff | `CliffB`, `CliffC`, `CliffD` (top 9 studs up) | ×1.3 |

A tower may stand where:

- its whole base, a rectangle turned with the tower, fits flat on one surface of an allowed height;
- it's off the path;
- it's clear of blockers (`Map.Blockers`: the base, the spawns, ramps) and of other towers' bases.

The base is what touches the ground, so a gun or an arm may hang over an edge. It used to be a circle about 3.3 studs
wide around a body of 2 × 2.2, which refused spots that looked free. Towers can now also stand closer together.

Two towers stand at least both their `Room`s apart (`Placement.Room`), so wings don't cover a neighbour. It is a circle because towers
turn to their enemies, and it doesn't count for the path or walls.

If the aimed spot is taken, `Placement.Nearest` slides the preview to the closest free one, up to 2.5 studs away with a
mouse and 4 with a finger. On a 3-stud grid of the map (2026-12-29), a Pyromancer fits on 1,961 of 3,136 points, and
2,502 with sliding. A search took about 2 ms at worst.

Range is measured on the ground plane, so a tower on a cliff isn't penalised for being high. To add a hill, add a
part to `Map.Placement` with `Height = 1`.

## A placed tower

A placed tower is a Model in `Workspace.TowerDefense.Towers` that holds:

- **Visual:** the level's model, swapped for the next level's model on upgrade.
- **Hitbox:** an invisible part the size of its base. The model's pivot is its footprint on the ground.

Its live state is kept as attributes: `TowerId`, `Level`, `Owner`, `Target`, `Height`, `Range` (with the height
bonus), `Buff`, `SeesCamo`, `AbilityReadyAt` and `StunnedUntil`. Its stats are not attributes. When the game uses a
model, it anchors it and turns off collisions and queries. It also removes the model's ClickDetectors and hides its
Humanoid name and health bars.

## Controls

| Intent | Keyboard and mouse | Gamepad | Touch |
| --- | --- | --- | --- |
| Pick a tower | Click a hotbar slot, or 1–8 | D-pad left / right | Tap a slot, or drag it onto the map |
| Aim | Mouse | Screen center | Drag the preview, or tap a spot |
| Place / select | Left click | R2 | PLACE button / tap a tower |
| Turn | R | L1 | TURN |
| Cancel | Q | B | CANCEL |
| Upgrade / ability | E / F | Y / X | Panel buttons |
| Match speed / auto skip | G / H | D-pad down / L2 | SPEED / AUTO buttons |
| Rift card | 1–3 or click | Select, then A | Tap |

The actions are in `ReplicatedStorage.Inputs.TowerDefense` (Input Action System). The preview is the level-1 model.
It shows green where the tower fits and red with the reason where it doesn't, and its range ring grows on high
ground.

On touch the preview stays where it is in the world, so the camera can be turned while placing. Turning the camera never
counts as a tap. While dragging, the preview rides above the finger.

Selecting doesn't need an exact hit. `Picker` takes the tower closest to the click on screen, with 16 px of extra room
for a mouse, 38 for a finger and 60 for a gamepad. On PC the tower under the pointer gets an outline.

## Attacking

Each frame, every tower that isn't stunned and has finished its cooldown attacks:

1. It picks a target in range by its targeting mode (First, Last, Strongest, Closest).
2. It hits that target (Single), or everything within its Splash of it.
3. Hits apply Slow, Freeze and Burn.

The Pyromancer is continuous (`Continuous = true` in its module). While it has a target, it deals
`Damage / Cooldown` per second (4/s at level 1) to everything within its Splash of that target, every frame, and
keeps them burning. Clients get a flame effect every 0.1 s, so it shows as one steady stream. Any tower can be made
continuous the same way.

Mortar shells are different: they're aimed where the target will be after `Flight` seconds, and they splash there
when they land. Clients draw the shell's arc.

Camo and armor work like this:

- Only towers that see camo can target camo enemies. A tower sees camo from its own level, or from a DJ Booth at
  level 3 or higher. Splash still hits camo enemies.
- Armor takes its value off every hit, but a hit always does at least 25% of its damage.
- Pierce ignores armor and does double damage to shields.

## Limits

- Each player can have `MAX_TOWERS_PER_PLAYER` (30) towers. A player's towers are removed when they leave.
- The models have Humanoids but no animations play.
