# Shared modules

Modules in `ReplicatedStorage.Modules.Shared.TreeLot`. They work on both sides.

## Models

Ready copies of the owner's models (`ReplicatedStorage.Assets.Models`). Every copy is anchored and non-colliding,
with a PrimaryPart and its pivot on the ground at its centre, facing -Z; `PivotTo` a ground CFrame.

| Function | Returns | Does |
| --- | --- | --- |
| `Tree(size, color?, speciesId?)` | Model | A tree; `size` is `"Small"`, `"Medium"` or `"Large"` |
| `Bundle(size, color?, speciesId?)` | Model | A netted bundle |
| `Turkey(gold?)` | Model | A turkey (or gold turkey) |
| `House(level)` | Model? | The HQ model for levels 2–4; nil for 1 |
| `Car()` / `Truck()` | Model | A vehicle with an invisible `Root`; attributes `RideHeight`, `Length`; the truck also `BedCenter`, `BedSize` |
| `Crate()` | Model | The decor crate |
| `Radius(size)` | number | Studs a tree of that size needs |

```lua
local Models = require(game.ReplicatedStorage.Modules.Shared.TreeLot.Models)

local tree = Models.Tree("Large", nil, "Pine")
tree:PivotTo(CFrame.new(10, 0.5, -20))
tree.Parent = workspace
```

## PlotRules

The `ShowWhen` / `HideWhen` condition language ([Plot and upgrades](../PLOT.md#changing-the-plot-for-upgrades)).

| Function | Returns | Does |
| --- | --- | --- |
| `Check(condition, land)` | boolean | Evaluates a condition against `save.Land` (`{ Expansion, Parking, Hq, Extras }`) |
| `Shown(instance, land)` | boolean | An instance's `ShowWhen` and `HideWhen` together |
| `Problem(condition)` | string? | Why a condition can't be read; nil when it's fine |

```lua
local PlotRules = require(game.ReplicatedStorage.Modules.Shared.TreeLot.PlotRules)
local land = { Expansion = 2, Parking = 5, Hq = 2, Extras = { Lights = true } }

print(PlotRules.Check("Parking>=5 & Lights", land)) -- true
print(PlotRules.Problem("Cars>=2"))                  -- "Cars" isn't Expansion, Parking or Hq
```
