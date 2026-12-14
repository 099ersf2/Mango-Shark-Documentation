# Admin tools

Testing tools for the users in `ReplicatedStorage.Modules.Classes.Admins` (`UserIds`). Nobody else can open the panel
or run the commands: Cmdr's `Hooks.BeforeRun` checks the list for every command, and the panel's remote checks it
again on every call.

## Admin Panel

Run `adminpanel` (aliases `ap`, `unlocks`) in the Cmdr bar. It opens the panel; running it again closes it.

- **Where it lives:** `ServerStorage.AdminPanel`, a ScreenGui with one LocalScript (`Panel`) that builds the window.
  It never reaches other players: the command copies it into the admin's own `PlayerGui`.
- **What it shows:** everything the admin's current lot can unlock, grouped by area (Tree Lot, Pumpkin Patch,
  Cafe, any other enabled area), then Marketing Signs and the Bird House.
    - Levels (Lot Expansions, Parking, HQ, Patch Size, Nest Rows, Offline Growth) have **−**, **+** and **MAX**.
    - Areas, extras and signs have **ON / OFF**.
- **Quick actions** along the top: MAX ALL, SKIP TUTORIAL, +$100K, 5-STAR REVIEWS, NEW DAY, TRUCK NOW, +5 CARS,
  +5 WALK-INS, BUS.
- Setting something skips its cost and requirements, runs the same hooks buying it runs (`AreaUnlocked`,
  `AreaLevel`, `AreaExtra`, `DropOffsChanged`), redraws the plot and saves.
- Levels can go **down** too. Trees already placed on land that is taken away stay where they are.
- The window can be dragged by its title and scales down on small screens.

The panel talks to `Systems.TreeLot.Admin` through `ReplicatedStorage.AdminPanelRemote` (a RemoteFunction the
module makes at start): `"Catalog"`, `"Set", key, value` and `"Action", name`. Each returns
`{ Ok, Message, Catalog }`.

## ADMIN side tile (phones and tablets)

Admins get an **ADMIN** tile (shield icon) in the side menu, after CO-OP. Tapping it opens the Cmdr command bar and
tapping it again closes it, so commands work without the F2 key. It folds away with the other tiles on HIDE.

- **Only admins get it, from the server.** `ServerStorage.AdminTools` holds the LocalScript `CmdrButton`.
  `Admin.GiveTools(player)` copies it into the player's `PlayerGui` when they join, and only if they are in
  `Classes.Admins`. Other players never receive the script, and every command is still checked by Cmdr's
  `BeforeRun` hook.
- The script copies the CO-OP tile, names it `Admin` and follows `SideMenu`'s `Folded` attribute
  (`Client.TreeLot.Panels`). If the Lot screen is rebuilt, it adds the tile again.

## Commands

`Player` is optional on all of these: it defaults to the admin's own lot.

| Command | What it does |
| --- | --- |
| `adminpanel` (`ap`, `unlocks`) | Opens or closes the Admin Panel |
| `maxlot [Player]` | Unlocks and maxes everything: areas, levels, extras, signs, the bird house |
| `spawncars [Count] [Player]` (`cars`) | Sends car customers now, default 5, at most 30. Only as many as there are free parking spots |
| `spawnwalkins [Count] [Player]` (`walkins`) | Sends walk-in customers from the sidewalk now, default 5, at most 30 |
| `spawnbus [Player]` (`bus`) | Sends a bus now. Needs the Bus Stop expansion, and no bus already on the way |
| `skiptutorial [Player]` | Finishes the lot's tutorial |
| `newday [Player]` | Ends the day on the lot's next tick, with the usual new-day hooks |
| `truck [Player]` | Sends the delivery truck with everything ordered now |
| `setcash <Amount> [Player]` | Sets the lot's cash exactly |
| `setrating <Stars> [Player]` | Fills the Delivery and Checkout reviews with one score. Variety and Decor stay live |
| `addserved <Count> [Player]` | Adds to the served count (for HQ requirements) |
| `sethq <Level> [Player]` | Sets the HQ level, skipping cost and requirements |

The older admin commands are still there: `giveCash`, `boost` (see [Shop](SHOP.md)), `weather` and `announce`.

## Code

| What | Where |
| --- | --- |
| Server logic, the remote | `ServerScriptService.Modules.Systems.TreeLot.Admin` |
| The panel | `ServerStorage.AdminPanel` (LocalScript `Panel`) |
| The ADMIN side tile | `ServerStorage.AdminTools` (LocalScript `CmdrButton`), given by `Admin.GiveTools` |
| Commands | `ServerScriptService.Modules.Services.CmdrSetup.Commands`: `AdminPanel`, `MaxLot`, `SpawnCars`, `SpawnWalkIns`, `SpawnBus`, `SkipTutorial`, `NewDay`, `Truck`, `SetCash`, `SetRating`, `AddServed`, `SetHq` (each with its `…Server` module) |
| Spawning | `Customers.SpawnCar(lot)`, `Customers.SpawnWalkIn(lot)`, `Customers.SpawnBus(lot)`, `Customers.FreeSpots(lot)` |
| Truck now | `lot.AdminTruckNow` in `Systems.TreeLot.Supply` (used once, like Instant Delivery) |

## History

- 2026-12-13: added the Admin Panel and the commands above. Later the same day: the ADMIN side tile for mobile.
