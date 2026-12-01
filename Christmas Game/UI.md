# UI

Every screen of the tree lot, how they look, and how they fit phones.

!!! info "Status"

    Current. Last verified: 2026-11-30 in Studio at 800×600 (Fit scale 0.59): HUD icons, side tiles, Decorate tile.
    **Not verified:** a real phone; the Quests, Daily and Co-op panels opened by hand.

## At a glance

| Concern | Details |
| --- | --- |
| ScreenGui | `ReplicatedFirst.UILoader.Lot` (moved to `PlayerGui.Lot`), built in Studio |
| Templates | `ReplicatedStorage.Assets.TreeLot.Templates`: `SaveCard`, `NameTag` (staff name and stamina bar), `Analytics`, `QuestCard`, `DailyDay`, `CoopMember`, `OrderChip`, `OfferCard`, `Toast`, `LandCard`, … |
| Client modules | `State`, `Hud`, `Saves`, `Panels`, `Manager`, `Carry`, `Decorate`, `CustomerTags`, `Views`, `Fit`, `Sfx` |
| Data | `Content.TreeLot.Style` (colours), `Content.TreeLot.Icons` (image ids) |

## The look

- **Font:** FredokaOne everywhere. White text has a dark `UIStroke` named `TextOutline`.
- **Panels:** cream (`250,244,228`) with a 5–6px wood-brown border (`122,70,30`) and rounded corners; panel headers
  are dark green (`24,66,48`) with an icon, a title and a red close button.
- **Buttons:** green for go, gold for secondary, red for close and leave, grey when locked.
- **Icons:** `Content.TreeLot.Icons`, from free Creator Store decals: Book, Calendar, Cash, Chart, Close, Gear, Gift,
  Menu, Players, Scroll, Shovel, Star, Tag, Tree, Truck, Wreath. White ones are tinted with `ImageColor3`.

!!! note "Decal ids are not image ids"

    An `ImageLabel` needs the image's id, not the decal's. Get it with
    `game:GetService("InsertService"):LoadAsset(decalId)` in the command bar and read the `Decal.Texture`.

## Screens

### HUD

Top right (`Lot.Hud`): CASH, RATING (stars; blue at a perfect 5.0), LOT STATUS (click to open or close), CO-OP
(opens the Co-op panel), DAY with its progress bar, WEATHER, and HIGH DEMAND. RATING, WEATHER and HIGH DEMAND are
one row each and open on hover (a tap on touch): the rating's boosts, the weather's effects, today's High Demand
trees. Clicking RATING opens `Lot.RatingInfo`: each rating part's stars out of 5. Bottom right:
`Lot.Inspect`, the click card for a customer or employee ([Customers](CUSTOMERS.md#customer-cards)). Left: ORDERS TO
LOAD (order chips) and TURKEY OFFERS (accept / decline). Top centre: DELIVERY ARRIVING countdown and toasts. Bottom:
the DECORATE tile.

### Side tiles and panels

`Lot.SideMenu` (top left, while playing): MENU, QUESTS, DAILY, CO-OP tiles; a red "!" marks something to claim.

| Panel | Opens from | Shows |
| --- | --- | --- |
| `MenuGrid` | MENU | Daily Rewards, Quests, Co-op, My Lots, Settings |
| `Quests` | QUESTS | [Quests and daily rewards](QUESTS.md#ui) |
| `Daily` | DAILY | the 7-day streak |
| `Coop` | CO-OP tile or HUD pill | Solo lot: its player and CO-OP (asks SURE?). Co-op lot: 4 slots (players with avatars and online dots, then open slots) and the code. INVITE FRIENDS opens Roblox's invite window |

Every panel is a `Client.Core.Menus` menu, so one is open at a time.

### Lot Manager

Opened at the lot's computer. Side tabs with icons: Tree Supplier, Catalog, Pricing, Employees, Land, Turkeys,
Analytics. Pages have a title and no tip line. The order cart has no recent-orders list. Analytics has three groups (Today, All time, Your lot now) and a line chart of the last 7 days with
axes, switchable between trees sold and revenue. The Land tab shows expansion, parking, HQ (with requirements) and a card per extra upgrade, each with its
lock.

### Decorate

`Lot.Decorate` is a tall panel at the bottom left: the items in storage as a two-column grid, a short status line
("Pick an item", "Placing Wreath", "No decor yet"), and ROTATE [R], PICK UP and DONE [B] stacked under it.

### World labels

Tree labels show the species, then the size and the price in green (no height). Customers and employees have the
grey skin of a new Roblox avatar (`Customers.SKIN_COLORS`).

### Before play

The plot picker, the lots panel and the popup: [Lots, saves and co-op](LOTS_AND_SAVES.md#the-menus-before-play).

### Over the world

Customer cards and the selected customer's outline ([Customers](CUSTOMERS.md#customer-cards)), tree labels, bay
labels, staff name tags, the `#101 HERE` tag on a waiting car, offer tags on turkeys. All world billboards are sized
in studs (scale), so they stay the same size in the world.

### Settings

`Main.Settings` (the template's screen, restyled): one page with SOUND (four volume sliders), CAMERA (field of view,
applied to the camera) and CONTROLS (Interact and the Settings key; hidden on touch).

## Phones and small screens

`Client.TreeLot.Fit` gives every top-level piece of `PlayerGui.Lot` (and the Settings window) a `UIScale` named
`Fit`:

`scale = clamp(min(width / 1366, height / 800), 0.42, 1.15)`

Full-screen frames (the plot picker) scale their children instead. Build new screens at that 1366 × 800 size with
offsets and they shrink with everything else.

## Example: a new panel

1. Build a frame in `ReplicatedFirst.UILoader.Lot`, hidden, with a `Header` (with `Close`) and a `Body`.
2. In a client module:

```lua
local Menus = require(game.ReplicatedStorage.Modules.Client.Core.Menus)
local gui = game.Players.LocalPlayer.PlayerGui:WaitForChild("Lot")
local panel = gui:WaitForChild("MyPanel")

Menus.Register("LotMyPanel", panel)
panel.Header.Close.Activated:Connect(function()
	Menus.Close("LotMyPanel")
end)
-- open it from a button
Menus.Open("LotMyPanel")
```

Buttons click automatically (`Sfx`); give one the attribute `Sound = "Reward"` for another sound or `Silent = true`
for none.
