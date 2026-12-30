# Power suit

A red flying suit of armor that comes out of the sky in pieces. Each piece has its own health and its own job.

!!! info "Status"

    Current. Last verified: 2026-12-28 in Studio, one player on keyboard. Two suits fighting each other is
    **not verified**.

## At a glance

| Concern | Details |
| --- | --- |
| Server | `Systems.Suit.PowerSuit`, `SuitDamage`, `WeaponService` |
| Client | `Client.Suit.*`, `Client.Body.Flight`, `Client.Combat.LockOn`, `Client.Combat.Threat` |
| Tuning | `Content.PowerSuit` |
| Assets | `Assets.PowerSuit` (17 pieces, the call song), `Assets.IronSuit` (suit sounds and the AI voice) |
| Input | Context `Suit` |

## Controls

| Ability | Keyboard | Gamepad | Needs |
| --- | --- | --- | --- |
| Punch (every third one is a smash) | Left click | RT | A hand; both lower arms for the smash |
| Blast | Right click | LT | Right hand |
| Unibeam: 2.9 s charge, 170 damage | E | LB | Chest |
| Rockets: 3 from each shoulder | R | X | An upper arm |
| Flares | Q | D-pad right | Back |
| Dive, and slam into the ground | X | D-pad down | An upper leg for the slam |
| Finisher | G | B | Chest |
| Mask up or down | H | D-pad left | Mask |
| Fly | Jump twice | A twice | A foot; both feet to boost, the back for top speed |

## Calling it

There are three ways it comes on (`Shared.Items.SuitCall`, player attribute `SuitCall`):

| Kind | When | Ready after |
| --- | --- | --- |
| Full call | No empty suit is standing anywhere | 13.2 s, with the whole scene |
| `Recall` | They took one off before | 4.3 s: the pieces fly from where it stands |
| `StepIn` | They are within 14 studs of their empty suit | 4.4 s: it opens, they step inside, it closes |

`STEPS` in the content says when each piece clicks on. `Client.Suit.SuitScene` films those moments, so change both
together. Taking the suit off leaves an empty one behind the player.

## Armor and pieces

- Every piece adds armor to the wearer's health, 479 in all. Hits use up the armor first. Only when no piece is left do
  they hurt the player.
- A hit lands on a real place, and the nearest piece takes it. What that piece can't take goes on to the next.
- A piece at 0 is gone until the next call, and takes its share out of the maximum health.
- `NEEDS` lists what each ability needs. Without it the tile shows a red cross.

**Runs on:** both.

```lua
local SuitParts = require("@Shared/Items/SuitParts")

local health = SuitParts.Health(player) -- { Chest = 130, RightHand = 60, ... }
```

## Flying

Forward goes where they look and jump goes up. Boost reaches 190 studs per second, and after 1.1 s of boosting it goes on
to 239.6 (150 mph), the most the suit ever does. Thor flies with the same module, `Client.Body.Flight`.

## Rockets, lock and flares

- Looking at somebody locks the helmet on them (6 degrees; more in the air). The lock holds within 35 degrees, and lets
  go 1.5 s after they are out of sight.
- With a lock, every rocket goes after that target. Without one they fly to where the player aims.
- The marker on the locked target is yellow, the others are not.
- Whoever is locked hears a beep, which gets faster as rockets come closer (`Client.Combat.Threat`).
- Flares burn for 3.5 s: rockets go for them instead, and nobody can lock on.

## Verify changes

- Call, take off, recall from far away, and recall from next to it.
- Break one piece at a time and check that its ability stops and maximum health drops.
- A second player who joins later sees the suit on whoever wears it.
