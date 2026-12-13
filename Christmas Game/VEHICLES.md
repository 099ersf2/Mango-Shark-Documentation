# Vehicles and traffic

How customers' cars, the delivery truck and passing traffic drive, park and leave.

!!! info "Status"

    Current. Last verified: 2026-11-30 in Studio: cars drive their lane, curve into a space and finish facing straight
    in (heading within 1° of the space); the truck backs up to the bays; traffic drives both lanes.

## At a glance

| Concern | Details |
| --- | --- |
| Runtime | Server: `Systems.TreeLot.Npc` (`Vehicle`, `PlaceVehicle`, `Drive`), `Systems.TreeLot.Traffic`; paths from `Systems.TreeLot.Plot` |
| Models | `Assets.Models.Car`, `Assets.Models.DelivryTruck` via `Shared.TreeLot.Models.Car()` / `Truck()` |
| Tuning | `Customers.CAR_SPEED`, `TRAFFIC_GAP`, `TRAFFIC_MAX`, `TRAFFIC_SPEED`, `CAR_COLORS`; `Supply` `TRUCK_SPEED` |

## How a vehicle moves

- Every part is welded to an invisible **Root**. Once placed (`Npc.PlaceVehicle`), the Root is moved by a rigid
  `AlignPosition` and `AlignOrientation` (network owner: server). Physics movement is smoothed on players' screens;
  moving an anchored part every frame stutters.
- `Npc.Drive(model, points, speed, reverse?, facing?)` steers toward each point like a car: it turns the nose at up
  to 150° a second, slows for sharp turns, turns on the spot when a point is close and behind it, and eases into
  the last point. With `facing` it straightens up at the end. If it can't get closer for 4 s it is put on the point.
- Vehicles don't collide with anything.

## Traffic rules

The road is every asphalt part in `Workspace.World.Road*`. Traffic keeps right: facing +X the driver's right is +Z,
so the +Z lane runs toward +X and the −Z lane toward −X. Each lot uses the lane on its own side of the road.

## Customers' cars

Each parking space has (from `Plot`):

| Field | Meaning |
| --- | --- |
| `Path` | Where the turn off the road starts, the points of a smooth quarter turn, then the space. Side-lane spaces get a turn off the road first |
| `Park` | The parked CFrame (facing into the space) |
| `Corner` | Where the car backs out to |
| `Leave` | The way out, on with traffic to the end of the road |

Arriving: `Drive({ Path[1] })` at full speed, then the rest at 45% with `facing = Park.LookVector`. Leaving: back out
to `Corner`, then `Leave`.

### Side parking

Front spaces (parking tiers 1-4) open onto the road. Side spaces (tiers 5-9, along the lot's side) are reached down
a driveway: the car turns off the road into the driveway beside the space, drives down it, and turns into the space.
`Plot` measures the driveways from the plot's `Paths` parts (`lot.SideLanes`: every visible part that runs away from
the road, pieces at the same X joined) and each side space uses the one on its open side within 25 studs that reaches
it; with none, a lane a car length out. On every plot (turned ones too) the side spaces use the outer side driveway.
Before 2026-12-13 one lane was picked for all of them, the last part named `UnlockLot4`, which on Lot1 was the cross
driveway at the back, so cars drove through the middle of the lot to reach side spaces.

## The truck

See [Supplier and delivery truck](SUPPLY.md#the-truck): along the lot's lane, up the side lane, back up to the bays,
then on with traffic. It only comes when there is an order.

## Background traffic

`Systems.TreeLot.Traffic` sends a car every `TRAFFIC_GAP` (3–7) seconds down a random lane for the whole road, in a
random paint colour, at most `TRAFFIC_MAX` (6) at once and none while the server is empty. They live in
`Workspace.Traffic`.

## Example

**Runs on:** server.

```lua
local Npc = require(game.ServerScriptService.Modules.Systems.TreeLot.Npc)

local car = Npc.Vehicle("Car", workspace)
Npc.PlaceVehicle(car, Vector3.new(0, 0, 50), Vector3.xAxis)
Npc.Drive(car, { Vector3.new(40, 0, 50), Vector3.new(40, 0, 30) }, 20, false, -Vector3.zAxis)
car:Destroy()
```
