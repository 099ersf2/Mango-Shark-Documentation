# Store

What is sold for Robux. Everything is in `Content.Products`; Scribe takes the receipts.

## Turning an item on

1. Make the developer product or game pass on the Creator Dashboard. `SuggestedPrice` is a note for you; the game never
   reads it.
2. Paste its id into the item's `Id` in `Content.Products`. An item with `Id = 0` is not declared, shown or sold.

All four are made and on sale. To change a price, name or icon, edit the item on the Creator Dashboard.

| Key | Kind | Id | First price | Gives |
| --- | --- | --- | --- | --- |
| `Rescue` | Product | 3751180251 | 29 | A full tank and a repair where the van stands. Only offered when stranded |
| `Backpack` | Pass | 2132998484 | 95 | Three more inventory slots |
| `PaintPack` | Pass | 2128718039 | 129 | Three special spray cans in the owner's pockets on every trip |
| `StarterPack` | Pass | 2132888704 | 149 | A bat, two bandages and a gas can at the start of every trip |

## Rules

- No random items. Nothing that beats the free way by more than time. Tix are never sold.
- Never a purchase window while driving or fighting. The free option is always shown as clearly as the paid one.
- Prices differ by region, so never write one in code or UI: ask `Data.Client.ObserveProductInfo`.

## How it works

A product's `Grant` runs inside a Scribe transaction, so it must not yield: it only adds a saved **credit**
(`Credits.Rescue`). `Systems.Trip.Store` then fires `Store.CreditAdded`, and the trip uses the credit if the van is
stranded. A purchase that lands after a crash is still there next time.

```lua
-- Runs on: server
local Store = require("@Systems/Trip/Store")
if Store.Owns(player, "Backpack") then slots += 3 end   -- false while the pass has no id
```
