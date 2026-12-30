# Titan

A horned monster 2.2 times the player's size, with the most health and the hardest punches.

!!! info "Status"

    Current. Last verified: 2026-12-28 in Studio, one player on keyboard.

## At a glance

| Concern | Details |
| --- | --- |
| Server | `Systems.Titan.Titan`, `TitanBody` |
| Client | `Client.Titan.TitanControl`, `TitanView` |
| Tuning | `Content.Titan` |
| Assets | `Assets.Titan` (15 pieces, sounds) |
| Input | Context `Titan` |

## Controls

| Ability | Keyboard | Gamepad | Numbers |
| --- | --- | --- | --- |
| Punch, every third one a pound | Left click | RT | 110, pound 220 |
| Rock: ripped out of the street | Right click | LT | 170, radius 17, every 3.5 s |
| Leap: hold for higher | Space | A | Up to 130 studs up |
| Dive out of a leap | X | X | Lands up to 35% harder |
| Charge: shoulder through everybody | R | Y | 130, every 6 s |
| Thunderclap | G | B | 240, 100 studs, every 13 s |
| Rage | Q | LB | 9 s: hits 1.4 times as hard, runs 1.3 times as fast, heals 32 a second |
| Finisher | F | D-pad right | [Finishers](FINISHERS.md) |

## How it works

- Changing needs 15 studs of room overhead. It takes 1.5 s to grow, then 1.7 s of roaring in which it can move but not
  strike. The attribute `Titan` is `"Growing"`, then `"On"`.
- It heals 40 a second once nobody has hurt it for 4 seconds.
- Landing from a leap does damage by how high the leap was, up to 170.
- The rock flies as `Rock` in `Content.Shots` and bends toward whoever is nearest to the aim.

## Verify changes

- Change under a low roof (it refuses) and in the open.
- Leap with a tap and with a full hold, and dive out of both.
- Rage ends after 9 s, and walk speed goes back to 34.
