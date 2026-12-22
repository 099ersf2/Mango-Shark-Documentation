# Code map

Where every part of the Christmas Game lives and how the parts talk. The template's own modules (loader, Scribe,
settings, menus) are listed on the [Game Template](../game-templates/game-template.md#what-is-in-it) page.

## How the pieces talk

```text
 Client.TreeLot.*                                   Systems.TreeLot.*
 ┌──────────────────────────┐  Packets.Lot.Action   ┌──────────────────────────────────────────┐
 │ Saves  Manager  Panels   │ ────────────────────▶ │ LotService: lots, hooks, actions, money   │
 │ Hud  Carry  Decorate     │                       │   ▲ hooks (Load, Tick, Snapshot, ...)     │
 │ CustomerTags  Sfx  Fit   │ ◀──────────────────── │   │                                       │
 │ State (last snapshot)    │  Packets.Lot.State    │ Plot Display Supply Customers Staff       │
 └──────────────────────────┘  Toast / Say / Sound  │ Turkeys DecorService Quests Traffic       │
            │                                       │ SaveStore (DataStore)   Npc (characters,  │
            ▼                                       │                          vehicles)        │
 Content.TreeLot.* (data)  Shared.TreeLot.* (Models, PlotRules, DecorFit)  Assets (models, UI templates, sounds)
```

- The client never changes the lot. It sends an action name and arguments; the system that registered that action
  checks them and changes the lot.
- The server sends the whole lot as one snapshot (`Packets.Lot.State`) whenever it changed, at most 4 times a
  second. Every screen reads `State.Get()`.
- Systems never require each other's features directly except where one is clearly built on another
  (`Customers` uses `Display` and `Plot`; `Staff` uses `Customers` and `Display`; `Supply` uses `Display`).

## Server: `ServerScriptService.Modules.Systems.TreeLot`

| Module | Job | Guide |
| --- | --- | --- |
| `LotService` | Opens lots on plots, co-op, hooks, actions, snapshots, money, reviews, rating, saving, following friends | [Lots, saves and co-op](LOTS_AND_SAVES.md) |
| `SaveStore` | Lot saves, player lot lists and co-op codes in DataStore `TreeLotSaves_v1`, with a session lock | [Lots, saves and co-op](LOTS_AND_SAVES.md) |
| `Plot` | Plot copies of Lot1, land, fences, parking, HQ models, gates, `ShowWhen`/`HideWhen`, area folders, slots, parking spaces, the road, the truck's route, weather, upgrade and area actions | [Plot and upgrades](PLOT.md), [Areas](AREAS.md) |
| `Display` | Trees on the lot, bays, planting, moving, carrying, prices, selling back | [Trees and bays](TREES.md) |
| `Supply` | Supplier stock, orders, the delivery truck | [Supplier and delivery truck](SUPPLY.md) |
| `Customers` | Customers and families, wants, the line, checkout, delivery, reviews, High Demand, turkey offers | [Customers](CUSTOMERS.md) |
| `Staff` | Cashiers and lot workers | [Staff](STAFF.md) |
| `Turkeys` | Turkeys: buying, ageing, wandering, selling | [Turkeys](TURKEYS.md) |
| `DecorService` | Placed decorations | [Decor](DECOR.md) |
| `Quests` | Hourly quests and daily rewards | [Quests and daily rewards](QUESTS.md) |
| `Invites` | Friend invites: same server, other servers (MessagingService), Roblox invite launch data; accept adds and teleports; teammates can be invited back | [Lots and saves](LOTS_AND_SAVES.md#inviting-friends) |
| `Shop` | Robux shop effects: 2x cash boost, Instant Delivery, cash packs, `Buy` | [Shop](SHOP.md) |
| `Npc` | Characters (customers, staff), walking, following; vehicles and driving | [Vehicles and traffic](VEHICLES.md) |
| `Traffic` | Cars that drive past on the road | [Vehicles and traffic](VEHICLES.md#background-traffic) |
| `Treesmas` | Ornament and mission progress, the buffs other systems ask for, opening the plaza tree view | [Treesmas](TREESMAS.md) |
| `Advent` | The plaza Advent calendar: who stands at it, claiming a day's gift | [Areas](AREAS.md#advent-calendar) |
| `Cafe` | Café drink stock, the DrinksComputer order, customers buying drinks | [Areas](AREAS.md#cafe-and-corn-maze) |
| `CornMaze` | The Corn Maze extra: runs, rewards, cooldown and skips, customer visits | [Areas](AREAS.md#cafe-and-corn-maze) |
| `MazeRaccoon` | The doghouse raccoon that chases a player through the maze | [Areas](AREAS.md#cafe-and-corn-maze) |
| `Marketing` | Buying signs and ads, ad timers | [Marketing](MARKETING.md) |
| `Tutorial` | The first run's steps, the action gate, the cash top-up, refills | [Tutorial](TUTORIAL.md#code) |
| `GroupReward` | The +5% earnings while a group member is on the lot | [Shop](SHOP.md#group-reward) |
| `Analytics` | Batches and sends analytics events within a budget | [Performance](PERFORMANCE.md) |
| `Admin` | The Admin Panel, the ADMIN tile and the testing commands | [Admin tools](ADMIN.md) |

## Client: `ReplicatedStorage.Modules.Client.TreeLot`

| Module | Job | Guide |
| --- | --- | --- |
| `State` | The last snapshot, `State.Action`, money and star formatting | [UI](UI.md) |
| `Saves` | Plot picker, lots panel, popups | [Lots, saves and co-op](LOTS_AND_SAVES.md#the-menus-before-play) |
| `Hud` | Cash, rating, status, co-op, day, weather, High Demand, orders, offers, delivery countdown, toasts | [UI](UI.md#hud) |
| `Panels` | Side tiles, Menu, Quests, Daily Rewards, Co-op panels | [UI](UI.md#side-tiles-and-panels) |
| `Manager` | The Lot Manager: the shop at the purchase computer, an area's menu, and the whole lot's upgrades | [UI](UI.md#manage-window) |
| `AreaTracker` | Which area the player is in: the popup and the bottom bar's MANAGE tile | [UI](UI.md#where-you-are) |
| `Carry` | Planting and moving trees (the green/red ghost), carrying orders | [Trees and bays](TREES.md) |
| `Decorate` | Decorate mode | [Decor](DECOR.md) |
| `Aim` | Where the player points on the ground (mouse, or in front of the character) | [Trees and bays](TREES.md) |
| `CustomerTags` | Customer cards (hover, select), the selected customer's outline, the glowing car for your order | [Customers](CUSTOMERS.md#customer-cards) |
| `Views` | 3D models or pictures in ViewportFrames | [UI](UI.md) |
| `Sfx` | Every sound | [Sound](SOUND.md) |
| `Shop` | The shop panel, SHOP tiles, confetti | [Shop](SHOP.md) |
| `Boosts` | The boost badges and their timers, bottom left | [Shop](SHOP.md) |
| `Tooltip` | Tooltips on icons (mouse and touch) | [UI](UI.md#tooltips) |
| `Invites` | INVITE FRIENDS window, the invite popup | [Lots and saves](LOTS_AND_SAVES.md#inviting-friends) |
| `LotName` | The LOT NAME window (rename the lot while playing) | [Lots and saves](LOTS_AND_SAVES.md#renaming-while-playing) |
| `Fit` | Scales every screen to the device | [UI](UI.md#phones-and-small-screens) |
| `Motion` | Opening animations: windows pop, HUD pieces grow in, the Treesmas view's pieces pop in turn | [UI](UI.md#opening-animations) |
| `Chrome` | Header cash chips; `Chrome.SetCash` rolls any cash label with the NumberSpinner | [UI](UI.md#cash-chips) |
| `Contrast` | Keeps every label readable (Color3 contrast methods) | [UI](UI.md#contrast) |
| `ActionButtons` | Buttons fire their InputAction (UIButton bindings); key labels, none on touch | [UI](UI.md#action-buttons-and-key-hints) |
| `Treesmas` | The Treesmas view at the plaza tree, the tree's ornaments per lot, the Star cutscene | [Treesmas](TREESMAS.md) |
| `Advent` | The ADVENT CALENDAR window (Daily's look and day cards) | [Areas](AREAS.md#advent-calendar) |
| `Cafe` | The DRINK SUPPLIER window | [Areas](AREAS.md#cafe-and-corn-maze) |
| `CornMaze` | The maze entrance's sign and prompt, first person inside | [Areas](AREAS.md#cafe-and-corn-maze) |
| `MazeRaccoon` | Draws your maze raccoon | [Areas](AREAS.md#cafe-and-corn-maze) |
| `Marketing` | The marketing window | [Marketing](MARKETING.md) |
| `Tutorial` | The objective card, arrows, what is hidden, the unlock show, next steps afterwards | [Tutorial](TUTORIAL.md#code) |
| `Offers` | The Starter Bundle popup and its side tile | [Shop](SHOP.md#starter-bundle) |
| `CashPopups` | Cash popups for the player's own earnings | [UI](UI.md#cash-popups) |
| `Art` | The Figma shells behind frames and buttons | [UI](UI.md#figma-art) |
| `IconColors` | Keeps icons untinted | [UI](UI.md#the-look) |
| `Weather` | Moves the time of day | [Performance](PERFORMANCE.md) |

## Shared: `ReplicatedStorage.Modules.Shared`

| Module | Job |
| --- | --- |
| `TreeLot.Models` | Ready copies of the owner's models: trees, bundles, turkeys, houses, car, truck, crate |
| `TreeLot.PlotRules` | The `ShowWhen` / `HideWhen` condition language |
| `TreeLot.PlotLayout` | Finds things in a plot's folders ([Shared API](api/shared.md#plotlayout)) |
| `TreeLot.DecorFit` | Where decor fits: the overlap check shared by the decorate ghost and `DecorService` ([Decor](DECOR.md#where-decor-can-go)) |
| `Packets.TreeLot` | The `Lot` packet group ([Packets and actions](api/packets.md)) |

## Content: `ReplicatedStorage.Content.TreeLot`

| Module | Holds |
| --- | --- |
| `Trees` | Species, sizes, heights, wholesale prices, supply, price rules |
| `Land` | Expansions, parking tiers, HQ levels and needs, extra upgrades, placement rules |
| `Economy` | Start cash, day length, supplier, truck, reviews and rating effects, appeal, lot modes and limits |
| `Customers` | Spawning, budgets, patience, High Demand, settling, families, rich customers, traffic, colours, names, speech |
| `Staff` | Roles (each with an optional `Area`), stats, upgrade costs, looks, names |
| `Turkeys` | Stages, values, gold turkeys, offers, wandering |
| `Decor` | Catalog items, appeal |
| `Quests` | Quest pool, goals and rewards, bonus, daily rewards |
| `Shop` | Shop items and ids, boost numbers; Scribe fragment (`CashBoostEnds`, `ShopCash`, products, passes) |
| `Style` | Lot UI colours |
| `Treesmas` | Ornaments (goals, rewards, buffs), Star buffs, Mission Treesmas goals |
| `Icons` | Image ids for UI icons |
| `Marketing` | Signs, ads and their bonuses ([Marketing](MARKETING.md)) |
| `Tutorial` | Steps, texts, what is hidden, funnel names ([Tutorial](TUTORIAL.md#code)) |
| `PlayerUpgrades` | Perks, for one area or the whole lot ([Areas](AREAS.md)) |
| `AdventCalendar` | The Advent calendar's numbers ([Areas](AREAS.md#advent-calendar)) |
| `Drinks` | The café's drinks ([Areas](AREAS.md#cafe-and-corn-maze)) |

The business areas themselves (`TreeLot`, `PumpkinPatch`, `Mall`) are one module each in `ReplicatedStorage.Content.Areas`
([Areas](AREAS.md#how-an-area-is-described)).

## Instances

| Path | What |
| --- | --- |
| `Workspace.Lots.Lot1` … `Lot4` | The plots. Each holds `LotExpansions`, `Fences`, `Parking`, `Paths`, `Posts`, `DropOffs`, `HouseFree`, `Regester`, `Computer`, `Snow`, and at runtime `Runtime` |
| `Workspace.World.Road*` | The road (asphalt parts) |
| `Workspace.Traffic` | Background traffic cars (runtime) |
| `ReplicatedStorage.Assets.Models` | The owner's models |
| `ReplicatedStorage.Assets.TreeLot` | `Templates` (UI), `Sounds`, `Decor`, `Models` (crate) |
| `ReplicatedStorage.Inputs` | Input contexts `TreeLot`, `TreeLotCarry`, `TreeLotDecorate`, `TreeLotPlotPicker` |
| `ReplicatedFirst.UILoader.Lot` | The lot's ScreenGui |
