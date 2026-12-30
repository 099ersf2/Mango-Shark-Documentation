# Enemies and waves

!!! info "Status"

    Waves 1 to 5 played in Studio 2026-12-29. Later waves and bosses ran only in a server simulation in Edit mode.

## At a glance

| | |
| --- | --- |
| Module | `ServerScriptService.Modules.Systems.TowerDefense.EnemyService` |
| Definitions | `ReplicatedStorage.Content.TowerDefense.Enemies`, one child ModuleScript per enemy |
| Waves | `ReplicatedStorage.Content.TowerDefense.Waves` |
| Models | `ReplicatedStorage.Assets.Enemies.<Id>`: an invisible anchored `Root` with a `Body`, `Face` and sometimes `Gear` |
| Path | `Workspace.TowerDefense.Map.Waypoints`: parts named `1`, `2`, `3`… |
| Client | `Client.TowerDefense.Visuals` (health bars, shield bubbles, effects, [death sounds](SOUNDS_AND_ART.md#enemy-deaths)) |

## The enemies

| Enemy | From wave | Passive / ability |
| --- | --- | --- |
| Runner | 1 | — |
| Speedy | 3 | Fast, fragile |
| Tank | 5 | Armor 3, slow |
| Glitch | 7 | Camo |
| Medic | 9 | Heals enemies within 10 studs by 15% every 4 s |
| Splitter | 11 | Splits into 3 Minis on death |
| Guard | 13 | Shield (40 at wave 1) taken before health |
| Berserker | 15 | Below half health, runs 1.8× faster |
| Troll | 17 | Heals 4% a second unless it is burning |
| Summoner | 22 | Calls 2 Minis every 6 s |
| Warlord (boss) | 10 | Armor 3, can't be slowed, stuns towers within 15 studs for 3 s every 8 s |
| Broodmother (boss) | 20 | No armor; 3 Minis every 5 s |
| Overlord (last boss) | 30, then every 10 | Armor 8, stuns within 16 studs, 1.4× faster below 40% health |

Health, speed, reward and base damage are wave-1 values in each enemy's file; the header of
`Content.TowerDefense.Enemies` lists every field.

![Glitch, Medic and Summoner](assets/img/glitch-and-summoner.jpg){ loading=lazy }

**Glitch** is a slime torn between worlds. It is see-through because of its camo: it fades in and out, and shows best when it jumps. `Client.TowerDefense.Visuals.GlitchFx` moves its parts: `Cyan` and `Pink` (its copies)
sway and stay on its left and right as the camera sees it, `SliceLow` and `SliceHigh` slide, and every second or two it all jumps apart for a moment. Pixels drift off it, and when it
dies the copies float apart, matching its sound. Only looks: where it is and what can hit it don't change.

The **Summoner** is a coach: it shouts through a megaphone, with two Minis in its backpack.

Both were made in Blender by code, in the owner's `Tower Defense/Models/enemies/` folder (`build.py`).

## Waves

`Waves.Build(wave)` gives each wave a budget (`6 + 3.5 × wave + 0.6 × wave^1.6`; the first four are 6, 9, 14 and 19)
and buys enemies that have unlocked with it, at random, in groups; an enemy that unlocked in the last 3 waves is
picked twice as often. Every 10th wave has one boss, with 60% of the budget for the rest.

| Wave | 1 | 5 | 10 | 20 | 30 |
| --- | --- | --- | --- | --- | --- |
| Health × | 1.00 | 1.42 | 2.09 | 3.97 | 6.55 |

Past wave 30 (endless mode) health also multiplies by 1.06 every wave.

Speed grows 1% a wave (at most +35%) and rewards 4% a wave. Spawning waits while `MAX_ENEMIES` (160) are alive.

## Movement

The server moves every enemy's anchored `Root` along the waypoints each frame with `workspace:BulkMoveTo`; welded
parts follow. An enemy's progress is its distance along the path, which is what "First" and "Last" targeting compare.
Clients only draw: attributes `Health`, `MaxHealth`, `Shield`, `MaxShield`, `Camo`, `Boss`, `Enraged` feed the bars.

## Limits

- Paths must be straight segments between waypoints. Placement assumes axis-aligned path parts (their bounding boxes
  are used to keep towers off them).
