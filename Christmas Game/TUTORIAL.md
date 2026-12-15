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
| `Parking` | Buy more parking | Upgrades tab → Parking Tier 2 → BUY | Parking is tier 2 |
| `Cashier` | Hire a cashier | Employees tab → Cashier → HIRE | A cashier is hired |
| `Done` | (card goes away) | Everything unlocks | |

Starting the `Parking` step tops the lot's cash up to exactly what the parking and the cashier cost ($3,200), with
a "Tutorial bonus" toast, so the player can't run short. The tutorial has no bird purchase (BuyTurkey is refused
while it runs); an old save still on `Turkey` moves on to `Parking`.

## Birds unlock

Birds unlock with the first land expansion (the Back Lot). When it is bought, a BIRDS tile pops up over MANAGE with
the unlock show ("BIRDS UNLOCKED!"), then the objective card says **Get your FREE turkey** and the arrows lead to
the Birds tab and the GET TURKEY · FREE button. The first turkey is free (`FreeTurkeyUsed` in the save). See
[Turkeys](TURKEYS.md#unlocking).

While selling, customers only want trees the lot has out, with the top budget, so nobody walks out. If the lot runs
dry for 6 seconds, a few free Small trees are put out.

## After the tutorial: next steps

*Added 2026-12-14.* The objective card and its arrows keep going after the tutorial (`Client.TreeLot.Tutorial`
`nextStep`, after the free turkey step):

1. **Claim your daily reward** while today's reward waits (`Panels.DailyReady()`); the arrow points at REWARDS.
2. While the HQ is level 1: **Put out 15 trees** (`Tutorial.NEXT_TREES`, the card counts `OnLot` up to 15; arrows
   at the bays that hold trees, `snapshot.StockBays`, then at FILL), **Hire a Lot Worker** (Manage → Employees →
   Hire staff → Lot Worker), **Upgrade your HQ** (Manage → Land → the HQ's buy button).
3. Then the first unclaimed quest: its task with `have/goal` in gold, or **Quest done! Claim it in REWARDS**.

Before all of these, while a paid order waits at its car and no Lot Worker is hired: **Load order #N onto its
car** with the time it has left. The server's after-tutorial snapshot sends `Loading = { Pickup, Cars, Order,
LeavesAt }` (the order that leaves first); the arrows point at its tree, then at its car once carried.

Shop and Events come in stages (`Client.TreeLot.Tutorial` `due`): SHOP after the first sale after the tutorial
(`snapshot.SoldSinceTutorial`), EVENTS 3 minutes after that. Only lots with `TutorialDoneAt` (finished from
2026-12-14) wait; older lots get them at once. `skipTutorial` sets `TutorialDoneAt` too.

The trees step counts as done once reached in a session or once a Lot Worker is hired. When the tutorial ends,
Daily Rewards opens by itself about 5 s later if the reward waits ([Quests](QUESTS.md#ui)).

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
| Hidden | Side tiles Shop, Events and Rewards (and the old Daily tile), Marketing, Decorate, boost and offer bars, every HUD row but Cash and Co-op. Settings and Co-op stay on screen the whole time |
| Manage window | Only the Tree Lot area chip; tabs appear step by step (Order and Analytics first, Upgrades on Parking, Employees on Cashier); Catalog, Sell back and perks are hidden; every buy button but the step's own is grayed |
| Server | `Tutorial.Gate` refuses any action that isn't safe ("Finish the tutorial first!"); an order must be exactly 5 trees with no decor |

Hidden pieces are held with a `TutorialHeld` attribute and kept hidden every frame at the end of rendering. The boost
tray (`Client.TreeLot.Boosts`) reads the attribute itself: before, it and the tutorial fought over `Visible` every
frame, and each hide left a fading copy behind, so the badges twitched.

### The unlock show

When the tutorial finishes live, the screen dims and Shop, Events and Rewards each get their own reveal, one after
another (1.15 s apart, each flying home while the next pops up). Everything else it hid (DECORATE, the HUD rows, the
boost tray, the offers bar) simply comes back. Each reveal:

1. Pops up mid-screen, big, over two spinning sunbursts (gold and white, `Tutorial.RAYS`) with a gold
   "SHOP UNLOCKED!" title (from the piece's `Caption`, `Title` or `Label`), and bursts sparkles (`Tutorial.SPARKLE`).
2. Shakes, then flies to its place with a sparkle trail.
3. Lands with a gold ring, a few sparks and a bump.

The old Daily tile stays hidden; Rewards is the `SideMenu.Quests`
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
Sale → Customer Served → Third Customer Served → Parking Bought → Tutorial Complete → Quest Claimed →
Second Lot Day. The old "First Upgrade" and "Tree Planted" steps are gone.

**Robux shop** (per session): Shop Opened → Buy Pressed → Purchase Completed → Purchase Processed. The last two are
logged by `Analytics.PurchaseProcessed` when the server actually grants the item (a boost growing, a cash pack
paid, a pass newly owned). The tutorial's cash top-up is logged as source `Tutorial` (Onboarding).
