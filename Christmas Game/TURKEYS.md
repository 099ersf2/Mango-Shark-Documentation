# Turkeys

Turkeys roam the lot and are worth more the older they get.

!!! info "Status"

    Current. Last verified: 2026-11-29 in Studio (buying, selling, an accepted offer). Ageing over long sessions is
    **not verified**.

## At a glance

| Concern | Details |
| --- | --- |
| Runtime | Server: `Systems.TreeLot.Turkeys` (offers in `Systems.TreeLot.Customers`). Client: Turkeys tab, HUD offer cards |
| Tuning | `Content.TreeLot.Turkeys`; how many: `Land.BASE_TURKEYS` + each expansion's `Turkeys` (`Plot.TurkeyCap`) |
| Models | `Assets.Models.Turkeys.Turkey`, `GoldTurkey` |
| Actions | `BuyTurkey`, `SellTurkey { Id }`, and `OfferAccept` / `OfferDecline` for offers |
| Saved | `save.Turkeys`: `{ { Id, Age (minutes), Gold } }` |

## Growing up

Age counts the minutes the lot is open with the turkey (not offline time). Value goes smoothly from one stage to the
next and stops at the last:

| Stage | From (minutes) | Value | Size |
| --- | --- | --- | --- |
| Poult | 0 | $90 | 0.55 |
| Young | 10 | $220 | 0.75 |
| Grown | 26 | $500 | 0.9 |
| Plump | 51 | $1,100 | 1.05 |
| Prize | 90 | $10,000 | 1.2 |

A bought turkey is gold with `GOLD_CHANCE` (8%) and worth `GOLD_VALUE` (×3).

Each turkey has a label with its stage and price and a prompt to sell it (**F**; the prompt has `FixedKey`, so
`Client.Interact.CustomPrompts` never moves it to E when another bird's prompt shows). Turkeys wander within `WANDER_RADIUS`, and
may sleep or perch (attributes `Sleeping`, `Perched`; the `TreePickedUp` hook lets a perched turkey hop off a tree
that is picked up).

## Offers

Customers may come for a turkey instead of a tree (see [Customers](CUSTOMERS.md#turkey-offers)). Rich customers offer
2.2–3.5× as much.

## Example

**Runs on:** server.

```lua
local Turkeys = require(game.ServerScriptService.Modules.Systems.TreeLot.Turkeys)
local Config = require(game.ReplicatedStorage.Content.TreeLot.Turkeys)

for id, turkey in Turkeys.All(lot) do
	print(id, Config.Stage(turkey.Data.Age).Name, Config.Value(turkey.Data.Age, turkey.Data.Gold))
end
```
