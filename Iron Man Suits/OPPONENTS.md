# Opponents

Robots and hero bots that fight whoever has a power, so there is somebody to fight alone, too. Every player chooses their
own.

!!! info "Status"

    Current. Last verified: 2026-12-28 in Studio, one player: every opponent arrives, attacks on the ground and in the
    air, can be beaten and comes back. Two players with different opponents is **not verified**.

## At a glance

| Concern | Details |
| --- | --- |
| Server | `Systems.Robots.Robots`, `HeroBody` |
| Client | `Client.Robots.RobotView` (looks), `Client.UI.Opponents` (the menu) |
| Tuning | `Content.Robots` |
| Assets | `Assets.Robots` (three bodies, sounds). Hero bots wear the heroes' own assets |
| Input | `General.Foe` (B, right stick press), context `FoesMenu` |
| State | Player attribute `Foe`: `nil` or `"Robots"`, `"None"`, or a kind |

## Who there is

| Kind | Health | How it fights |
| --- | --- | --- |
| `Husk` | 170 | Flies around its target, shoots, rushes in |
| `Crusher` | 650 | Walks, slams, fires shells, jumps over buildings |
| `Overmind` | 2600 | The boss: fans of orbs, a beam, a burst, calls Husks. Faster below half health |
| `Suit` | 2800 | Flies; bolts, rockets and a chest beam |
| `Titan` | 4600 | Punches, slams, leaps, throws rocks |
| `Weaver` | 2400 | Fast; leaps in, webs, punches |
| `Size` | 2800 | Changes size: slams as a giant, darts when tiny |
| `Dread` | 2800 | Blinks away, blasts, and blocks with a force field |
| `Thor` | 2800 | Flies; throws the hammer, lightning from the sky |
| `Onyx` | 2600 | Claws and leaps, absorbs hits and gives them back |

## The robot army

This is what players get who chose nothing. Everybody who has the robots fights them together.

- 3 robots for the first player and 2 more for each other one, 8 at most. Every third is a Crusher.
- The first comes 11 s after somebody gets a power. A beaten one is replaced after 8 s.
- After 10 beaten robots the Overmind comes.

## A chosen opponent

- It comes for that player alone: it only goes for them and only hurts them. Others can hit it.
- It lands 38 to 62 studs away, 3 s after the choice, or once the player has a power.
- Beaten, it comes back after 8 s. If the player is without a power for 12 s, it leaves.
- Choosing another one makes the old one fly away.

**Runs on:** client.

```lua
local Packets = require("@Shared/Packets")

Packets.Robots.Choose:Fire("Thor") -- or "Overmind", "Robots", "None"
```

The server ignores a kind without a `Name`, the one they already have, and more than a few choices in a row.

## How a bot decides

Ten times a second a bot picks an attack that is ready and fits: far enough (`Least`), near enough (`Range`), not too high
(`High`), the right size (`When`), and with its target in sight unless it is `Blind`. Heroes pick among those by `Weight`.

- `Windup` is the warning before the hit. Bots and robots wait 0.9 s (`GAP`) between attacks on the same player.
- `By` runs another attack's code with different numbers. Thor's `HAMMER` is `BOLTS` with the shot `Hammer`.
- `Guard` on the model means it blocks every hit right now.
- Bots have no animations. `RobotView` poses their joints from what they are doing.

## Adding an opponent

1. A kind in `Content.Robots.KINDS` with a `Name`, `Color`, `Health`, `Speed`, `Keep` (how far it stays away) and attacks.
   For a hero also `Hero = true`, `Form` and `Cues` (which of the hero's sounds it plays).
2. A body: a model in `Assets.Robots.Models`, or for a hero a branch in `HeroBody.Make` (plates in
   `Assets.<Kind>.Plates` need no code).
3. A card in `Client.UI.Opponents`, and the next `Pick` action in `ReplicatedStorage.Input.FoesMenu`.
4. New attack code goes in `ATTACKS` in `Systems.Robots.Robots`, and its pose in `RobotView`.

## Verify changes

- Stand on the ground for 20 s, then on a roof for 20 s: it attacks in both places.
- Beat it, wait for the next one, choose somebody else, then **Nobody**: nothing is left in `Workspace.Robots`.
- Take off any `ForceField` before measuring damage: robots skip characters that have one.
