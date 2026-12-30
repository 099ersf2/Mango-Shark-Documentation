# Thor

The thunder god of the Norse myths: a red beard, iron gloves, and a hammer that comes back.

!!! info "Status"

    Current. Last verified: 2026-12-28 in Studio, one player on keyboard.

## At a glance

| Concern | Details |
| --- | --- |
| Server | `Systems.Thor.Thor` |
| Client | `Client.Thor.ThorControl`, `ThorView`, `Client.Body.Flight` |
| Tuning | `Content.Thor` |
| Assets | `Assets.Thor` (plates, the hammer, sounds) |
| Input | Context `Thor` |

## Controls

| Ability | Keyboard | Gamepad | Numbers |
| --- | --- | --- | --- |
| Hammer: hold, every third one heavy | Left click | RT | 58, heavy 135 |
| Throw: goes on to 2 others near by | Right click | LT | 90, then 60 each, every 3 s |
| Drop out of the sky | X | Y | Up to 130, every 6 s |
| Charge the hammer with lightning | E | LB | 9 s, every 20 s |
| Storm where he looks | R | X | Bolts of 38 for 5 s, then 120, every 24 s |
| Fly | Jump twice | A twice | Up to 239.6 studs per second |
| Finisher | F | D-pad right | [Finishers](FINISHERS.md) |

## How it works

- **Lightning jumps** (`CHAIN`) from whoever was hit to up to 3 others within 28 studs, 32 damage each. Every third strike
  does it, and every strike of a charged hammer. A charged throw goes on to 3 more.
- **While the hammer is thrown** he doesn't have it, for at least 0.7 s.
- **Flying** is the power suit's module with Thor's own `FLY` numbers. Two quick jumps in the air stop it.
- `Packets.Thor.Arc` draws each jump of lightning.

## Verify changes

- Throw at a group of three and count the hits.
- Take off, land, and take off again. Walking sounds don't play in the air.
- Start a storm, turn back before it ends, and check nothing is left behind.
