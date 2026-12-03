# Client modules

Modules in `ReplicatedStorage.Modules.Client.TreeLot`, all `ClientOnly`.

```lua
local TreeLot = game.ReplicatedStorage.Modules.Client.TreeLot
local State = require(TreeLot.State)
```

## State

The lot as the server last described it. Every screen reads from here.

| Member | Returns | Does |
| --- | --- | --- |
| `Get()` | snapshot? | The last snapshot, or nil off a lot ([fields](packets.md#the-snapshot)) |
| `Changed` | Signal(snapshot) | Fires on every new snapshot |
| `LeftLot` | Signal | The player left their lot |
| `Action(name, args?)` | | Sends `Packets.Lot.Action` |
| `MyCarry()` | carry? | What this player carries: `{ Kind = "Bay", Bay, Size }`, `{ Kind = "Order", Order }`, `{ Kind = "Move", Tree, Species, Size, Rot }` |
| `Money(n)` | string | `"$1,234"` |
| `Clock(seconds)` | string | `"01:05"` |
| `Stars(rating, withNumber?)` | string | Rich text: five stars, the earned ones gold |
| `Lot()` | Folder? | The player's plot |

## Screens

| Module | Public API | Notes |
| --- | --- | --- |
| `Hud` | `Toast(text, kind?)` | The always-on HUD; holds speech bubbles back while a customer's card is up |
| `Saves` | `Open()`, `Close()`, `Render()` | Plot picker and lots panel; `Close` only works once the player is on a lot |
| `Panels` | `Open(menuName)`, `RenderCoop()` | Menu names: `LotMenu`, `LotQuests`, `LotDaily`, `LotCoop` |
| `Manager` | `Show(tab?)`, `Close()`, `IsOpen()` | Tabs: `Supplier`, `Catalog`, `Employees`, `Land` (Upgrades: pages `Land`, `PlayerUpgrades`), `Turkeys` (Birds: pages `Turkeys`, `BirdSettings`), `Analytics` |
| `Marketing` | `Open()`, `AdLeft(id)`, `EffectLines(info)`, `Clock(seconds)` | The Marketing window and ad timers ([Marketing](../MARKETING.md#the-marketing-window)) |
| `Decorate` | `Set(on)` | Decorate mode on or off |
| `CustomerTags` | `Showing(character)` | True while that customer's card is up |
| `Carry` | (none) | Planting and moving ghost, carry bar |
| `Fit` | (none) | Scales every screen ([UI](../UI.md#phones-and-small-screens)) |
| `Contrast` | `Readable(color, bg, minimum?)`, `Edge(fill)`, `Watch(root)` | Keeps text at 4.5:1 against its fill; button edges with `EdgeFromFill` follow the fill ([UI](../UI.md#contrast)) |
| `Shop` | `Open()` | The Robux shop and its tiles ([Shop](../SHOP.md)) |
| `Boosts` | (none) | The boost badges in the bottom-left corner ([Shop](../SHOP.md)), and one per running ad |
| `Tooltip` | `Set(object, text?, title?)` | Tooltips on icons in `PlayerGui.Lot` ([UI](../UI.md#tooltips)) |
| `Invites` | `Open()` | INVITE FRIENDS window and the CO-OP INVITE popup ([Inviting friends](../LOTS_AND_SAVES.md#inviting-friends)) |
| `LotName` | `Open()` | The LOT NAME window: any member renames the lot while playing ([Lots and saves](../LOTS_AND_SAVES.md#renaming-while-playing)) |
| `ActionButtons` | `Action(button)` | Binds buttons with an `InputAction` attribute to that action (`InputBinding.UIButton`) and shows its key with an InputActionLabel ([UI](../UI.md#action-buttons-and-key-hints)) |

## Helpers

| Module | Function | Returns | Does |
| --- | --- | --- | --- |
| `Aim` | `Point(groundY)` | Vector3? | Where the player points on the ground |
| `Aim` | `UsingMouse()` | boolean | Last input was mouse or keyboard |
| `Aim` | `OverButton(own?)` | boolean | The mouse is over a visible button other than `own` |
| `Views` | `Tree(viewport, species, size)` | | A tree model (or its picture) in a ViewportFrame |
| `Views` | `Turkey(viewport, gold?)` | | A turkey |
| `Views` | `Model(viewport, model, key?)` | | Any model |
| `Sfx` | `Play(name)` | | A sound with no place |
| `Sfx` | `PlayAt(name, at)` | | A 3D sound |

## Example

```lua
local State = require(game.ReplicatedStorage.Modules.Client.TreeLot.State)
local Hud = require(game.ReplicatedStorage.Modules.Client.TreeLot.Hud)

State.Changed:Connect(function(snapshot)
	if snapshot and snapshot.Cash >= 10000 then
		Hud.Toast("Ten thousand!", "Good")
	end
end)
```
