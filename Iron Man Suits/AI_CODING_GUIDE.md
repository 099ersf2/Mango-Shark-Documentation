# AI coding guide

How code is written in Iron Man [Suits]. The rules every Mango Shark game shares are in
[For AI agents](../ai-agents.md); this page adds what is particular to this game.

## The shape of a hero

Every hero is the same six pieces. Dread is the shortest complete example.

| Piece | Where | Job |
| --- | --- | --- |
| Tuning | `Content.Dread` | Health, speed, every attack as a table |
| Packets | `Shared.Packets.Dread` | `Act` (client asks), `Acted` (what everybody sees), `Refused` (why not) |
| Server | `Systems.Dread.Dread` | Puts the body on, checks every act, decides hits |
| View | `Client.Dread.DreadView` | What everybody sees and hears |
| Control | `Client.Dread.DreadControl` | Reads inputs, shows the player's own attacks at once, describes the tiles |
| Input | `ReplicatedStorage.Input.Dread` | One action per ability |

## An attack, from key to hit

1. The control module sees its action pressed, checks its own copy of the cooldown, plays the move through the view
   module and fires `Act` with the name and the direction.
2. The server checks the rate limit, that the direction is a unit vector, that the player is that hero and alive, and
   the cooldown.
3. The server calls `WeaponService.Swing` or `Shoot`, which finds the targets and applies the damage.
4. The server fires `Acted` so the other clients see it.

**Runs on:** server.

```lua
local WeaponService = require("@Systems/Suit/WeaponService")
local Content = require("@Content/Dread")

-- Everybody within Reach studs and HalfAngle degrees of where they look
local hit = WeaponService.Swing(player, Content.NOVA, direction)

-- A straight shot: where it ended, and whom it hit (or nil)
local ended, model = WeaponService.Shoot(player, Content.BLAST, head.Position, direction)
```

## An attack is a table

Every attack in `Content` has the same fields, so any of them works with `WeaponService`.

| Field | Meaning |
| --- | --- |
| `Kind` | `"Melee"`, `"Gun"` or `"Shot"` |
| `Damage`, `Knockback` | Per target |
| `Cycle` | Seconds until it can be used again |
| `Windup` | Seconds from the press to the hit |
| `Reach`, `HalfAngle`, `Height`, `MaxTargets` | Melee: studs, degrees to each side (180 is all around), studs up and down |
| `Range`, `Radius` | Guns: studs, and how wide the shot is |

How a hit feels to whoever lands it (pause, camera shake, burst size) is in `Content.PowerSuit.IMPACT`, by name.

## Rules for this game

| Rule | Why |
| --- | --- |
| Hero state is a player attribute, set by the server only | Clients that join later see it too. See [Attributes](api/attributes.md) |
| Changing keeps the share of health | Changing back and forth must never heal |
| Clear a hero's state on `CharacterAdded` and `PlayerRemoving` | A new body is the player's own |
| A new hero is added to every check that lists the heroes | See [Adding a hero](HEROES.md#adding-a-hero) |
| Block a hit with `Extensions.Add("Combat.BlockHit", fn)` | The combat code never names a hero |
| Poses are code, not animations | `Client.Body.BodyMoves` and `BodyGait` for players, `Client.Robots.RobotView` for bots |
| Keep the header comment true | It is the module's contract |

## Verify a change

1. `loadstring(module.Source)` on every module you touched. It returns nil and an error when it doesn't compile.
2. Playtest from a fresh spawn and measure: health before and after, attributes, positions. See
   [Testing in Studio](CLAUDE.md#testing-in-studio).
3. The Output has no errors or warnings from the game's modules.
