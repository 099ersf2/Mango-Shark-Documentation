# The trip

One trip from the first city to the last: 115,000 studs of road (about 20 miles), six towns, five legs, one shared wallet.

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

A full tank reaches **the next gas station** with at least 5% left, for every van. It does not reach the next city: every leg has a
station close to its middle (46% to 54% of the way), and some legs have one or two more. `Content.Trip` works the tank out from the
road:

```text
TANK_STUDS = (CITY_SPACING - 2 x CITY_HALF_LENGTH) x LONGEST_LEG / (1 - FUEL_RESERVE)
           = 28,800 x 0.57 / 0.95 = 17,280 studs
```

Checked over eight seeds: the longest way between two stations was 94% of a tank. A whole trip burns about 7 tanks more than the one it
starts with, near $880, so a party has to sell to get there.

Fuel burns per stud driven and never inside a city's limits, so driving around town is free. Change `CITY_SPACING` and
the promise still holds. Side trips off the main road are what gas cans
are for.

A full tank costs **$120** everywhere (`FULL_TANK_PRICE`, and `ROADSIDE_TANK_PRICE` for the stations between towns).

Under 20% the dashboard warns and beeps. **With an empty tank the van still crawls at 5 mph**, so nobody is stuck.

**Out of fuel on the open road** sets `TripState.Stranded`. The party can:

- pour in a gas can;
- **buy some gas** for $150 (`FUEL_HELP_PRICE`): 20% of the tank (`FUEL_HELP_FRACTION`), brought to where the van stands. The van never moves ahead, so running dry on purpose skips nothing. It may not reach the next pump;
- take a **free tow back to the last city**, for a party with less than $150. It leaves 5% in the tank, and they meet [the kind stranger](#the-kind-stranger);
- use a **Roadside Rescue** (Robux): a full tank and a repair on the spot. See [Store](STORE.md).

**Broke in a city** for 15 seconds, with nothing on the shelves and no paid boxes: the kind stranger comes, at most once every 5 minutes. The money buys goods to sell, not a full tank.
With nothing left after that and an empty tank, it gets
5% gas for free. Nobody can be stuck for good.

### The kind stranger

A cutscene for the whole party. Everybody walks up to somebody with a camera on a stick, who wants to give them $25, hands it to one of
them, and takes a selfie. Then they notice they weren't recording, and do it again with $50. $75 together, because $25 doesn't buy a box of goods.

- It waits until the van stands still with no robbers, police or road event around. After 45 seconds of that the money comes without the scene.
- Players are lined up on open ground near the van and can't move. The whole UI is hidden except the line at the bottom.
- Whatever goes wrong, the party gets all the money, and after 40 seconds at most everybody has their controls back.

The shots, lines, amounts and the look are in `Content.Streamer`. `Systems.Npc.Streamer` runs it, `Client.Npc.StreamerScene` films it, and
the gui is `StarterGui.Scene`. What every cutscene shares is in `Systems.Npc.SceneCast` (who is in it, out of the van, at their marks) and
`Client.Npc.SceneStage` (camera, black bars, text). To see it: `cash -300` in a city, and wait 15 seconds ([Admin commands](ADMIN.md)).

## No shortcuts

The road winds past itself, about 1,900 studs apart, so driving straight across the country would skip a big part of the trip.
A van that gets 700 studs from its own stretch of road (850 beside a town) is put back where it left it. The sign
that points back to the road comes well before that. Numbers: `WRONG_WAY.PUT_BACK` and `PUT_BACK_CITY` in `Content.World`; keep
both under 900. It only counts for the van, not for people on foot or the admins' Lambo.

It is a cutscene: the Dev Enforcement Agency ([Behind the stage](WORLD.md#behind-the-stage)) steps out of its orange door, prunes the van with
everybody in it, and it rolls out of a larger door on the road. The van is locked until the scene is over. After the first time it is shorter.

- Lines and shots: `VanScript`, `VanAgain` and what follows in `Content.DevAgency`.
- `Systems.World.DevAgencyVan` runs it, `Client.Npc.DevAgencyVanScene` films it. To see it: `stray`, then drive a bit.

## The wrong way

Drive back down the road for about 3 seconds or 150 studs and everybody in the van sees **WRONG WAY** with the name of the
town that is behind them. After 5 seconds only a small "Turn around" is left on the yellow sign, until they turn. Going back
again within a minute, to the gas station they just passed for example, only shows the small one. Reversing out of a parking spot and
driving around town don't count. More than 260 studs off the road and still leaving it shows **OFF THE ROAD** and where the road is.

`Systems.World.WrongWay` decides, `Client.UI.Hud.WrongWay` shows it.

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

- **Give it** to a friend in the party, or to somebody at home: the most **Tix**, kept forever, and a letter back. A
  friend in the party is told who gave them what.
- **Keep it**: it becomes a trophy, for fewer Tix.

| Gift | Price | Tix for giving | Tix for keeping |
| --- | --- | --- | --- |
| Handwritten Letter | Free | 10 | 5 |
| Gold Watch | $4,000 | 40 | 20 |
| Dream Car | $8,000 | 90 | 40 |
| Beach House | $14,000 | 170 | 70 |

One choice each, made against the party's whole cash, so nobody spends a friend's share. A free handwritten letter is
always on the table. Once somebody has chosen, the others have 90 s. Then `Packets.Trip.Results` shows what each player
did, with one award each.

### Three endings

Decided when the van reaches the last city, and shown on the receipt. `TripState.Ending` has it.

| Ending | When |
| --- | --- |
| Normal | The party made it |
| FBI | The party made it with 10 fines or more |
| D.E.A. | The party made it with 5 D.E.A. cases or more, whatever the fines |

The FBI ending starts with **a cutscene** at the city line: a roadblock with two cars, a helicopter and five agents in sunglasses. The party
stands before the van with their hands up, hears what they did, gets a mugshot each with a charge, and the bars come down. Then
everybody is free in front of the van, and the gift desk works as always.

- It takes about 25 seconds, and about 3 more for each extra player. The road is empty meanwhile.
- The lines, charges, agents and places are in `Content.FbiEnding`. `Systems.Npc.FbiScene` runs it, `Client.Npc.FbiEndingScene` films it.
- The car, helicopter, height chart, name sign and bars are stand-ins in `Assets.FbiEnding`. Replace them there.
- To see it: the admin command `fbi`, anywhere on the road ([Admin commands](ADMIN.md)).

**A D.E.A. case** is one visit of the Dev Enforcement Agency: a group caught behind the stage of the dev stream, or the van put back on the
road. The party shares the count (`TripState.AgencyCases`), and it is on the receipt. It starts at 0 on every trip.

The D.E.A. ending starts at the city line too. The agents step out of their door, the chief says the party has been a real headache, and everybody
is pruned. It goes on in the headquarters, in another dimension. Everybody stays there and picks a gift at the **Lost and Found**.

- With 10 fines as well, the FBI's roadblock comes first, and the agency prunes the FBI with its cars and helicopter.
- It takes about 30 seconds, and about 20 more with the FBI.
- Whoever joins late or dies is in the town, and uses the gift desk there.
- The lines, places, air and agents are in `Content.AgencyEnding`; the FBI's part is `CutShort` in `Content.FbiEnding`. The limits are
  `AGENCY_CASES` and `FBI_FINES` in `Content.Endings`.
- `Systems.Npc.AgencyEnding` runs it, `Client.Npc.AgencyEndingScene` films it, `Systems.Trip.AgencyCases` counts.
- The headquarters is the model `ReplicatedStorage.Assets.DevAgency.Headquarters`. Change anything in it, but keep the parts `Root` and
  `GiftDesk`, the folder `Flyers` and the tag `AgencyHQ`. The agents' places are measured from `Root`.
- To see it: `dea` or `dea true`. For the real one: `cases 5`, `town 5`, and drive in.

Each can give a Roblox badge to everybody there: put its id in `Content.Endings`. With `0` there is no badge.

## How to verify

1. Play in Studio with `ScribeNoSave = true`.
2. From the server command bar, set `ReplicatedStorage.TripState` attributes `Phase = "Arrived"` and `Cash = 5000`.
3. A gift that costs more than the cash is refused, the first valid one is accepted, a second one is refused.
