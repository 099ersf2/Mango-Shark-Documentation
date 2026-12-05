# Marketing and foot traffic

People walking past the lot, the walk-ins who come in to shop, and the signs and ads that bring more of them (and
more cars and bus shoppers).

!!! info "Status"

    Current. Last verified: 2026-12-02 in Studio on a throwaway test lot: people walk both sidewalks; walk-ins come
    along the sidewalk, in through the front gate, look around, leave through the gate and walk off down the sidewalk;
    the Marketing page on screen; RUN takes the money, starts the timer, the total updates and a badge with the
    timer shows bottom left; buying again stacks the time (2:56 went to 5:42). Straight-line sidewalk and gate routes
    verified 2026-12-03 on a test lot: walk-ins crossed from the gate to the sidewalk in about 2 seconds with no
    stall, walked off along the middle of the sidewalk, and stayed inside the fence while looking around.
    **Not verified:** a walk-in buying and carrying a bundle (the test lots had no trees out), signs (no sign models
    in the plot yet).

## At a glance

| Concern | Details |
| --- | --- |
| Runtime | Server: `Systems.TreeLot.Marketing` (purchases, ad timers), `Systems.TreeLot.Customers` (people, walk-ins). Client: `Client.TreeLot.Marketing` (the window), `Client.TreeLot.Boosts` (ad badges) |
| Tuning | `Content.TreeLot.Marketing` |
| Actions | `BuySign { Id }`, `BuyAd { Id }` |
| Save | Signs: `save.Marketing.Signs[id] = true` (whole plot). Ads: `save.Marketing.Ads[id] = seconds left` |
| Snapshot | `Marketing = { Ads = { [id] = seconds left }, Bonus = { Foot, WalkIn, Customers, Bus } }` |

## People on the sidewalk

The sidewalks are the concrete parts of `Workspace.World.Road*` that run along the road. Each lot uses the stretch
within 75 studs of its front gate, on both sides of the road (`lot.Sidewalks`). Someone sets off from one end every
`PEDESTRIAN_GAP` seconds (5–9, shorter with Foot bonuses), at most `PEDESTRIAN_MAX` (8) at once, and walks straight
along the middle of the sidewalk to the other end (`Npc.WalkLine`, no pathfinding). They show while the lot is loaded, open or closed.

## Walk-ins

While the lot is open, someone on the lot's side of the road comes in with `WALK_IN_CHANCE` (0.15) plus the WalkIn
bonuses, up to `WALK_IN_MAX` (3) on the lot at once. A walk-in:

1. walks along the middle of the sidewalk to the front gate's path, then straight up the path and through the middle
   of the gate (`Npc.WalkLine`), with no car and no parking space needed;
2. shops like any customer, but only for **Small or Medium** trees (`WALK_IN_SIZES`), with a budget of
   `WALK_IN_BUDGET` (×0.9). So they leave without buying more often than drivers;
3. carries the tree to the register themselves, already **bundled** (`Display.BeginCheckoutCarry(tree, model, true)`;
   bus shoppers carry theirs upright);
4. once paid, carries the bundle out through the middle of the gate, straight down the path to the sidewalk, and
   along the middle of the sidewalk to the end they were heading for, then is gone.

The way out and back is straight lines, not pathfinding: pathfinding through the 5.5-stud gate kept bumping the posts
and stalled walk-ins at the entrance, and wandered on the sidewalk. A walk-in that makes no headway for about 1.5
seconds is moved onto the point it was heading for. While looking around a lot with no trees out, customers pick
spots just inside the gate, never outside the fence.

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
- **For the whole plot.** Signs and ads bring people to every area, not just the tree lot. Another area's customer
  system reads the same `Marketing.Bonus(save)`.
- **Signs** are bought once, for the whole plot. They are saved in `save.Marketing.Signs` (older saves had them in
  `save.Areas.TreeLot.Extras`; they move when the lot loads). Build a sign model in **`Lot1.Shared`** with the attribute
  `ShowWhen = "<Id>"` (for example `ShowWhen = "Billboard"`): it shows once it is bought. A sign's id works in
  `ShowWhen` in any folder. There are no sign models yet: the signs work without one.
- **Ads** count down only while the lot is open. Buying a running ad **stacks**: it adds its time again, up to
  `MAX_AD_SECONDS` (15 min) left; past that the button says FULL. Its price is `Cost × the HQ's Market` (`Marketing.AdCost`), so it stays worth buying as the lot grows.
- Cars: the time between cars is divided by `(1 + Customers)`. More cars only help while parking spaces are free;
  walk-ins need none.
- Bus shoppers: each bus brings `BUS_SHOPPERS + Bus` (at most 10).

## The Marketing page

Marketing is a tab of the Manage window: WHOLE LOT › Marketing (an ad badge opens it too). The page is
`Manager.Content.Marketing`, drawn by `Client.TreeLot.Marketing` (`Marketing.Open()`, `Marketing.Render()`), with the
same title, cream page and side rail as the other tabs. ADS / SIGNS sits beside the title, and the TOTAL BOOST NOW
banner and the cards scroll together. Until 2026-12-04 it was a separate window (`Lot.Marketing`) opened over Manage.

- **Left, MARKETING NOW:** what everything running and owned adds together (`snapshot.Marketing.Bonus`), each
  running ad with its time left, signs owned out of 4, and a note when the lot is closed (timers paused).
- **Right:** ADS then SIGNS, one card each: name, length or description, what it adds (one line per effect), its state
  (RUNNING with time left, UP ON THE LOT, Needs HQ level N) and its button (RUN 3:00 · $400, ADD 3:00 · $400,
  FULL · 15:00 MAX, BUY · $2,500, OWNED, NEEDS HQ N).
- **Bottom-left badges:** each running ad also shows in the boost tray with its timer (Phone: bell, Online: share,
  TV: monitor). `Marketing.AdLeft(id)` counts down smoothly between snapshots.

## Examples

Add a sign: add an entry to `Marketing.Signs` (`Id`, `Name`, `Cost`, `Hq`, `Text`, `Foot`, `WalkIn`, `Customers`,
`Bus`), then build its model in `Lot1.Shared` with `ShowWhen = "<Id>"`.

Make walk-ins more common: raise `WALK_IN_CHANCE` or lower `PEDESTRIAN_GAP`.

## Verify changes

1. Playtest on a test lot (not a real save). Watch the sidewalk in front of the lot: people walk both sides.
2. Open MARKETING (the phone beside DECORATE) and run Phone Ads: cash drops by its price, the card and the badge
   bottom left show the time left, and NOW lists the bonus. Run it again: the time adds up.
3. Put Small trees out and wait for a walk-in: they carry a bundle to the line, pay, and carry it down the sidewalk.
