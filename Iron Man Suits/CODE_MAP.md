# Code map

Where every part of Iron Man [Suits] lives and how the parts talk. The template's own modules (loader, Scribe,
settings) are listed on the [Game Template](../game-templates/game-template.md#what-is-in-it) page.

## How the pieces talk

```text
 Client.<Hero>.<Hero>Control                           Systems.<Hero>.<Hero>
 ┌────────────────────────────┐  Packets.<Hero>.Act    ┌────────────────────────────────┐
 │ inputs, own attacks, tiles │ ─────────────────────▶ │ checks, cooldowns, body, state │
 └────────────────────────────┘                        └───────────────┬────────────────┘
 Client.<Hero>.<Hero>View                                              ▼
 ┌────────────────────────────┐  Packets.<Hero>.Acted  Systems.Suit.WeaponService (who was hit)
 │ what everybody sees, hears │ ◀─────────────────────                 ▼
 └────────────────────────────┘  player attributes      Systems.Combat.Combat (damage, blocking)
```

## Server: `ServerScriptService.Modules.Systems`

| Module | Job | Guide |
| --- | --- | --- |
| `Suit.PowerSuit` | Who wears the suit, where an empty one stands | [Power suit](POWER_SUIT.md) |
| `Suit.WeaponService` | What every blow, shot and rocket hits, for all heroes | [Combat](COMBAT.md) |
| `Suit.SuitDamage` | Which suit pieces a hit breaks | [Power suit](POWER_SUIT.md#armor-and-pieces) |
| `Titan.Titan`, `Titan.TitanBody` | The Titan, and its body | [Titan](TITAN.md) |
| `Weaver.Weaver`, `Weaver.WeaverBody` | The Weaver, and its body | [Weaver](WEAVER.md) |
| `Size.SizeShift`, `Size.SizeBody` | Size Shift. `SizeBody` also dresses Dread, Thor and Onyx | [Size Shift](SIZE_SHIFT.md) |
| `Micro.BodyMaze` | The maze inside a body | [Size Shift](SIZE_SHIFT.md#inside-a-body) |
| `Dread.Dread`, `Thor.Thor`, `Onyx.Onyx` | One hero each | [Dread](DREAD.md), [Thor](THOR.md), [Onyx](ONYX.md) |
| `Robots.Robots`, `Robots.HeroBody` | All opponents, and the bodies of hero bots | [Opponents](OPPONENTS.md) |
| `Combat.Combat`, `Combat.DamageLog` | Damage, shields, knockback, kill credit | [Combat](COMBAT.md) |
| `Combat.Shots` | Things that fly and hit later | [Combat](COMBAT.md#flying-shots) |
| `Combat.Finisher` | Every finisher but the power suit's | [Finishers](FINISHERS.md) |
| `Combat.Hitboxes` | Reports what was checked, for testing | [Admin commands](ADMIN.md#hitboxes) |

## Client: `ReplicatedStorage.Modules.Client`

| Folder | Modules |
| --- | --- |
| `Suit` | `SuitView` (the suit on everybody), `SuitControl`, `SuitHud` (inside the helmet), `SuitScene` (the call), `SuitBodyCam` (its finisher), `SuitImpact` (how hits feel), `SuitScan` |
| `Titan`, `Weaver`, `Size`, `Dread`, `Thor`, `Onyx` | `<Hero>View` and `<Hero>Control`; Onyx also has `OnyxMeter` |
| `Micro` | `MazeControl`, `MazeGuide` (arrows to an organ), `MicroWalk` |
| `Robots` | `RobotView`: poses, light, beams and sounds of every opponent |
| `Body` | `BodyMoves` and `BodyGait` (third-person poses), `BodyAim`, `ViewArms` (first person), `Flight`, `DoubleJump`, `AirBody`, `Aim` |
| `Combat` | `LockOn`, `Threat`, `HealthBars`, `Crosshair`, `ShotView`, `Finishers`, `SceneStage`, `HitboxView`, `NpcView` |
| `Camera` | `View` (first and third person), `Movement`, `PhoneSight` |
| `UI` | `AbilityHud`, `Powers`, `Opponents`, and `Kit` (`Icon`, `Glyph`, `Motion`, `Scale`, `Screens`, `Settings`) |
| `Core` | `Input`, `Pointer`, `Menus`, `ClientSignals`, and the template's UI modules |
| `Audio` | `FormSounds` (sounds of the heroes and robots), `SoundGroups`, `AudioSettings` |

## Shared and content

| Where | Holds |
| --- | --- |
| `Modules.Shared.Packets` | One child per system. See [Packets](api/packets.md) |
| `Modules.Shared.Items` | `BodyBox` (how big a body is to a hit), `SuitParts`, `SuitCall`, `RocketFlight`, `ShotFlight` |
| `Modules.Shared.Extensions` | How systems change each other. See [Combat](COMBAT.md#extension-points) |
| `Content` | `PowerSuit`, `Titan`, `Weaver`, `SizeShift`, `BodyMaze`, `Dread`, `Thor`, `Onyx`, `Robots`, `Finishers`, `Shots`, `FormSounds`, `Camera` |
| `Assets.<Hero>` | `Plates` or `Pieces` (one model per body part) and `Sounds` |

## In the world

| Path | What it is |
| --- | --- |
| `Workspace.Buildings` | The city. Parts with this name fall when a giant hits them and stand up again after 35 seconds |
| `Workspace.BodyVitels` | The maze inside a body. Each visit gets its own copy |
| `Workspace.Robots` | Every opponent, made when the server starts |
