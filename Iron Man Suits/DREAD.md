# Dread

Silver armor, a green cloak and raw energy. He takes hits with a force field and gives them back.

!!! info "Status"

    Current. Last verified: 2026-12-28 in Studio, one player on keyboard.

## At a glance

| Concern | Details |
| --- | --- |
| Server | `Systems.Dread.Dread` |
| Client | `Client.Dread.DreadControl`, `DreadView` |
| Tuning | `Content.Dread` |
| Assets | `Assets.Dread` (plates, sounds) |
| Input | Context `Dread` |

## Controls

| Ability | Keyboard | Gamepad | Numbers |
| --- | --- | --- | --- |
| Blast: hold | Left click | RT | 52, every 0.32 s, 260 studs |
| Force field: hold | Right click | LT | Takes 400 damage |
| Flash step | Q | B | 62 studs, every 2.6 s, not through walls |
| Vortex: pulls everybody in, then bursts | R | X | 210, radius 21, every 6 s |
| Finisher | F | D-pad right | [Finishers](FINISHERS.md) |

## How the force field works

1. While it is up, `Combat.BlockHit` answers true and the damage goes into the field. He walks slower and can't attack.
2. Letting go bursts everything it took back out, between 40 and 220 damage within 24 studs. Under 40 there is no burst.
3. At 0 it breaks: it bursts too, and can't go up again for 3 s.
4. Down, it fills again after 1 s, 50 a second. The attribute `DreadPower` is what is left, 0 to 1.

It answers for **every** hit on him, whoever made it, because it plugs into the [extension
point](COMBAT.md#extension-points) and not into an attack.

## Verify changes

- Hold the field while a robot shoots: health doesn't move and `DreadPower` drops.
- Let go after more than 40 damage and check the burst with [`hitboxes`](ADMIN.md#hitboxes).
- Aim the vortex at the sky: it refuses with "Look at the ground for the vortex."
