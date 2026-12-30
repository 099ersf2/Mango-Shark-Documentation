# Adding content

Changes that need no code. Everything is in `ReplicatedStorage.Content`.

## A new item

Add an entry to `Content.Items`. The store, shelves, customers, robbers and UI pick it up.

```lua
-- Content.Items
Popcorn = {
	Name = "Popcorn", Category = "Snack", Pocket = true, Stack = 6,
	BoxUnits = 12, BoxPrice = 40, Sell = 8, MinCity = 2, Demand = 3,
	Mass = 1, Size = Vector3.new(0.9, 1.3, 0.6), Color = Color3.fromRGB(230, 60, 60),
},
```

Then put a model named `Popcorn` in `ReplicatedStorage.Assets.Items`, and its open box in `Assets.OpenBoxes`. The easiest way is to
duplicate a finished one and [change it](ITEMS.md#edit-an-item-or-its-box). The closed box needs no model. Without the others it is a plain block in a plain box;
`Box = "Small"` or `"Frozen"` picks another plain one.

## Everything else

| To change… | Edit |
| --- | --- |
| Trip length, tank, price of gas when stranded, starting cash, day length | `Content.Trip` |
| Van speed, handling, upgrades and their prices | `Content.Vans` |
| Tips, patience, how many people come | `Content.Customers` |
| Raids | `Content.Robbers` |
| Weapons and health | `Content.Weapons` |
| How carrying feels | `Content.Carry` |
| City names, scenery, the look of each kind of country | `Content.World` |
| Gifts, people and their letters | `Content.Gifts` |
| Skills and perks | `Content.Skills` |
| Robux items | `Content.Products` ([Store](STORE.md)) |
| Game title, colors and fonts | `Content.Style` |

After changing prices, play one leg and compare the cash before and after with the target: about $250 cleared on the first
leg for an ordinary party.
