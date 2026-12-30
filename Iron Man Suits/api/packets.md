# Packets

Every message of this game, one child module of `ReplicatedStorage.Modules.Shared.Packets` for each group.

```lua
local Packets = require("@Shared/Packets")
```

## Heroes

`Titan`, `Weaver`, `Size`, `Dread`, `Thor` and `Onyx` have the same three:

| Packet | Direction | Arguments |
| --- | --- | --- |
| `Act` | client → server | What, which way or where. The Titan and the Weaver add a number: how much |
| `Acted` | server → clients | Who, what, where or which way, how much |
| `Refused` | server → one client | Why not, as a sentence |

What `Act` can be:

| Group | Acts |
| --- | --- |
| All | `Change`, `Revert` |
| `Titan` | `Punch`, `Pound`, `Clap`, `Leap`, `Dive`, `Land`, `Rock`, `Rush`, `Rage` |
| `Weaver` | `Punch`, `Heavy`, `Shot`, `Line`, `Land`, and for others to see: `Swing`, `Zip`, `Pull`, `Release`, `Mode` |
| `Size` | `Small`, `Normal`, `Large`, `Punch`, `Heavy`, `Dart`, `DartHit`, `Stomp`, `Rush`, `Grab`, `Throw`, `Drop`, `Escape` |
| `Dread` | `Blast`, `WardUp`, `WardDown`, `Vortex`, `Step` |
| `Thor` | `Strike`, `Throw`, `Drop`, `Land`, `Charge`, `Storm`, `FlyUp`, `FlyDown` |
| `Onyx` | `Claw`, `AbsorbUp`, `AbsorbDown`, `Shot`, `Shield`, `Leap`, `Burst` |

Two have one more: `Thor.Arc` (lightning from here to there) and `Size.Collapse` (this building falls).

## Power suit: `Suit`

| Packet | Direction | Arguments |
| --- | --- | --- |
| `Act` | client → server | What, from where, which way: `Recall`, `TakeOff`, `Punch`, `Blast`, `BodyCam`, `Mask`, `Fly`, `Land`, `Flares`, … |
| `Acted` | server → clients | Who, what, where |
| `Lock` | client → server | The `NpcId` the helmet is locked on, or 0 |
| `Rocket` | server → clients | Number, owner, from, velocity, target's `NpcId` (or 0), goal |
| `RocketTurn` | server → clients | Number, new goal (a flare) |
| `RocketEnd` | server → clients | Number, where |

## Everything else

| Packet | Direction | Arguments |
| --- | --- | --- |
| `Npc.Hit` | server → attacker | Target's `NpcId`, where, whether that beat them |
| `Npc.Hurt` | server → victim | Share of health, where from |
| `Finisher.Act` | client → server | Which way they look |
| `Finisher.Acted` | server → clients | Who, which hero, the ground under them, which way |
| `Finisher.Refused` | server → one client | Why not |
| `Shots.Fly` | server → clients | Number, kind, owner, from, velocity, target's `NpcId` (or 0) |
| `Shots.End` | server → clients | Number, where |
| `Robots.Choose` | client → server | `"Robots"`, `"None"`, or a kind with a `Name` |
| `Robots.Acted` | server → clients | Which opponent, what, where, how long or wide |
| `Robots.Say` | server → clients | A line over the abilities |
| `BodyMaze.Act` | client → server | `Enter`, `Leave` or `Hit`, and which way |
| `BodyMaze.Drive`, `Driven` | client → server → the one controlled | Where to walk, and 1 to jump |
| `BodyMaze.Say` | server → one client | A line of text |
| `Hitboxes.Show` | server → who turned it on | The shape and its numbers |
| `UnreliablePackets.Look` | client → server | Where they look, in degrees up and left |
