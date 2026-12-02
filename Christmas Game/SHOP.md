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
| **Express Delivery** | Game pass | 149 R$ | Supply trucks come twice as often, on every lot the owner plays |

- **Co-op:** a boost or Express Delivery owned by anyone on the lot helps the whole lot. The 2x is not stacked by two
  players; the latest end time counts. The lot sees "*name* started 2x CASH!".
- **Cash packs** land in the lot the buyer is on. Bought while not on a lot, the cash waits and lands when they open
  one ("*name* added $30,000 to the lot!").
- **The boost keeps running** across rejoins and servers: it is saved with its end time.
- **Prices** shown are Roblox's own (read when the shop opens), so changing a price in Creator Hub needs no code.

## Screens

- **Opening it:** the gold **SHOP** tile, first in the side menu (now three across); the **SHOP** tile in MENU; the
  HUD's gold **2x CASH** pill while a boost runs.
- **The panel** (`Lot.Shop`, 900 × 400 like the other dialogs):
    - left, the featured 2x CASH card: gold, a light sweep across it every few seconds, the bolt bobbing in its badge,
      **ACTIVE 12:34 LEFT** while it runs;
    - right, **CASH PACKS** (three cards, ribbons on two) and **GAME PASSES** (one row per pass).
- **Price buttons:** green with the Robux sign; **SOON** (grey) until the item has an id; **OWNED** for an owned pass.
- **A purchase going through:** confetti bursts from the card, it pops, and the Reward sound plays.
- **Boost badges:** active boosts show as round badges in the bottom-left corner (`Lot.Boosts`,
  `Client.TreeLot.Boosts`), away from cash, stars and weather. **2x CASH** has a gold ring and a lightning bolt, with
  the time left over its bottom edge (h:mm:ss over an hour); the bolt shakes in the last minute. **EXPRESS DELIVERY**
  has a blue ring and a truck, and no timer because it's a pass. Hovering (or tapping) a badge shows a tooltip saying
  what it does, and who started the boost. Clicking one opens the shop. On touch screens the tray sits higher, clear
  of the thumbstick. The old `Hud.Boost` pill is gone.

## How it works

Scribe does the buying. `Content.TreeLot.Shop` is a Scribe fragment (tagged `ScribeFragment`), and `Shared.Data`
adds its `Template`, `Products` and `Passes` to the game's Scribe bundle:

| Scribe feature | Used for |
| --- | --- |
| `Products` (dev products, each with a `Grant`) | The boost and the cash packs. Receipts are fail-closed: Roblox is only told the purchase is done once the grant is saved |
| `Passes` | Express Delivery; `Data.Server.Owns` / `Data.Client.ObserveOwned` |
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
    - sets `lot.TruckIntervalScale` (0.5 while anyone on it owns Express Delivery), read by `Supply` for the time
      between trucks;
    - moves each online player's `ShopCash` into the lot (`Earn` reason `"Shop"`, not counted as revenue);
    - adds `snapshot.Shop = { BoostEnds, BoostBy, Multiplier, Express }`.

Items with `Id = 0` are not declared to Scribe at all, so the game runs before the products exist.

## The products on Roblox

Made 2026-12-01 through Open Cloud; their ids are in `Content.TreeLot.Shop.Items`:

| Key | Kind | Roblox id | Icon asset |
| --- | --- | --- | --- |
| `CashBoost` | Dev product | 3738342800 | 118409802290855 |
| `CashSmall` | Dev product | 3738342847 | 105798625724975 |
| `CashMedium` | Dev product | 3738342861 | 88138170495115 |
| `CashLarge` | Dev product | 3738342866 | 112364557086003 |
| `ExpressDelivery` | Game pass | 2107402577 | 74465087714000 |

- **Icons:** round badges (dark disc, coloured ring, symbol, label), the same style as the game's other badges. The
  source PNGs (512 × 512) are in `C:/SiegeBadges/TreeLotShop/`, the folder approved for Open Cloud uploads.
- **Prices and icons** can be changed in Creator Hub → the game → **Monetization** without code; the shop reads
  Roblox's price.
- **The creator owns every pass,** so in Studio Express Delivery shows OWNED for the game's owner.

### Adding another item

1. Creator Hub → **Monetization** → **Developer Products** (or **Passes**) → create it with an icon and price.
2. Add it to `Content.TreeLot.Shop.Items` with its id, and a card in `Lot.Shop` named after its `Key`.
3. Publish. An item with `Id = 0` shows SOON.

## Controls

| Input | How |
| --- | --- |
| Mouse / touch | SHOP tile, MENU → SHOP, a boost badge; price buttons |
| Gamepad | The same buttons, with the selection cursor |

## Where things are

| What | Where |
| --- | --- |
| Items, prices, boost numbers, Scribe fragment | `ReplicatedStorage.Content.TreeLot.Shop` |
| Fragment products and passes merged into Scribe | `ReplicatedStorage.Modules.Shared.Data` |
| Boost, Express Delivery, cash deposits, `Buy` | `ServerScriptService.Modules.Systems.TreeLot.Shop` |
| 2x in earnings | `LotService.Earn` (`lot.IncomeMultiplier`) |
| Faster trucks | `Supply` (`lot.TruckIntervalScale`) |
| Panel, tiles, confetti | `ReplicatedStorage.Modules.Client.TreeLot.Shop` → `Lot.Shop`, `SideMenu.Shop`, `MenuGrid.Body.Shop` |
| Boost badges | `ReplicatedStorage.Modules.Client.TreeLot.Boosts` → `Lot.Boosts`, template `BoostBadge` |
| Edit-time builder | `ServerStorage.TreeLotUIRestyle` → `R.shop` |

## Changes

- 2026-12-01: added.
