# Weaver

Bitten by a glowing spider: fast, strong, and swings on silk.

!!! info "Status"

    Current. Last verified: 2026-12-28 in Studio, one player on keyboard.

## At a glance

| Concern | Details |
| --- | --- |
| Server | `Systems.Weaver.Weaver`, `WeaverBody` |
| Client | `Client.Weaver.WeaverControl`, `WeaverView`, `Client.Body.AirBody` |
| Tuning | `Content.Weaver` |
| Assets | `Assets.Weaver` (pieces, the spider, sounds) |
| Input | Context `Weaver` |

## Controls

| Ability | Keyboard | Gamepad | Numbers |
| --- | --- | --- | --- |
| Swing | Hold Left Shift | RT | Reaches 190 studs, up to 165 studs per second |
| Zip to a point | C | RB | 210 studs |
| Jump; in the air, pull forward | Space | A | |
| Dive | X | B | Landing up to 120 |
| Punch, every third one heavy | Left click | X | 60, heavy 135 |
| Web shot | Right click | LT | 16; three within 4 s wrap somebody up for 3 s |
| Web bomb | E | LB | 70, radius 18, every 9 s: pulls everybody together and wraps them up |
| Finisher | F | D-pad right | [Finishers](FINISHERS.md) |

## How it works

- **Movement is the client's**, as walking is. `WeaverControl` takes the body away from the Humanoid
  (`Client.Body.AirBody`) and moves it itself; the server decides attacks and who is held.
- **Silk only holds on to real things.** In open ground there is nothing to swing from.
- A punch carries the Weaver up to 30 studs to whoever is in front.
- Walls: hold on, run along them, and jump off.
- The scene of the bite takes 3.6 s. `Weaver` is `"Bitten"`, then `"On"`.

## Verify changes

- Swing between buildings for a minute: the camera doesn't spin and the body doesn't stick.
- Three web shots hold somebody, and they get loose again after 3 s.
- The bomb pulls in a group and never the Weaver.
