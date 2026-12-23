# The trip

One trip from the first city to the last: 150,000 studs of road (about 26 miles), 12 legs, one shared wallet.

## At a glance

| | |
| --- | --- |
| Server | `Systems.Trip.TripService` (phases, towing), `Wallet` (money), `Ending` (gifts and results), `TripStats`, `Notify` |
| Shared | `Shared.TripState`: what everybody can see, as attributes on `ReplicatedStorage.TripState` |
| Tuning | `Content.Trip`, `Content.Gifts` |
| Packets | `Shared.Packets.Trip` |

## Phases

`TripState.Phase` says where the trip is. `Trip.PhaseChanged(phase)` fires on every change.

| Phase | What happens |
| --- | --- |
| `Lobby` | A lobby server. See [Party and lobby](PARTY.md) |
| `Loading` | A seed is picked, World builds the first road and city 0, the van is spawned, everyone is placed beside it |
| `Trip` | Driving, buying, selling |
| `Arrived` | The van is in the last city; the gift desk is open |
| `Ended` | Results are shown. After 120 s everyone goes back to the lobby |

In Studio, Play goes straight into a trip. Workspace attributes for testing: `TripSeed` (number) fixes the road,
`StudioLobby = true` opens the lobby instead, `ScribeNoSave = true` saves nothing.

## The fuel promise

A full tank bought in one city reaches the next city with 5% left, for every van. `Content.Trip` works the tank out from
the road:

```text
TANK_STUDS = (CITY_SPACING - 2 x CITY_HALF_LENGTH) / (1 - FUEL_RESERVE)
           = (12,500 - 1,200) / 0.95 = 11,895 studs
```

Fuel burns per stud driven and never inside a city's limits, so driving around town is free. Change `CITY_SPACING` and
the promise still holds. Side trips off the main road are what gas cans are for.

**Out of fuel on the open road** sets `TripState.Stranded`. The party can:

- pour in a gas can;
- pay for a **tow** to the next city: 35% of the party's cash (`TowPrice`), at least $40, and never more than it has;
- use a **Roadside Rescue** (Robux): a full tank and a repair on the spot. See [Store](STORE.md).

**Broke in a city** with nothing left to sell: once per city a stranger gives the party enough for a tank and a box.
Nobody can be stuck for good.

## Money

```lua
-- Runs on: server
local Wallet = require("@Systems/Trip/Wallet")

if not Wallet.Spend(36, "Chips box", player) then
	Notify.Toast(player, "Not enough cash", "Bad")
	return
end
Wallet.Earn(9, "Chips", player, customerPosition)   -- shows a popup there
```

Cash is whole dollars, shared by the party and gone when the trip ends. Only `Wallet` changes it. It fires
`Wallet.Earned` and `Wallet.Spent(amount, reason, player)`.

## The ending

At a `GiftDesk` marker in the last city every player picks **a gift the party can afford and who it is for**
(`Content.Gifts`):

- **Give it** to Mom, Dad, Grandma, a little sibling, a teacher or a best friend: the player earns **Hearts**, kept
  forever, and gets a letter back.
- **Keep it**: it becomes a trophy.

One choice each, made against the party's whole cash, so nobody spends a friend's share. A free handwritten letter is
always on the table. Once somebody has chosen, the others have 90 s. Then `Packets.Trip.Results` shows what each player
did, with one award each.

## How to verify

1. Play in Studio with `ScribeNoSave = true`.
2. From the server command bar, set `ReplicatedStorage.TripState` attributes `Phase = "Arrived"` and `Cash = 5000`.
3. A gift that costs more than the cash is refused, the first valid one is accepted, a second one is refused.
