# Customers

Customers from the moment their car turns off the road to the moment it drives away: what they want, how they shop,
how they pay, how their tree reaches their car, and the review they leave.

!!! info "Status"

    Current. Last verified: 2026-11-30 in Studio: families follow the parent (3.7–6.5 studs), rich customers get gold
    clothes and ~2.5× budgets, cars park straight. **Not verified:** a rich customer's purchase, tip and turkey offer;
    the new review mix over a long session.

## At a glance

| Concern | Details |
| --- | --- |
| Runtime | Server: `Systems.TreeLot.Customers`, `Systems.TreeLot.Npc`. Client: `Client.TreeLot.CustomerTags`, `Hud` (orders, offers) |
| Tuning | `Content.TreeLot.Customers`, `Economy` (`FAST_LOAD`, `SLOW_LOAD`, `CHECKOUT_FAST`, `CHECKOUT_SLOW`, `PRICE_STARS`, `STARS`, `RATING_EFFECTS`, `REVIEW_WINDOW`) |
| Actions | `OfferAccept { Id }`, `OfferDecline { Id }` |
| Character attributes | `CustomerName`, `WantSpecies`, `WantSize`, `Budget`, `HighDemand`, `Rich`, `Family`, `WantTurkey`, `Gold` |

## A tree customer's visit

1. **Arrive.** While the lot is open and a space is free, a car comes every `SPAWN_MIN`–`SPAWN_MAX` seconds, divided
   by the rating's Customers effect (and the weather). It drives the lane and turns into its space.
2. **Walk in.** The customer (and family) walks along the sidewalk and in through the gate nearest the space.
3. **Want.** A species and a size, weighted by rarity and size, ×`HIGH_DEMAND_WEIGHT` for High Demand trees, and
   ×`IN_STOCK_WEIGHT` for kinds the lot has on sale (×`OUT_OF_STOCK_WEIGHT` for kinds it has none of).
4. **Browse.** They look at `BROWSE_LOOKS` trees first.
5. **Pick.** The cheapest tree of their kind within budget. If theirs isn't there they may take, in order: a High
   Demand tree (`POPULAR_SWITCH`), another size of their species (`SETTLE_SIZE`), any tree they can afford
   (`SETTLE_ANY`). A rich customer usually takes the dearest tree they can afford (`RICH_PICK_BEST`).
6. **Reserve.** They walk to it and reserve it only when they are standing at it; if someone took or moved it, they
   pick again. Nothing fits: they keep looking for `SEARCH_SECONDS`, then leave.
7. **Line up.** A full line (8): they wait `FULL_LINE_WAIT` for room. In line they wait `QUEUE_PATIENCE` (stretched
   by the HQ and the rating).
8. **Pay** at a checkout station, to a Cashier or a player at the station's "Check out" prompt. The tree becomes an
   order; a tip may come (rating Tips chance, a cashier's Charm, always for rich customers).
9. **Wait at the car** for up to `CAR_PATIENCE`. Someone carries the tree there and uses the car's "Load tree" prompt.
10. **Leave** with the tree on the roof, saying their review.

Leaving early: too pricey (2★), gave up in line (1★), gave up at the car (1★, refunded). Not finding a tree leaves
no review.

## Reviews and rating

A customer who got their tree scores three things and leaves the rounded average (`Economy.Review`):

| Part | 5★ | 4★ | 3★ | 2★ | 1★ |
| --- | --- | --- | --- | --- | --- |
| Delivery (paid → in the car) | ≤ 30 s | ≤ 60 s | ≤ 90 s | ≤ 135 s | longer |
| Checkout (joined the line → paid) | ≤ 15 s | ≤ 30 s | ≤ 45 s | ≤ 67 s | longer |
| Price ÷ fair price | ≤ 0.95 | ≤ 1.1 | ≤ 1.25 | ≤ 1.45 | dearer |

They say it, for example "★★★☆☆ The line was slow." (the weakest part). Rich customers divide the price by
`RICH_BUDGET` first, so they don't mind paying more.

The lot's **rating** is the average of the last `REVIEW_WINDOW` (40) reviews, 3★ before any. It changes the game
(`Economy.RATING_EFFECTS`, blended between whole stars):

| Rating | Customers | Budgets | Patience | Extra tip chance |
| --- | --- | --- | --- | --- |
| 1★ | ×0.45 | ×0.85 | ×0.75 | 0 |
| 3★ | ×1 | ×1 | ×1 | 8% |
| 5★ | ×1.9 | ×1.18 | ×1.25 | 25% |

The HUD shows it under the stars ("Customers +40% · Budgets +8%"), and a message comes at each new whole star.

## Budgets and appeal

`budget = fair price × random(BUDGET_MIN, BUDGET_MAX) × (1 + appeal × APPEAL_MAX_BONUS) × High Demand × rich × rating`

Lot **appeal** (0–1, `Customers.Appeal`) is 40% fullness, 40% variety (species × sizes on sale), 20% decor (placed
decor and extra upgrades, out of `Decor.APPEAL_FULL`).

## High Demand

Each lot day picks one size of up to `HIGH_DEMAND_PICKS` species. Customers want those more and pay up to
`HIGH_DEMAND_BUDGET` more. The HUD's HIGH DEMAND TODAY panel shows them.

## Families and rich customers

| | How often | What's different |
| --- | --- | --- |
| Family | `FAMILY_CHANCE` (35%) | `FAMILIES`: 1 parent + 1 kid, 2 + 1, 2 + 2. The rest follow the shopper (`Npc.Follow`), kids at `KID_SCALE`, and leave together. The card says "Ava's family" |
| Rich | `RICH_CHANCE` (8%) | Gold Foil clothes and hat, `RICH_BUDGET` (×2.5) budgets, a `RICH_TIP` (50%) tip, `RICH_TURKEY` (×2.2–3.5) turkey offers, a gold RICH badge |

## Turkey offers

When the lot has turkeys, a customer may come for one instead (`Turkeys.OFFER_CHANCE`): they walk up to it and offer
`OFFER_RANGE` of its value. Accept or decline on the turkey's prompts or the HUD's offer card; it waits
`OFFER_PATIENCE` seconds. An accepted offer is a 5★ review.

## Customer cards

A card over a customer (`Templates.WantTag`) shows their name, the tree they want (3D model or the species' picture),
its size, their budget, and a HIGH DEMAND or RICH badge. It shows while the mouse is over them (gamepad: the customer
nearest the screen's middle). Clicking selects one customer: the card stays and they get a blue outline. Their
speech bubbles wait while the card is up. The car waiting for the order you carry glows gold.

## Examples

**Runs on:** server.

```lua
local Customers = require(game.ServerScriptService.Modules.Systems.TreeLot.Customers)

print(Customers.Appeal(lot))                          -- 0..1
print(Customers.IsHighDemand(lot, "Pine", "Large"))
for _, customer in Customers.WaitingOrders(lot) do    -- paid, nobody carrying their tree yet
	print(customer.Order, customer.Tree.Species)
end
```

**Runs on:** shared (any side).

```lua
local Economy = require(game.ReplicatedStorage.Content.TreeLot.Economy)

local stars, parts = Economy.Review(20, 10, 1.0) -- 5, { Delivery = 5, Checkout = 5, Price = 5 }
local effect = Economy.RatingEffect(4.5)          -- { Customers = 1.65, Budget = 1.13, ... }
```

## Verify changes

- Over a few minutes, count `Stats.Served` against `Stats.WalkedOut` in the Analytics tab.
- Temporarily raise `RICH_CHANCE` or `FAMILY_CHANCE` to see them quickly, then put it back.
