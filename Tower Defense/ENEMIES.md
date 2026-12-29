# Enemies and waves

!!! info "Status"

    Built 2026-12-28. Wave building checked in Edit mode (waves 1, 5, 10, 20, 30). Enemy movement, passives and
    abilities not played yet.

## At a glance

| | |
| --- | --- |
| Module | `ServerScriptService.Modules.Systems.TowerDefense.EnemyService` |
| Definitions | `ReplicatedStorage.Content.TowerDefense.Enemies`, one child ModuleScript per enemy |
| Waves | `ReplicatedStorage.Content.TowerDefense.Waves` |
| Models | `ReplicatedStorage.Assets.TowerDefense.Enemies.<Id>`: an anchored `Root` with welded parts |
| Path | `Workspace.TowerDefense.Map.Waypoints`: parts named `1`, `2`, `3`… |
| Client | `Client.TowerDefense.Visuals` (health bars, shield bubbles, effects) |

## The enemies

| Enemy | From wave | Passive / ability |
| --- | --- | --- |
| Runner | 1 | — |
| Speedy | 3 | Fast, fragile |
| Tank | 5 | Armor 3, slow |
| Ghost | 7 | Camo |
| Medic | 9 | Heals enemies within 10 studs by 15% every 4 s |
| Splitter | 11 | Splits into 3 Minis on death |
| Guard | 13 | Shield (40 at wave 1) taken before health |
| Berserker | 15 | Below half health, runs 1.8× faster |
| Warlord (boss) | 10, 20, 30… | Armor 5, can't really be slowed, stuns towers within 15 studs for 3 s every 8 s |

Health, speed, reward and base damage are wave-1 values in each enemy's file; the header of
`Content.TowerDefense.Enemies` lists every field.

## Waves

`Waves.Build(wave)` gives each wave a budget (`6 + 3.5 × wave + 0.6 × wave^1.6`) and buys enemies that have unlocked
with it, at random, in groups; an enemy that unlocked in the last 3 waves is picked twice as often. Every 10th wave
adds one Warlord per 10 waves, with 60% of the budget for the rest.

| Wave | Enemies (one sample) | Health ×  |
| --- | --- | --- |
| 1 | 10 | 1.00 |
| 5 | 19 | 1.79 |
| 10 | 15 + boss | 3.32 |
| 20 | 32 + 2 bosses | 8.18 |
| 30 | 56 + 3 bosses | 15.44 |

Speed grows 1% a wave (at most +35%) and rewards 4% a wave. Spawning waits while `MAX_ENEMIES` (160) are alive.

## Movement

The server moves every enemy's anchored `Root` along the waypoints each frame with `workspace:BulkMoveTo`; welded
parts follow. An enemy's progress is its distance along the path, which is what "First" and "Last" targeting compare.
Clients only draw: attributes `Health`, `MaxHealth`, `Shield`, `MaxShield`, `Camo`, `Boss`, `Enraged` feed the bars.

## Limits

- Paths must be straight segments between waypoints. Placement assumes axis-aligned path parts (their bounding boxes
  are used to keep towers off them).
