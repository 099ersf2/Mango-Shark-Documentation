# Combat

How the game decides what an attack hits and what the hit does.

!!! info "Status"

    Current. Last verified: 2026-12-28 in Studio, one player against robots and bots. Hits between two real players are
    **not verified**.

## At a glance

| Concern | Details |
| --- | --- |
| Server | `Systems.Suit.WeaponService`, `Systems.Combat.Combat`, `Shots`, `Hitboxes`, `DamageLog` |
| Client | `Client.Combat.*`, `Client.Suit.SuitImpact` (how a hit feels) |
| Shared | `Shared.Items.BodyBox`, `ShotFlight`, `RocketFlight`, `Shared.Extensions` |

`WeaponService` started with the power suit and still sits in its folder. Every hero uses it.

## Who can be hit

Every model with a `Humanoid` gets the tag `SuitTarget` and the attribute `NpcId`, players and bots alike. A hit checks a
box as big as the body is right now (`BodyBox`), so a giant is hit at the shins and a tiny one at the head. Somebody
moving fast is easier to hit, because on the attacker's screen they are a moment behind.

A melee hit needs reach, angle, height and a clear line to the legs, chest or head. Shots stop at walls.

## What a hit does

`Combat.ApplyHit` goes in this order:

1. `Combat.PreventFriendlyFire`: any handler that says true stops the hit.
2. `Combat.Damage`: every handler can multiply the damage.
3. `Combat.BlockHit`: any handler that says true takes the hit. No damage.
4. The `Shield` attribute, then health.
5. Knockback, the hit effect, and `Combat.Hit` for whoever wants to know.

## Extension points

| Point | Arguments | Used by |
| --- | --- | --- |
| `Combat.PreventFriendlyFire` | attacker, character, humanoid | The body maze |
| `Combat.Damage` | attacker, item, weapon → number | Onyx (claws), the body maze (lost arms) |
| `Combat.BlockHit` | humanoid, damage → boolean | Dread (force field), Onyx (absorb, shield), hero bots (guard) |
| `Combat.Hit` | attacker, humanoid, damage, item | Onyx (energy) |

**Runs on:** server.

```lua
local Extensions = require("@Shared/Extensions")

-- Nobody can be hurt while they have the attribute Safe
Extensions.Add("Combat.BlockHit", function(humanoid, damage)
	return humanoid:GetAttribute("Safe") == true
end)
```

## Flying shots

Things that take time to arrive go through `Shots.Fire`. The server and every client fly them with the same numbers
(`Content.Shots`: `Rock`, `Bolt`, `Orb`, `Kinetic`, `Missile`, `Hammer`, `Web`, `Shell`), so what is seen is what
happens. A new kind needs an entry there and a look in `Client.Combat.ShotView`.

**Runs on:** server.

```lua
local Shots = require("@Systems/Combat/Shots")

Shots.Fire("Orb", character, from, velocity, target, function()
	return WeaponService.Models() -- whom it can hit
end, function(at, model)
	-- it ended here; model is whom it hit, or nil
end)
```

The power suit's rockets are their own system (`WeaponService.Rockets`), because flares can turn them.

## Lock-on and aim

`Client.Combat.LockOn` finds who the player looks at. When either of them is in the air it looks in a wider circle and
holds on for longer (`Content.PowerSuit.LOCK.AIR`). The target that is locked has a yellow marker.

## Verify changes

- Turn on [`hitboxes`](ADMIN.md#hitboxes) and compare the shape with what the attack looks like.
- Test against something small, something giant, and something flying past.
