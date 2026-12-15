# Customers

Customers from the moment their car turns off the road to the moment it drives away: what they want, how they shop,
how they pay, how their tree reaches their car, and how they score the lot's rating.

!!! info "Status"

    Current. Last verified: 2026-11-30 in Studio: families follow the parent (3.7–6.5 studs), rich customers get gold
    clothes and ~2.5× budgets, cars park straight; the four-part rating on a new lot (2.0: variety 1, delivery 3,
    checkout 3, decor 1) and the employee click card. **Not verified:** a served customer's scores, the customer
    card from a live click; a rich customer's purchase, tip and turkey offer;
    the new review mix over a long session.

## At a glance

| Concern | Details |
| --- | --- |
| Runtime | Server: `Systems.TreeLot.Customers`, `Systems.TreeLot.Npc`. Client: `Client.TreeLot.CustomerTags`, `Hud` (orders, offers) |
| Tuning | `Content.TreeLot.Customers`, `Economy` (`FAST_LOAD`, `SLOW_LOAD`, `CHECKOUT_FAST`, `CHECKOUT_SLOW`, `VARIETY_FULL`, `DECOR_FULL`, `RATING_PARTS`, `GAVE_UP`, `RATING_EFFECTS`, `BLUE_EFFECT`, `REVIEW_WINDOW`) |
| Actions | `OfferAccept { Id }`, `OfferDecline { Id }` |
| Character attributes | `CustomerName`, `WantSpecies`, `WantSize`, `Budget`, `HighDemand`, `Rich`, `Family`, `WantTurkey`, `Gold` |

## A tree customer's visit

1. **Arrive.** While the lot is open and a space is free, a car comes every `SPAWN_MIN`–`SPAWN_MAX` seconds, divided
   by the rating's Customers effect, the HQ's Customers (`Land.Hq`: ×1, ×1.25, ×1.5, ×2) and `1 +` the marketing
   Customers bonus (weather's own gap is divided by the HQ and marketing too). It drives the lane and turns into its
   space. People walking past may also come in on foot: see [Marketing and foot traffic](MARKETING.md#walk-ins).
2. **Walk in.** The customer (and family) walks along the sidewalk and in through the gate nearest the space. Every
   customer crosses the gate itself in a straight line through its middle (`Npc.WalkLine`), so they don't catch on
   the posts.
3. **Want.** A species and a size, weighted by rarity and size, ×`HIGH_DEMAND_WEIGHT` for High Demand trees, and
   ×`IN_STOCK_WEIGHT` for kinds the lot has on sale (×`OUT_OF_STOCK_WEIGHT` for kinds it has none of).
4. **Browse.** They look at `BROWSE_LOOKS` trees first.
5. **Pick.** The cheapest tree of their kind within budget. If theirs isn't there they may take, in order: a High
   Demand tree (`POPULAR_SWITCH`), another size of their species (`SETTLE_SIZE`), any tree they can afford
   (`SETTLE_ANY`). A rich customer usually takes the dearest tree they can afford (`RICH_PICK_BEST`).
6. **Reserve.** They walk to it and reserve it only when they are standing at it; if someone took or moved it, they
   pick again. Nothing fits: they keep looking for `SEARCH_SECONDS`, then leave.
7. **Line up.** A full line (8): they wait `FULL_LINE_WAIT` for room. In line they wait `QUEUE_PATIENCE` (stretched
   by the HQ, the rating and the line bonus; see [Patience](#patience)). One customer walks into the line (and one
   to a station) at a time; that lock comes off after `WALKER_STUCK` (20 s) if the walk never reports back, and
   anyone in line whose character is gone is dropped, so one stuck customer can't freeze everyone behind them.
   Each customer's character has a `Stage` attribute (Browsing, Reserved a tree, Joining the line, In line (n),
   Walking to the register, At the register, Paid, waiting at the car) to check in the Explorer during a playtest.
8. **Pay** at a checkout station, to a Cashier or a player at the station's "Check out" prompt. The lot earns the price
   × Tree Quality × the HQ sales bonus (`Land.Hq` Market: ×1, ×1.5, ×2.25, ×3.5). The tree becomes an
   order; a tip may come (rating Tips chance, a cashier's Charm, decor's Generous Tippers, always for rich customers).
9. **Wait at the car** for up to `CAR_PATIENCE` (stretched the same way, with decor's Cozy Wait). Someone carries the tree there. Players need no prompts: standing
   within `AUTO_PICKUP_RANGE` (5) of a paid order picks it up at once (`AUTO_PICKUP_DELAY` 0), and coming within
   `AUTO_LOAD_RANGE` (9) of its car hands it over (the prompts still work).
10. **Leave** with the tree on the roof, saying their stars.

Leaving early: too pricey or no tree (no score), gave up in line (Checkout 1), gave up at the car (Delivery 1,
refunded).

*2026-12-14:* giving up at the car is no longer silent. The lot gets a red toast "Order #N waited too long and left:
refunded $X." (or "…and left." when nothing could be refunded). Each order card on the HUD has a thin bar along its
bottom that empties as the customer's patience runs out (green, then gold under half, red under a quarter) and its
status reads "At the car · leaves in M:SS" ("On the way · …" while someone carries it). The snapshot's orders carry
`LeavesAt` (server time) and `Patience` (seconds) for this.

## Patience

*Added 2026-12-03.* How long customers wait is the base (`QUEUE_PATIENCE`, `CAR_PATIENCE`) × (1 + the HQ's
Patience) × the rating's Patience × (1 + a bonus):

| Bonus | From | Also |
| --- | --- | --- |
| Line (`lineBonus`) | The **Patient Lines** perk (Upgrades → PERKS: +15% a level, 3 levels, $3,000 / $8,000 / $18,000) plus decor's Line Comfort ([Decor](DECOR.md#abilities)) | A paying customer's line wait is scored as wait ÷ (1 + bonus), so slow lines cost fewer Checkout stars |
| Car (`carBonus`) | Decor's Cozy Wait | Their delivery time is scored as time ÷ (1 + bonus) for Delivery stars (the Fast quest still counts the real time) |

Giving up still scores 1. `snapshot.LineBonus` is the line bonus.

## Rating

The lot's **rating** (1–5, one decimal, rounded **down**) is the average of four parts (`Economy.RATING_PARTS`), each
1–5. Clicking RATING on the HUD shows each part's stars out of 5.

| Part | How it is scored | 5★ |
| --- | --- | --- |
| Product variety | Kinds of products out now: tree species × size on display, plus turkeys and geese (`Customers.Kinds`) | `VARIETY_FULL` (8) kinds |
| Delivery speed | Average of the last `REVIEW_WINDOW` (40) customers: paid → tree in the car | `FAST_LOAD` (30 s) or quicker; 1★ at `SLOW_LOAD` × 1.5 (135 s) |
| Checkout speed | The same, for joining the line → paying | `CHECKOUT_FAST` (15 s); 1★ at 67 s |
| Decoration | Placed decor and extra upgrades' appeal | `DECOR_FULL` (75) appeal |

- Time scores blend between 5 and 1 (`Economy.TimeScore`); amount scores are `1 + 4 × amount / full`
  (`Economy.AmountScore`). Delivery and Checkout start at `START_RATING` (3) until customers score them.
- Variety and Decoration follow the lot as it is now, eased over `RATING_EASE` (20 s) so they don't jump.
- Giving up in line scores Checkout 1; giving up at the car scores Delivery 1 (`Economy.GAVE_UP`). Leaving because
  of price or not finding a tree scores nothing.
- A served customer says their own stars (Delivery and Checkout averaged, rounded down), for example
  "★★★☆☆ The line was slow."
- **Blue stars:** a perfect 5.0 (every part 5) turns the stars blue and uses `Economy.BLUE_EFFECT` instead of 5★.

What the rating does (`Economy.RATING_EFFECTS`, blended between whole stars):

| Rating | Customers | Budgets | Patience | Extra tip chance |
| --- | --- | --- | --- | --- |
| 1★ | ×0.45 | ×0.85 | ×0.75 | 0 |
| 3★ | ×1 | ×1 | ×1 | 8% |
| 5★ | ×1.9 | ×1.18 | ×1.25 | 25% |
| Blue 5.0 | ×2.25 | ×1.25 | ×1.35 | 35% |

Hovering RATING on the HUD shows these boosts; a message comes at each new whole star and at blue.

## Budgets and appeal

`budget = fair price × random(BUDGET_MIN, BUDGET_MAX) × (1 + appeal × APPEAL_MAX_BONUS) × High Demand × rich × rating × Deeper Pockets`

**Deeper Pockets** (Upgrades → PERKS, 3 levels, $5,000 / $10,000 / $20,000) adds 25% to every budget a level:
×1.25, ×1.5, ×1.75.
(× `Marketing.WALK_IN_BUDGET` for walk-ins)

Lot **appeal** (0–1, `Customers.Appeal`) is 40% fullness, 40% variety (species × sizes on sale), 20% decor (placed
decor and extra upgrades, out of `Decor.APPEAL_FULL`).

## High Demand

Each lot day picks one size of up to `HIGH_DEMAND_PICKS` species. Customers want those more and pay up to
`HIGH_DEMAND_BUDGET` more. The HUD's HIGH DEMAND row opens a list of them: each tree's picture, its name and its size in gold.

## Families and rich customers

| | How often | What's different |
| --- | --- | --- |
| Family | `FAMILY_CHANCE` (35%) | `FAMILIES`: 1 parent + 1 kid, 2 + 1, 2 + 2. The rest follow the shopper (`Npc.Follow`), kids at `KID_SCALE`, and leave together. The card says "Ava's family" |
| Rich | `RICH_CHANCE` (8%) | The lot gets a message when one arrives. Gold Foil clothes and hat, `RICH_BUDGET` (×2.5) budgets, a `RICH_TIP` (50%) tip, `RICH_TURKEY` (×2.2–3.5) turkey offers, a gold gem badge on their card |

## Turkey offers

When the lot has turkeys, a customer may come for one instead (`Turkeys.OFFER_CHANCE`): they walk up to it and offer
`OFFER_RANGE` of its value. Accept or decline on the turkey's prompts or the HUD's offer card; it waits
`OFFER_PATIENCE` seconds. An accepted offer is a 5★ review. Birds whose age is switched off in the offer settings
get no offers; when every bird is switched off, the customer shops for a tree instead. An auto-declined offer is
turned down quietly (no toast).

## Customer cards

Clicking a customer (on touch, double-tapping them: two taps on the same person within 0.4 s, `DOUBLE_TAP`, so a
single tap while moving the camera doesn't open a card) selects them: a blue circle on the ground under them and the card in the bottom
right (`Lot.Inspect`) with their name, a 3D view of them, what they want (with the tree or turkey), their budget or
offer, and round icon badges instead of words, each with a tooltip ([UI](UI.md#tooltips)): a gold gem for a rich
customer, an orange flame when they want a High Demand tree, and people with a number for a family. Clicking anyone in a family selects the customer who leads it (each
family member has an ObjectValue `Leader`). One selection at a time; click again or X to clear it. Gamepad: L3
picks whoever is nearest the screen's middle. Employees work the same way ([Staff](STAFF.md#click-card)). The car
waiting for the order you carry glows gold.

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

local stars, parts = Economy.Review(20, 10)  -- 5, { Delivery = 5, Checkout = 5 }
local rating = Economy.RatingOf({ Variety = 5, Delivery = 4.6, Checkout = 5, Decor = 3 }) -- 4.4
local effect = Economy.RatingEffect(4.5)     -- { Customers = 1.65, Budget = 1.13, ... }
```

## Verify changes

- Over a few minutes, count `Stats.Served` against `Stats.WalkedOut` in the Analytics tab.
- Temporarily raise `RICH_CHANCE` or `FAMILY_CHANCE` to see them quickly, then put it back.

## What customers say when they arrive

`Content.TreeLot.Customers.Lines`: with no trees for sale (`Display.ForSale`) arriving customers say an `ArriveEmpty`
line ("Hmm, where are all the trees?"), except turkey buyers. Otherwise rich customers and families have their own
lines, and everyone else says `Arrive`, plus the `ArriveMany` lines ("Ooh, look at them all.") once at least
`MANY_TREES` (8) trees are for sale.
