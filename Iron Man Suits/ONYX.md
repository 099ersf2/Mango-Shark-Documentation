# Onyx

A panther of volcanic glass that lives on kinetic energy: running, falling and being hit all charge it.

!!! info "Status"

    Current. Last verified: 2026-12-28 in Studio, one player on keyboard.

## At a glance

| Concern | Details |
| --- | --- |
| Server | `Systems.Onyx.Onyx` |
| Client | `Client.Onyx.OnyxControl`, `OnyxView`, `OnyxMeter` |
| Tuning | `Content.Onyx` |
| Assets | `Assets.Onyx` (plates, sounds) |
| Input | Context `Onyx` |

## Energy

It holds 100 and starts with 25. The attribute `OnyxEnergy` is 0 to 1.

| Gains | How much |
| --- | --- |
| Running | 4 a second at walking speed, up to 1.6 times that |
| Falling | 0.35 per stud from 8 studs on, 45 at most |
| Being hurt | 0.8 per point of damage |
| Claws that hit | 3 per target |
| Absorbing a hit | 1.8 per point of damage |

Full energy makes the claws hit half as hard again.

## Controls

| Ability | Keyboard | Gamepad | Numbers | Costs |
| --- | --- | --- | --- | --- |
| Claws: hold, every third one both | Left click | RT | 42, both 90 | |
| Absorb: hold | Right click | LT | Every hit does nothing, up to 2.6 s | |
| Energy shot | E | LB | 66, radius 7 | 12 |
| Shield | Q | B | Takes 170 damage, up to 9 s | 30 |
| Super jump | X, or jump twice | Y, or A twice | | 25 |
| Explosion | R | X | 70 to 270, 15 to 34 studs | All of it, at least 25 |
| Finisher | F | D-pad right | [Finishers](FINISHERS.md) | |

## How it works

- Absorbing and the shield plug into `Combat.BlockHit`. Claw damage plugs into `Combat.Damage`, and energy from hits into
  `Combat.Hit`. See [Extension points](COMBAT.md#extension-points).
- The shot flies as `Kinetic` in `Content.Shots`.
- `OnyxMeter` draws the energy over the health: glass shards that light up from the middle out.

## Verify changes

- Stand still: energy doesn't rise. Run, jump off a roof, and get hit: it does.
- Explode with 25 and with 100 energy and compare the damage and the reach.
