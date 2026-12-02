# Marketing and foot traffic

People walking past the lot, the walk-ins who come in to shop, and the signs and ads that bring more of them (and
more cars and bus shoppers).

!!! info "Status"

    Current. Last verified: 2026-12-02 in Studio on a throwaway test lot: people walk both sidewalks; walk-ins come
    along the sidewalk, in through the front gate, look around, leave through the gate and walk off down the sidewalk;
    BuyAd takes the money, starts the timer and turns on the bonuses. **Not verified:** a walk-in buying and carrying
    out a bundle (the test lot had no trees out), the Marketing tab on screen, signs (no sign models in the plot yet).

## At a glance

| Concern | Details |
| --- | --- |
| Runtime | Server: `Systems.TreeLot.Marketing` (purchases, ad timers), `Systems.TreeLot.Customers` (people, walk-ins). Client: `Client.TreeLot.Manager` (Marketing tab) |
| Tuning | `Content.TreeLot.Marketing` |
| Actions | `BuySign { Id }`, `BuyAd { Id }` |
| Save | Signs: `save.Land.Extras[id] = true`. Ads: `save.Marketing.Ads[id] = seconds left` |
| Snapshot | `Marketing = { Ads = { [id] = seconds left }, Bonus = { Foot, WalkIn, Customers, Bus } }` |

## People on the sidewalk

The sidewalks are the concrete parts of `Workspace.World.Road*` that run along the road. Each lot uses the stretch
within 75 studs of its front gate, on both sides of the road (`lot.Sidewalks`). Someone sets off from one end every
`PEDESTRIAN_GAP` seconds (5–9, shorter with Foot bonuses), at most `PEDESTRIAN_MAX` (8) at once, and walks to the other
end. They show while the lot is loaded, open or closed.

## Walk-ins

While the lot is open, someone on the lot's side of the road comes in with `WALK_IN_CHANCE` (0.15) plus the WalkIn
bonuses, up to `WALK_IN_MAX` (3) on the lot at once. A walk-in:

1. walks along the sidewalk to the front gate and in, with no car and no parking space needed;
2. shops like any customer, but only for **Small or Medium** trees (`WALK_IN_SIZES`), with a budget of
   `WALK_IN_BUDGET` (×0.9). So they leave without buying more often than drivers;
3. carries the tree to the register themselves (like bus shoppers);
4. once paid, carries it out **as a bundle** through the gate and off down the sidewalk.

They are never rich, never bring family and never make turkey offers. A served walk-in scores **Checkout** only (no
car, so no delivery score) and counts as served.

## Signs and ads

| | Kind | Cost | HQ | Cars | Walk-ins (per 100) | People | Bus shoppers |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Sidewalk Sign | sign | $2,500 | 1 | — | +6 | — | — |
| Roadside Sign | sign | $9,000 | 2 | +10% | +3 | +25% | — |
| Billboard | sign | $30,000 | 3 | +20% | +4 | +50% | +1 |
| Lit Billboard | sign | $70,000 | 4 | +25% | +5 | +50% | +1 |
| Phone Ads | ad, 3 min | $400 × HQ sales bonus | 1 | +25% | +6 | +50% | +1 |
| Online Ads | ad, 4 min | $1,200 × HQ sales bonus | 2 | +50% | +10 | +75% | +2 |
| TV Ads | ad, 5 min | $3,000 × HQ sales bonus | 3 | +100% | +15 | +100% | +3 |

- Everything owned and running adds up (`Marketing.Bonus(save)`).
- **Signs** are bought once. They are saved in `save.Land.Extras`, so a sign model anywhere in the plot with the
  attribute `ShowWhen = "<Id>"` (for example `ShowWhen = "Billboard"`) shows once it is bought, like
  [extra upgrades](PLOT.md#extra-upgrades). There are no sign models yet: the signs work without one.
- **Ads** count down only while the lot is open. Buying a running ad adds its time again, up to `MAX_AD_SECONDS`
  (15 min) left. Its price is `Cost × the HQ's Market` (`Marketing.AdCost`), so it stays worth buying as the lot grows.
- Cars: the time between cars is divided by `(1 + Customers)`. More cars only help while parking spaces are free;
  walk-ins need none.
- Bus shoppers: each bus brings `BUS_SHOPPERS + Bus` (at most 10).

## Examples

Add a sign: add an entry to `Marketing.Signs` (`Id`, `Name`, `Cost`, `Hq`, `Text`, `Foot`, `WalkIn`, `Customers`,
`Bus`), then build its model in each plot with `ShowWhen = "<Id>"`.

Make walk-ins more common: raise `WALK_IN_CHANCE` or lower `PEDESTRIAN_GAP`.

## Verify changes

1. Playtest on a test lot (not a real save). Watch the sidewalk in front of the lot: people walk both sides.
2. Buy Phone Ads in the Marketing tab: cash drops by its price, the card shows the time left, and cars come more often.
3. Put Small trees out and wait for a walk-in: they buy one and carry a bundle down the sidewalk.
