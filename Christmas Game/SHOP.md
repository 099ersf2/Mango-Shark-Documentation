# Shop

*Added 2026-12-01.*

## What it is and how it plays

The shop sells Robux items that help a lot earn and grow:

| Item | Kind | Price | Does |
| --- | --- | --- | --- |
| **2x CASH** (featured) | Dev product | 49 R$ | For 15 minutes, everything the lot earns from sales, tips, turkeys and geese is doubled. Buying again adds 15 more minutes (up to 4 hours left) |
| **Stack of Cash** | Dev product | 25 R$ | $5,000 into the lot |
| **Bag of Cash** (POPULAR) | Dev product | 99 R$ | $30,000 into the lot |
| **Vault of Cash** (BEST VALUE) | Dev product | 399 R$ | $150,000 into the lot |
| **Instant Delivery** (key `ExpressDelivery`) | Game pass | 149 R$ | The truck heads out the moment an order is placed, on every lot the owner plays. It still drives in from the road, backs up and unloads with the usual animations |

- **Co-op:** a boost or Instant Delivery owned by anyone on the lot helps the whole lot. The 2x is not stacked by two
  players; the latest end time counts. The lot sees "*name* started 2x CASH!".
- **Cash packs** land in the lot the buyer is on. Bought while not on a lot, the cash waits and lands when they open
  one ("*name* added $30,000 to the lot!").
- **The boost keeps running** across rejoins and servers: it is saved with its end time.
- **Prices** shown are Roblox's own (read when the shop opens), so changing a price in Creator Hub needs no code.

## Screens

- **Opening it:** the gold **SHOP** tile, in the side menu; the
  HUD's gold **2x CASH** pill while a boost runs.
- **The panel** (`Lot.Shop`, 900 × 400 like the other dialogs):
    - left, the featured 2x CASH card: gold, a light sweep across it every few seconds, a white glass badge with the
      green cash bills and a red "2×" tag bobbing,
      **ACTIVE 12:34 LEFT** while it runs;
    - right, **CASH PACKS** (three cards, ribbons on two; each shows a pile of 1, 3 or 5 cash bills and its amount in
      Fredoka) and **GAME PASSES** (one row per pass; INSTANT DELIVERY is blue with a white truck badge).
- **Price buttons:** green with the Robux sign; **SOON** (grey) until the item has an id; **OWNED** for an owned pass.
- **A purchase going through:** confetti bursts from the card, it pops, and the Reward sound plays. Any Robux
  purchase made with the shop closed (a maze skip from the Maze Guide, a pass prompt elsewhere) gets full-screen
  confetti instead (`ReplicatedStorage.Modules.Utilities.Confetti`).
- **Every card's badge** is the item's real pass / product icon (`Badge.ProductIcon`, see [UI](UI.md)).
- **Candy Cane card** shows the pass's own Roblox icon (`Badge.Inner.PassIcon`, baked into the template and
  refreshed from `GetProductInfoAsync` when the shop starts) instead of the 3D cane model.
- **Cash products** (Stack, Bag, Vault of Cash) show the cash pile instead (`Utilities.Confetti.Cash`): a pile of
  cash with "+$5,000" (the item's amount) pops up with a little confetti, then the bills fly into the shop header's
  cash pill when the shop is open, or the HUD's cash counter when it isn't. The card still pops.
- **Maze skip** also readies the maze doghouse again (`MazeRaccoonReadyAt` back to 0).
- **Boost badges:** active boosts show as round badges in the bottom-left corner (`Lot.Boosts`,
  `Client.TreeLot.Boosts`), away from cash, stars and weather. **2x CASH** has a gold ring and a lightning bolt, with
  the time left over its bottom edge (h:mm:ss over an hour); the bolt shakes in the last minute. **INSTANT DELIVERY**
  has a blue ring and a truck, and no timer because it's a pass. Hovering (or tapping) a badge shows a tooltip saying
  what it does, and who started the boost. Clicking one opens the shop. On touch screens the tray sits higher, clear
  of the thumbstick. The old `Hud.Boost` pill is gone.

## How it works

Scribe does the buying. `Content.TreeLot.Shop` is a Scribe fragment (tagged `ScribeFragment`), and `Shared.Data`
adds its `Template`, `Products` and `Passes` to the game's Scribe bundle:

| Scribe feature | Used for |
| --- | --- |
| `Products` (dev products, each with a `Grant`) | The boost and the cash packs. Receipts are fail-closed: Roblox is only told the purchase is done once the grant is saved |
| `Passes` | Instant Delivery; `Data.Server.Owns` / `Data.Client.ObserveOwned` |
| `Data.Server.PromptPurchase(player, key)` | Opens Roblox's prompt for a product or pass by its key |
| `Scribe.Timed` field `CashBoostEnds` | The boost: its value is the end time, and Scribe clears it to 0 when it runs out, even offline |
| `Scribe.Int` field `ShopCash` | Bought cash waiting for a lot |

Then:

1. A price button sends the `Buy { Key }` action. `Systems.TreeLot.Shop` checks the item has an id (else "coming
   soon") and a pass isn't owned, then calls `PromptPurchase`.
2. The product's `Grant` runs inside a Scribe transaction:
    - **boost:** `CashBoostEnds.SetTimed(now + left + 15 min, left + 15 min)`;
    - **cash:** `ShopCash.Increment(amount)`.
3. Every lot tick (1 s), `Systems.TreeLot.Shop`:
    - sets `lot.IncomeMultiplier` (2 while anyone on the lot has a boost), read by `LotService.Earn` for sales, tips,
      turkeys and geese;
    - sets `lot.InstantDelivery` (true while anyone on it owns the pass or has an admin boost). `Supply`'s waiting
      truck checks it every 0.25 s: when it's on and an order is waiting, the truck sets off at once and its arrival
      becomes one drive from now (the delivery timer shows that drive);
    - moves each online player's `ShopCash` into the lot (`Earn` reason `"Shop"`, not counted as revenue);
    - adds `snapshot.Shop = { BoostEnds, BoostBy, Multiplier, Express, ExpressEnds }`.

Items with `Id = 0` are not declared to Scribe at all, so the game runs before the products exist.

## Giving boosts (admin command)

Admins can give either boost for a set time from the Cmdr command bar:

```
boost <player> <cash|express> <time>
```

- **Time** is a Cmdr duration: `30s`, `15m`, `1h`, `1h30m`, `2d`. A number needs a unit, except `0`, which turns
  the boost off.
- **cash** sets that player's saved 2x CASH timer to exactly that long from now (it replaces the time left rather
  than adding to it, so a shorter time shortens it). It works like a bought boost: it is saved, follows them to any
  lot, and the lot gets the usual "started 2x CASH!" toast. `Shop.GiveCashBoost(player, seconds)`.
- **express** gives the lot the player is on Instant Delivery for that long (`lot.ExpressEnds`, not saved, since
  the pass itself has no timer). The lot gets a toast, its truck badge shows the time left, and when it runs out the
  lot is told "Instant Delivery ended." Players who own the pass keep it either way. `Shop.GiveExpress(lot, seconds)`.

Examples: `boost 099ersf2 cash 30m`, `boost 099ersf2 express 1h`, `boost 099ersf2 cash 0`.

The command is `Services.CmdrSetup.Commands.Boost` / `BoostServer`, with the `boostType` argument from
`CmdrSetup.Types.BoostType`. Like `giveCash`, it is in the Admin group, so `Hooks.BeforeRun` limits it to admins.

## The products on Roblox

Made 2026-12-01 through Open Cloud; their ids are in `Content.TreeLot.Shop.Items`:

| Key | Kind | Roblox id | Icon asset |
| --- | --- | --- | --- |
| `CashBoost` | Dev product | 3738342800 | 118409802290855 |
| `CashSmall` | Dev product | 3738342847 | 105798625724975 |
| `CashMedium` | Dev product | 3738342861 | 88138170495115 |
| `CashLarge` | Dev product | 3738342866 | 112364557086003 |
| `ExpressDelivery` | Game pass | 2107402577 | 80598039471185 |
| `CandyCane` | Game pass | 2120596950 | 74589018761768 |
| `MazeSkip` (`Shop.MAZE_SKIP_PRODUCT_ID`) | Dev product "Corn Maze Skip", 15 Robux | 3744651154 | 98888106381893 |
| `StarterBundle` (`Shop.STARTER_PRODUCT_ID`) | Dev product "Starter Bundle", 15 Robux | 3746114318 | (none yet) |

The dev product icons above are from 2026-12-12 (Vault 118609636790733, Bag 89635799814545, Stack 73847331862552,
2x Cash 118759045733716).

- **Icons:** 3D renders in the game icon's style (Blender): a bright burst background, the black and white stroke,
  sparkles and snow, with the amount on the cash packs. The truck is the game's `DelivryTruck` rebuilt part for part,
  and Maze Skip uses the corn maze's own corn stalk. Sources (1024 and 512) are in
  `Run a Christmas Empire/Marketing/Shop Icons/`, the Blender scripts in `Marketing/Blender/`
  (`shop_render.py`, `shop_icon.py`).
- **Prices and icons** can be changed in Creator Hub → the game → **Monetization** without code; the shop reads
  Roblox's price.
- **The creator owns every pass,** so in Studio Instant Delivery shows OWNED (and is on) for the game's owner.

### Adding another item

1. Creator Hub → **Monetization** → **Developer Products** (or **Passes**) → create it with an icon and price.
2. Add it to `Content.TreeLot.Shop.Items` with its id, and a card in `Lot.Shop` named after its `Key`.
3. Publish. An item with `Id = 0` shows SOON.

## Starter Bundle

*Added 2026-12-14.* 15 Robux for **$20,000** and **30 minutes of 2x Cash** (`Content.TreeLot.Shop` `STARTER_*`).

- The offer starts when a player's lot finishes the tutorial (`Systems.TreeLot.Shop.StartStarterOffer`), once per
  player ever, and lasts 5 hours. The player data `StarterOfferEnds` holds when it ends (0 = never offered, -1 =
  bought); the player attribute of the same name is kept current.
- `Client.TreeLot.Offers` shows the popup ("INSANE DEAL!", worth 198 Robux in the shop) once a session and a STARTER
  side tile with the countdown. BUY calls the `BuyStarter` action, which refuses once the offer has ended.

## Instant Delivery popup

Once a session, from 5 minutes to 3 hours after the tutorial, a lot without Instant Delivery gets a popup: every
order waits up to 1:00 for the truck, so the pass saves up to 10 minutes an hour. GET IT buys the pass.

## Group reward

*Added 2026-12-14.* `Systems.TreeLot.GroupReward`: while a member of the game's group (the group that owns the game)
is on a lot, `lot.GroupBonus` is 1.05 and `LotService.Earn` pays +5% on sales, tips, turkeys and geese. The
`InGroup` player attribute is checked on join. Non-members see a join screen 2 minutes after reaching a lot and a
+5% GROUP side tile; JOIN prompts the group join and then the `CheckGroup` action checks again.

## Controls

| Input | How |
| --- | --- |
| Mouse / touch | SHOP tile, a boost badge; price buttons |
| Gamepad | The same buttons, with the selection cursor |

## Where things are

| What | Where |
| --- | --- |
| Items, prices, boost numbers, Scribe fragment | `ReplicatedStorage.Content.TreeLot.Shop` |
| Fragment products and passes merged into Scribe | `ReplicatedStorage.Modules.Shared.Data` |
| Boost, Instant Delivery, cash deposits, `Buy` | `ServerScriptService.Modules.Systems.TreeLot.Shop` |
| 2x in earnings | `LotService.Earn` (`lot.IncomeMultiplier`) |
| Faster trucks | `Supply` (`lot.TruckIntervalScale`) |
| Panel, tiles, confetti | `ReplicatedStorage.Modules.Client.TreeLot.Shop` → `Lot.Shop`, `SideMenu.Shop`, `MenuGrid.Body.Shop` |
| Boost badges | `ReplicatedStorage.Modules.Client.TreeLot.Boosts` → `Lot.Boosts`, template `BoostBadge` |
| Edit-time builder | `ServerStorage.TreeLotUIRestyle` → `R.shop` |
| `boost` admin command | `ServerScriptService.Modules.Services.CmdrSetup.Commands.Boost`, `BoostServer`, `Types.BoostType` |

## Changes

- 2026-12-01: added. Later the same day: the `boost` admin command, and saved data that is still loading no longer
  makes the shop's tick throw.
