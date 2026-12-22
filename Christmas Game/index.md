# Christmas Game

A co-op Christmas tree lot tycoon. Players run a tree lot on one of four plots: buy trees from a supplier, wait for
the delivery truck, put the trees out, check customers out and carry each sold tree to the customer's car. Turkeys
roam the lot and sell for more as they grow. Upgrades grow the land, the parking and the HQ.

!!! info "Status"

    Current. Last verified: 2026-11-30, Roblox Studio playtests (one player). Co-op with two real players and
    teleports between servers are **not verified**; see [Next steps](NEXT_STEPS.md).

## At a glance

| | |
| --- | --- |
| Place | "Run a Christmas Empire": placeId `121025983730234`, universe `10779702393` |
| Built on | The [Game Template](../game-templates/game-template.md) (module loader, Packets, Scribe, settings, menus) |
| Saves | Shared co-op lot saves in their own DataStore (`TreeLotSaves_v1`), not in Scribe |
| Code | `ServerScriptService.Modules.Systems.TreeLot`, `ReplicatedStorage.Modules.Client.TreeLot`, `ReplicatedStorage.Modules.Shared.TreeLot`, `ReplicatedStorage.Content.TreeLot` |
| UI | Built in Studio: `ReplicatedFirst.UILoader.Lot` (ScreenGui `Lot`) and templates in `ReplicatedStorage.Assets.TreeLot.Templates` |
| Models | The owner's models in `ReplicatedStorage.Assets.Models` (trees, bundles, turkeys, houses, car, truck) |

## The game loop

1. **Pick a plot, then a lot.** The plot picker flies the camera over each plot; the lots panel lists the player's
   Solo and Co-op lots. See [Lots, saves and co-op](LOTS_AND_SAVES.md).
2. **Order trees** at the tree lot's purchase computer (BUY STOCK → Tree Supplier). The truck brings them as bundles to the
   drop-off bays. See [Supplier and delivery truck](SUPPLY.md).
3. **Put trees out** from a bay anywhere on owned land, at any angle. Move them later. See
   [Trees and bays](TREES.md).
4. **Customers** drive in, park, walk in through the nearest gate, pick a tree, line up and pay. Families and rich
   customers come too. See [Customers](CUSTOMERS.md).
5. **Load the car.** Carry the sold tree (its order number is highlighted) to the customer's car. They score
   delivery and checkout speed, which with product variety and decoration make the lot's rating. See
   [Customers](CUSTOMERS.md#rating).
6. **Grow.** Hire cashiers and lot workers ([Staff](STAFF.md)), raise turkeys ([Turkeys](TURKEYS.md)), decorate
   ([Decor](DECOR.md)), upgrade land, parking and HQ ([Plot and upgrades](PLOT.md)), and claim quests and daily
   rewards ([Quests and daily rewards](QUESTS.md)).

## Start here

| You want to… | Read |
| --- | --- |
| Work on the game as an AI agent | [CLAUDE.md](CLAUDE.md), then the guide below for the system you touch |
| Add a tree species, an upgrade, decor, a quest or a sound | [Adding content](ADDING_CONTENT.md) |
| Make the plot change when something is bought | [Plot and upgrades](PLOT.md#changing-the-plot-for-upgrades) |
| Call a system from code | [API](api/index.md) |
| See what changed | [Changelog](CHANGELOG.md) |

## System guides

| Guide | Covers |
| --- | --- |
| [Lots, saves and co-op](LOTS_AND_SAVES.md) | `LotService`, `SaveStore`, the plot picker and lots panel, modes, co-op codes, following friends to another server |
| [Plot and upgrades](PLOT.md) | Land, parking, HQ, HQ locks, extra upgrades, `ShowWhen` / `HideWhen`, gates, the road, weather |
| [Trees and bays](TREES.md) | Bays, planting, moving trees, pricing, sold trees and order numbers |
| [Supplier and delivery truck](SUPPLY.md) | Stock, orders, the truck and unloading |
| [Customers](CUSTOMERS.md) | Wants, browsing, the line, checkout, delivery, reviews, rating, High Demand, families, rich customers, turkey offers |
| [Staff](STAFF.md) | Cashiers and lot workers |
| [Turkeys](TURKEYS.md) | Buying, ageing, selling, offers |
| [Decor](DECOR.md) | The catalog, crates, decorate mode, appeal |
| [Quests and daily rewards](QUESTS.md) | Hourly quests, the bonus, the 7-day streak |
| [Treesmas](TREESMAS.md) | The plaza Christmas tree: 11 ornaments, the Star, buffs, Mission Treesmas, the EVENTS view |
| [Shop](SHOP.md) | Robux items: the 2x cash boost, cash packs, Instant Delivery |
| [Areas](AREAS.md) | Several businesses on one plot: the pumpkin patch, the café and corn maze, the Advent calendar |
| [Marketing](MARKETING.md) | Foot traffic, walk-ins, signs and ads |
| [Tutorial](TUTORIAL.md) | The guided first run, what it hides, next steps, funnels |
| [Admin tools](ADMIN.md) | The Admin Panel and the testing commands |
| [Vehicles and traffic](VEHICLES.md) | How cars and the truck drive, park and leave; background traffic |
| [UI](UI.md) | Every screen, the look, icons, scaling for phones |
| [Sound](SOUND.md) | The sound list and what plays when |
