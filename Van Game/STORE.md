# Store

What is sold for Robux. Everything is in `Content.Products`; Scribe takes the receipts.

## Turning an item on

1. Make the developer product or game pass on the Creator Dashboard. `SuggestedPrice` is a note for you; the game never
   reads it.
2. Paste its id into the item's `Id` in `Content.Products`. An item with `Id = 0` is not declared, shown or sold.

| Key | Kind | Gives |
| --- | --- | --- |
| `Rescue` | Product | A full tank and a repair where the van stands. Only offered when stranded |
| `Backpack` | Pass | Three more inventory slots |
| `PaintPack` | Pass | Three premium paints |
| `StarterPack` | Pass | A bat, two bandages and a gas can at the start of every trip |

## Rules

- No random items. Nothing that beats the free way by more than time. Hearts are never sold.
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
