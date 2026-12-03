# Turkeys

Turkeys roam the lot and are worth more the older they get.

!!! info "Status"

    Current. Last verified: 2026-11-29 in Studio (buying, selling, an accepted offer); offer settings on 2026-12-02
    (an offer at 84% of value was taken automatically with auto-accept at 80%). Ageing over long sessions is
    **not verified**.

## At a glance

| Concern | Details |
| --- | --- |
| Runtime | Server: `Systems.TreeLot.Turkeys` (offers in `Systems.TreeLot.Customers`). Client: the Lot Manager's Birds tab, HUD offer cards |
| Tuning | `Content.TreeLot.Turkeys`; how many: `Land.BASE_TURKEYS` + each expansion's `Turkeys` (`Plot.TurkeyCap`) |
| Models | `Assets.Models.Turkeys.Turkey`, `GoldTurkey` |
| Actions | `BuyTurkey`, `SellTurkey { Id }`, and `OfferAccept` / `OfferDecline` / `SetOfferRules { Accept, Decline }` for offers |
| Saved | `save.OfferRules`: `{ Accept, Decline }` (fractions of a bird's value; missing = off) |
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

### Offer settings

Birds → OFFER SETTINGS in the Lot Manager has two sliders, shared by everyone on the lot (`save.OfferRules`, sent
with `SetOfferRules` when a slider is let go):

| Slider | Range | Does |
| --- | --- | --- |
| Auto-accept offers at or above | OFF, then 80%–200% (`Turkeys.AUTO_ACCEPT`) | An offer this share of the bird's value or more is sold at once, with a toast ("Auto-sold a turkey for $802 (84% of its value)!") |
| Auto-decline offers below | OFF, then 50%–120% (`Turkeys.AUTO_DECLINE`) | An offer under this share is turned down at once, with a toast |

All the way left is OFF. Values snap to 5%. If both match, the offer is accepted (`Turkeys.AutoDecision`). Any
other offer shows ACCEPT and DECLINE as usual. The snapshot carries `OfferRules`.

## Example

**Runs on:** server.

```lua
local Turkeys = require(game.ServerScriptService.Modules.Systems.TreeLot.Turkeys)
local Config = require(game.ReplicatedStorage.Content.TreeLot.Turkeys)

for id, turkey in Turkeys.All(lot) do
	print(id, Config.Stage(turkey.Data.Age).Name, Config.Value(turkey.Data.Age, turkey.Data.Gold))
end
```
