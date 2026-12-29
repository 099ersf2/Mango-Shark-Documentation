# Server systems

Modules in `ServerScriptService.Modules.Systems`. All run on the server.

## Heroes

Each answers `nil` when it worked, or a sentence to show the player.

| Module | Functions |
| --- | --- |
| `Suit.PowerSuit` | `Call(player)`, `TakeOff(player)`, `Clear(player)` (gone, the empty one too; no answer) |
| `Titan.Titan`, `Weaver.Weaver`, `Dread.Dread`, `Thor.Thor`, `Onyx.Onyx` | `Change(player)`, `Revert(player)` |
| `Size.SizeShift` | `Change(player)`, `Revert(player)`, `Shift(player, "Small" / "Normal" / "Large")` |

## WeaponService

`Systems.Suit.WeaponService`. Guide: [Combat](../COMBAT.md). `weapon` is an [attack
table](../AI_CODING_GUIDE.md#an-attack-is-a-table).

| Function | Returns | Does |
| --- | --- | --- |
| `Swing(player, weapon, direction, from?)` | `{ Model }` | Hits everybody in the arc, nearest first. `from`: a place other than the head |
| `Shoot(player, weapon, origin, direction, wanted?)` | `Vector3, Model?` | One straight shot: where it ended and whom it hit. `wanted`: whom they are locked on |
| `Strike(player, model, weapon, direction, share?)` | | Hits this one model. `share`: of the damage |
| `Rockets(player, weapon, sides, direction, locked?)` | | One rocket out of each shoulder in `sides` (`-1`, `1`) |
| `Flares(player)` | | Rockets after this player go for the flares |
| `Models()` | `{ Model }` | Everybody who can be hit |
| `Find(id)` | `Model?` | The model with this `NpcId` |

## Combat

`Systems.Combat.Combat`. What a hero's attack can't do through `WeaponService`.

| Function | Does |
| --- | --- |
| `ApplyHit(humanoid, damage, options?)` | A whole hit: [What a hit does](../COMBAT.md#what-a-hit-does). Options: `KnockbackDirection`, `KnockbackSpeed`, `BypassShield`, `Attacker`, `Item`, `Weapon` |
| `DealDamage(humanoid, damage, bypassShield?)` | Only blocking, shield and health |
| `Knockback(character, direction, speed)` | A short push |
| `TryGiveShield(humanoid, chance, amount)` | Adds to the `Shield` attribute |

## Shots, Hitboxes, SuitDamage

| Function | Does |
| --- | --- |
| `Shots.Fire(kind, owner, from, velocity, target, victims, done)` | Flies something from `Content.Shots`; `done(at, model?)` when it ends |
| `Hitboxes.Arc`, `Beam`, `Ball`, `Box` | Reports a shape to whoever has [hitboxes](../ADMIN.md#hitboxes) on |
| `Hitboxes.Set(player, on?)` | Turns the view on, off, or over |
| `SuitDamage.Reset(player)` | A whole suit again |
| `SuitDamage.Aim(player, point, direction?, count?)` | Where the next hit on their suit lands |

## Bodies

| Function | Does |
| --- | --- |
| `SizeBody.Dress(character, plates?, name?)` | Welds plates on a character, stretched to it. Returns the model; destroy it to take them off |
| `TitanBody.Dress`, `WeaverBody.Dress` | The same for these two, with `Undress(worn)` |
| `HeroBody.Make(kind)` | The body of a hero bot, not in the world yet |

## Robots

| Function | Does |
| --- | --- |
| `Robots.Beaten(count)` | For tests: this many robots are beaten already. 10 calls the Overmind |
