# Turkeys

Turkeys roam the lot and are worth more the older they get.

!!! info "Status"

    Current. Last verified: 2026-11-29 in Studio (buying, selling, an accepted offer); offer settings on 2026-12-02
    (an offer at 84% of value was taken automatically with auto-accept at 80%); separate turkey and goose rules
    on 2026-12-03 (each kept its own values on the server and on screen); dollar sliders and ages on 2026-12-03
    (auto-accept $5,300 and auto-decline -$2,100 saved with Grown and Prize switched off; the server accepted a $6,000
    offer, declined $800 on a $3,000 bird, left $2,500 alone, and ignored Grown turkeys). Ageing over long sessions is
    **not verified**.

## At a glance

| Concern | Details |
| --- | --- |
| Runtime | Server: `Systems.TreeLot.Turkeys` (offers in `Systems.TreeLot.Customers`). Client: the Lot Manager's Birds tab, HUD offer cards |
| Tuning | `Content.TreeLot.Turkeys`; how many: `Land.BASE_TURKEYS` + each expansion's `Turkeys` (`Plot.TurkeyCap`) |
| Models | `Assets.Models.Turkeys.Turkey`, `GoldTurkey` |
| Actions | `BuyTurkey`, `SellTurkey { Id }`, and `OfferAccept` / `OfferDecline` / `SetOfferRules { Kind, AcceptAt, DeclineBy, Ages }` for offers |
| Saved | `save.OfferRules`: `{ Turkey = { AcceptAt, DeclineBy, Ages }, Goose = { ... } }` (dollars; missing = off; `Ages[stage] = false` = no offers for that age) |
| Saved | `save.Turkeys`: `{ { Id, Age (minutes), Gold } }` |

## Unlocking

Birds are locked until the lot buys its first land expansion (the Back Lot, `save.Areas.TreeLot.Expansion` ≥ 1).
Until then the Birds tab is hidden and BuyTurkey is refused ("Birds unlock with the Back Lot expansion."). Lots
that already have birds, or used the free one, stay unlocked. The first turkey is free: the buy button says
GET TURKEY · FREE and buying sets `FreeTurkeyUsed`. The snapshot carries `Birds = { Unlocked, Free }`
(`Content.TreeLot.Turkeys.Unlocked` / `FreeFirst`); the client shows the BIRDS UNLOCKED show and points at the free
turkey (see [Tutorial](TUTORIAL.md#birds-unlock)).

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

Birds → OFFER SETTINGS in the Lot Manager has a TURKEYS / GEESE picker, an **Offers for** row of age chips and two
dollar sliders for the picked kind of bird. Each kind has its own rules, shared by everyone on the lot
(`save.OfferRules`, sent with `SetOfferRules { Kind, AcceptAt, DeclineBy, Ages }` when a slider is let go or a chip
is clicked):

| Setting | Shows | Range | Does |
| --- | --- | --- | --- |
| Offers for | one chip per age (POULT … PRIZE), green = on | on by default | An age switched off gets no offers at all: customers come for another bird, or a tree. Use it for a bird you're saving to grow |
| Auto-accept offers of at least | green `$5,300` | OFF, then $1,000–$10,000 (`Turkeys.ACCEPT_AT`) | An offer of this many dollars or more is sold at once, with a toast ("Auto-sold a turkey for $6,000!") |
| Auto-decline offers under its value | `-$2,100` in red, `+$500` in green | -$5,000 to +$5,000 vs the bird's value, OFF at $0 (`Turkeys.DECLINE_BY`) | An offer under the bird's value plus this is turned down at once, with no toast |

Auto-accept is a flat amount (OFF all the way left). Auto-decline is measured from the bird's value: `-$2,100` turns
down offers more than $2,100 under it, `+$500` offers under value + $500. Its OFF is the $0 spot, marked with a tick;
the bar is red left of it and green right. Values snap to $100 (`Turkeys.RULE_STEP`). If both match, the offer is
accepted (`Turkeys.AutoDecision(rules, kind, amount, value)`); `Turkeys.Listens(rules, kind, stage)` says whether an
age takes offers. Any other offer shows ACCEPT and DECLINE as usual. The snapshot carries `OfferRules`. Rules saved
as shares of value (before 2026-12-03) are no longer read, so those lots start with both sliders OFF.

## Example

**Runs on:** server.

```lua
local Turkeys = require(game.ServerScriptService.Modules.Systems.TreeLot.Turkeys)
local Config = require(game.ReplicatedStorage.Content.TreeLot.Turkeys)

for id, turkey in Turkeys.All(lot) do
	print(id, Config.Stage(turkey.Data.Age).Name, Config.Value(turkey.Data.Age, turkey.Data.Gold))
end
```
