# Van

Driving, riding, fuel, damage and upgrades.

## At a glance

| | |
| --- | --- |
| Server | `Systems.Van.VanService` is the one to call. `VanDrive`, `Riders`, `VanFuel`, `Pumps`, `VanShop` do the work |
| Client | `Client.Van.VanDriver` (physics), `View` (camera), `FuelCap` (what you see of filling up), `VanVisuals`, `VanAudio` |
| Tuning | `Content.Vans` |
| The model | `Shared.Van.VanModel`, [Building structures and the van](STRUCTURES.md#build-the-van) |

## How it drives

The van is one rigid body held up by four springs, one ray per wheel. `Shared.Van.VanPhysics` works out one force and one
torque each frame. The **driver's own device** runs it, so it answers at once, and the server checks speed, jumps and
fuel. A parked van is anchored.

Measured on the small van: 0 to 60 in 4.1 s, 85 studs/s at most, 83 studs to stop from top speed, a turning radius of 23.

## Riding

Four seats, and room to stand in the back. When the van moves, people standing are fixed where they stand: they can look
around, but not slide. They move freely again when it stops.

### Getting out

| The van | `E` in a seat |
| --- | --- |
| Slower than 10 studs/s (`Vans.Server.LEAVE_SPEED`) | You stand beside it, on your side |
| Faster | You stand in the back, and move freely once it stops |

The player's own device does the step out (`Packets.Van.StepOut`), because it decides where its character is. The server
checks that it happened. Nobody is ever held in the cab, where there is no room to stand.

`V` switches between first and third person. The look options are attributes that `Client.UI.Kit.Settings` writes.

Whoever drives has both hands on the wheel (`Client.Items.Arms`), and the dash has dials for gas and speed.

## Finding your way around it

Words on the van say what each part is for: **DRIVER** and **RIDERS** on the cab doors, **GAS** over the fuel cap, an **OPEN / CLOSED**
sign over the back. Handles and shelf edges are yellow. A trip starts behind the van with its back doors open.
They are the `Labels` folder in each test van; build them into the real one. The sign is a part named `ShopSign`, anywhere
in the model, with a SurfaceGui and a TextLabel. The game colors it and writes the word.

## Fuel, damage and doors

- [The fuel promise](TRIP.md#the-fuel-promise) covers the tank. A full one costs $60 in the first city and more in each later one.
  A gas can is 20% of a tank.
- A crash costs health. Under half health the van gets slower, but it never stops for good. Spare Parts fix 35%; a car
  shop fixes everything for up to $80.
- A flipped van can be turned over by hand, and turns itself after a while. **Unstick** in the menu puts it back on the
  road.
- Closed back doors slow robbers. Customers come when the [shop is open](CUSTOMERS.md#opening-the-shop).

## Filling up

1. Park with the gas cap near a pump. The hose reaches 26 studs.
2. Drag the nozzle off the pump, like any other item. The litres in the tank show over the gas cap.
3. Close to the cap, hold `E`. An empty tank takes 12 s, and the party pays about once a second for what went in.
4. Let go of the nozzle, or walk too far, and it is back on the pump.

With a gas can, hold the can and then `E` at the cap. The prompt only shows to somebody holding a nozzle or a can they
paid for, and never on a full tank. One person fills at a time.

| To change | Where |
| --- | --- |
| Speed, hose length, reach | `Content.Vans`, `Fuel` |
| Price, litres in a full tank | `Content.Trip` |
| The nozzle's look | A Model named `GasNozzle` in `ReplicatedStorage.Assets.Items`, its spout along +Z |
| The pump | [Your own pump](STRUCTURES.md#your-own-pump) |

## Upgrades

Sold at the `UpgradeDesk` with the van on the lift.

| Upgrade | Price | From city | Gives |
| --- | --- | --- | --- |
| Bright Headlights | $120 | 1 | Longer light at night |
| Cold Shelf | $250 | 1 | Ice cream doesn't melt |
| Strong Doors | $350 | 3 | 12 s to break in, not 4 |
| Extra Shelves | $400 | 2 | One more row on both sides |
| Tuned Engine | $700 | 4 | 100 studs/s |
| Medium Van | $1,600 | 6 | A longer back, more shelves |
| Big Engine | $2,000 | 8 | 115 studs/s |
| Large Van | $3,800 | 10 | The most shelves |

An upgrade rebuilds the van in place. Stock, loose boxes and seated people stay.

## How to verify

1. Set `TripSeed`, press Play and drive one leg at full speed from a full tank. You cross the next city limit with just
   over 5% left (measured: 5.3%).
2. Get out while the van still rolls: you stand beside it at once, and it parks within a second of stopping.
3. Let the tank run dry: the Out of gas menu opens and a tow leaves you inside the next city.

## Limits

- Filling up is not tested on a phone or with a controller.
- Not tested with a second player. Getting out was tested with 120 ms of lag set in Studio; the rest was not.
- The Van and HeldItem collision groups still collide. If a held box ever shakes the van, start there.
