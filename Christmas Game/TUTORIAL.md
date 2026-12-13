# Tutorial

A new lot walks its players through a first run of the game with arrows instead of text. It runs once per lot:
the progress lives in the save, so every co-op partner shares the same steps and a rejoin picks up where it left off.

## Steps

| Step | Objective card | What the player does | Ends when |
| --- | --- | --- | --- |
| `Order` | Order 5 trees (n/5) | MANAGE → Order tab → add 5 trees → PLACE ORDER | The order is placed |
| `Delivery` | Trees on the way (timer) | Waits; the truck comes at once (fast truck) | The trees are in the bays |
| `Stock` | Put your trees out | Takes trees from a bay, presses FILL | The bays are empty and trees are out |
| `Sell` | Sell trees n/3 | Checks out a customer at the register and carries the tree to their car, 3 times | 3 trees delivered by a player |
| `Turkey` | Buy a turkey | Birds tab → BUY TURKEY | A turkey is on the lot |
| `Parking` | Buy more parking | Upgrades tab → Parking Tier 2 → BUY | Parking is tier 2 |
| `Cashier` | Hire a cashier | Employees tab → Cashier → HIRE | A cashier is hired |
| `Done` | (card goes away) | Everything unlocks | |

Starting the `Turkey` step tops the lot's cash up to exactly what the turkey, the parking and the cashier cost
($3,700), with a "Tutorial bonus" toast, so the player can't run short.

While selling, customers only want trees the lot has out, with the top budget, so nobody walks out. If the lot runs
dry for 6 seconds, a few free Small trees are put out.

## What the player sees

- **Objective card** under the side tiles: an icon and the step's short text, with progress (n/5, n/3 or the
  delivery timer). It pops when the step changes.
- **Gold screen arrow** with a pulsing ring, bobbing beside the next button to press (MANAGE, the tab, the +, the
  buy or hire button, FILL, the window's close button). Pressing a step's last button (PLACE, GO, BUY, HIRE) hides
  the arrow at once, and the server checks the step again right after any allowed action, so the next arrow shows up
  in about a tenth of a second instead of waiting for the next tick.
- **World arrows** above the lot: the bay with trees, the register when a customer waits there, the tree to pick
  up, and the car of the order being carried.

## What is hidden or locked

| While learning | |
| --- | --- |
| Hidden | Side tiles (Shop, Events, Rewards, Co-op, and the old Daily tile), Marketing, Decorate, boost and offer bars, every HUD row but Cash |
| Manage window | Only the Tree Lot area chip; tabs appear step by step (Order and Analytics first, Birds on Turkey, Upgrades on Parking, Employees on Cashier); Catalog, Sell back and perks are hidden; every buy button but the step's own is grayed |
| Server | `Tutorial.Gate` refuses any action that isn't safe ("Finish the tutorial first!"); an order must be exactly 5 trees with no decor |

Hidden pieces are held with a `TutorialHeld` attribute and kept hidden every frame at the end of rendering. The boost
tray (`Client.TreeLot.Boosts`) reads the attribute itself: before, it and the tutorial fought over `Visible` every
frame, and each hide left a fading copy behind, so the badges twitched.

### The unlock show

When the tutorial finishes live, the screen dims and every piece it hid gets its own reveal, one after another
(1.15 s apart, each flying home while the next pops up): SHOP, EVENTS, REWARDS, CO-OP, DECORATE, then the HUD rows
RATING, LOT STATUS, CO-OP, DAY, HIGH DEMAND and WEATHER. Each one:

1. Pops up mid-screen, big, over two spinning sunbursts (gold and white, `Tutorial.RAYS`) with a gold
   "SHOP UNLOCKED!" title (from the piece's `Caption`, `Title` or `Label`), and bursts sparkles (`Tutorial.SPARKLE`).
2. Shakes, then flies to its place with a sparkle trail.
3. Lands with a gold ring, a few sparks and a bump.

Lines, the boost tray and the offers bar come back without a show. A HUD row's hover parts (weather details, the
High Demand list) are hidden on the flying copy. The old Daily tile stays hidden; Rewards is the `SideMenu.Quests`
tile. The other areas (Pumpkin Patch, Cafe, Whole Lot) appear in the Manage window. A lot that finished while nobody
was watching just shows everything.

## Code

| Where | What |
| --- | --- |
| `ReplicatedStorage.Content.TreeLot.Tutorial` | Steps, texts, icons, the arrow image, what is hidden, the funnel names, which tab opens on which step |
| `Systems.TreeLot.Tutorial` (server) | Steps on Tick, the action gate, the cash top-up, refills, the snapshot (`snapshot.Tutorial`) |
| `Client.TreeLot.Tutorial` | `TutorialGuide` ScreenGui: card, arrows, world arrows, hiding, the unlock animation |
| `Client.TreeLot.Manager` | Tab filtering, cart limit, grayed buttons |
| `LotService.Gate` | New hook: return `false, reason` to refuse an action |

Saves made before the tutorial have no `Tutorial` field and never see it. New saves start with
`Tutorial = { Step = "Order", Served = 0 }`.

## Funnels

**Onboarding** (once per player): Joined → Lot Opened → Trees Ordered → Delivery Arrived → Trees Stocked → First
Sale → Customer Served → Third Customer Served → Turkey Bought → Parking Bought → Tutorial Complete → Quest Claimed →
Second Lot Day. The old "First Upgrade" and "Tree Planted" steps are gone.

**Robux shop** (per session): Shop Opened → Buy Pressed → Purchase Completed → Purchase Processed. The last two are
logged by `Analytics.PurchaseProcessed` when the server actually grants the item (a boost growing, a cash pack
paid, a pass newly owned). The tutorial's cash top-up is logged as source `Tutorial` (Onboarding).
