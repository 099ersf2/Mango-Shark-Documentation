# Attributes

State the server writes and clients read. Clients that join later get it too.

## On the player

| Attribute | Value |
| --- | --- |
| `Suit`, `Size`, `Dread`, `Thor`, `Onyx` | `"On"`, or nil |
| `Titan` | `"Growing"`, then `"On"` |
| `Weaver` | `"Bitten"`, then `"On"` |
| `Foe` | Chosen opponent: nil or `"Robots"`, `"None"`, or a kind |
| `Hitboxes` | They see [hitboxes](../ADMIN.md#hitboxes) |

### Power suit

| Attribute | Value |
| --- | --- |
| `SuitAt` | Server time of the call, or of taking it off |
| `SuitCall` | How it comes on: nil (full), `"Recall"`, `"StepIn"` |
| `SuitEmpty` | Where their empty suit stands (CFrame) |
| `SuitParts` | Health of each piece, in the order of `Content.PowerSuit.PARTS`. Read it with `Shared.Items.SuitParts` |
| `SuitMask`, `SuitFly` | The mask is down; flying |
| `LockedBy` | How many suits are locked on this player |
| `Flares` | Server time until which their flares burn |

### Other heroes

| Attribute | Value |
| --- | --- |
| `TitanRage` | The Titan is raging |
| `SizeMode` | `"Small"`, `"Normal"` or `"Large"` |
| `SizeHolds`, `SizeHeld` | A giant has somebody in its hand; and that is them |
| `SizeRush` | The giant is running |
| `DreadWard`, `DreadPower` | The force field is up; what is left of it, 0 to 1 |
| `ThorFly`, `ThorCharged` | Flying; lightning in the hammer |
| `OnyxEnergy` | 0 to 1 |
| `OnyxAbsorb`, `OnyxShield` | Absorbing; what is left of the shield, 0 to 1 |
| `MazeInside`, `MazeEnds` | Inside a body; server time they are thrown out |
| `MazeControl`, `Puppet` | Server time their control ends; somebody controls them |

## On characters and opponents

| Attribute | On | Value |
| --- | --- | --- |
| `NpcId` | Every model with a Humanoid | Its number in packets |
| `Shield` | Humanoid | Points that go before health |
| `LostLeftArm`, `LostRightArm`, `LostLeftLeg`, `LostRightLeg` | Character | That limb is gone |
| `Kind` | Opponent | Its kind in `Content.Robots` |
| `Flying`, `Guard`, `Angry` | Opponent | Flies; blocks every hit; the boss below half health |
| `Way` | Opponent | Where its beam points |

## Tags

| Tag | On |
| --- | --- |
| `SuitTarget` | Every model that can be fought. `WeaponService` adds it |
