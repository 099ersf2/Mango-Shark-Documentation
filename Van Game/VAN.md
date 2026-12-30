# Van

Driving, riding, fuel, damage and upgrades.

## At a glance

| | |
| --- | --- |
| Server | `Systems.Van.VanService` is the one to call. `VanDrive`, `Riders`, `VanFuel`, `Pumps`, `VanShop`, `VanSwitches` do the work |
| Client | `Client.Van.VanDriver` (physics), `View` (camera), `FuelCap` (what you see of filling up), `Riding` (walking in the back), `VanSwitches` (lids, curtain, lamp), `TurboView` (the turbo's fire), `VanVisuals`, `VanAudio` |
| Tuning | `Content.Vans` |
| The model | `Shared.Van.VanModel`, [Building structures and the van](STRUCTURES.md#build-the-van) |

## How it drives

The van is one rigid body held up by four springs, one ray per wheel. `Shared.Van.VanPhysics` works out one force and one
torque each frame. The **driver's own device** runs it, so it answers at once, and the server checks speed, jumps and
fuel. A parked van is anchored.

Measured on the small van: 0 to 60 in 4.1 s, 85 studs/s at most, 83 studs to stop from top speed. The first and the last are from before the softer suspension.

### Steering

At full lock the small van turns in a circle with a radius of 19 studs, the Large one 40. The faster it goes, the less the wheels turn: at 52
studs/s the small van's radius is 52.

| `Content.Vans` | |
| --- | --- |
| `Handling.MAX_STEER_DEGREES`, `Trailer.SOLID_STEER_DEGREES` | How far the front wheels turn: small van and cars, bigger vans |
| `Trailer.LEAST_TURN` | No vehicle turns tighter than this radius, measured at the rear axle |
| `Handling.SIDE_ACCEL_LIMIT`, `SideAccel` of a tier | How hard a corner may pull at speed. Bigger vans have less |

The cars have a `SideAccel` of their own in `Content.Cars`.

### Hills

Hills slow the van down and speed it up, but with only 30% of the real pull (`HILL_PULL` in `Content.Vans`, `Handling`): Roblox gravity is so
strong that no van would get up a mountain with all of it. A parked van doesn't roll away.

### Suspension

Road surfaces are smooth, so `VanPhysics.Bump` puts small bumps under each wheel, the same on every screen. The body floats over them and
the wheels follow the road. Bumps grow with speed and are bigger on grass, sand and dirt. The van leans in corners, dips when it
brakes and squats when it pulls away.

| `Content.Vans`, `Handling` | |
| --- | --- |
| `REST_COMPRESSION` | More is softer |
| `DAMPING` | Less keeps it bouncing longer |
| `WAVE_HEIGHT`, `RIPPLE_HEIGHT` | The size of the long and short bumps. 0 is a smooth road |
| `LEAN`, `DIVE` | How much it leans in corners, and dips and squats |

In first person the view follows only the slow part of that (`steady` in `Client.Van.View`).

### Sounds

`Client.Van.VanAudio` plays the engine, tires rolling, a rattle off the road, skids, hard bumps and a beep while backing up.
`Client.Audio` has the rest: `Ambience` (birds by day, crickets at night, traffic in cities), `Landings` (things hitting the
ground) and `Cues` (seat belt, low fuel, shop opening, switching the view). One-off sounds are in `Content.Effects.Registry`.

## Riding

Two seats: the driver and one passenger. The Big Van has a third, a bean bag in the back. Everybody else rides in the back, where they can walk and look around while the
van drives. Seats can be taken from the back, also on the move: `Y` (a button on touch) takes the free passenger seat from anywhere
in the back.

- A rider is fixed to the van, and their own device moves them along its floor. Corners, bumps and crashes can't throw
  them out, and nobody can jump out.
- Walls, shelves and the freezer block the way, loose goods don't. The open back doors do too while the van moves.
- When it parks they walk normally again, and a ramp behind the open doors leads out.
- Only the thing they look at can be used, what is right under the crosshair first, and its key stays still under the crosshair instead of shaking with the van.
- In third person the camera stays inside the back. The body fades when a wall pushes the camera into it.

Speeds and margins are in `Content.Vans`, `Ride`. The server (`Systems.Van.Riders`) keeps every rider inside the
`CargoZone`, whatever a device sends.

### Getting out

| The van | `E` in a seat |
| --- | --- |
| Slower than 10 studs/s (`Vans.Server.LEAVE_SPEED`) | You stand beside it, on your side |
| Faster, or from the bean bag | You stand in the back, and move freely once it stops |

The player's own device does the step out (`Packets.Van.StepOut`), because it decides where its character is. The server
checks that it happened. Nobody is ever held in the cab, where there is no room to stand.

`V` switches between first and third person. The look options are attributes that `Client.UI.Kit.Settings` writes.

Nobody can use items in a passenger seat, and the pockets are hidden there (`Shared.Items.BusySeat`). Standing in the back is fine.

Whoever drives has both hands on the wheel (`Client.Items.Arms`) and can't hold anything: what was in the hands is put down in the van.
In first person the eye sits high enough to see the road over the dash, and a small screen there shows speed, gear and gas
(`View` in `Content.Vans`, `Client.Van.DriveFeel`).

## What's in it

| Thing | What it does |
| --- | --- |
| Freezer | Four cold places, up to 24 small items each. Only frozen goods go in. Hold `E` for half a second to open or close it; it also opens by itself when you use a place |
| Curtain, lamp | Open and close, on and off, for everybody. From the passenger seat, `X` moves the curtain |
| Glove box | The passenger opens it with `B`. Something small is in it at the start and again in every city |
| Trophies | A cup appears after towns 1, 3 and 4 |
| Hanging sign | Just inside the back doors. Customers outside read whether the shop is open; the side you see from inside says the opposite, like a real shop sign (`DoorSign`). Stays put when the doors open |
| Exhaust pipes | The Big Van's smoke while somebody drives, more when speeding up |
| Cab doors | Swing when somebody gets in or out |
| Turbo Engines | An [upgrade](#upgrades). The driver presses `F`: up to 35 studs/s faster for 10 s, then 20 s to recharge |

What opens and switches is listed in `Content.Vans`, `Switches`; glove box items in `GloveBoxFinds`; the turbo in `Turbo`.

The turbo is a push of its own (`THRUST`), whatever the pedals do, also from standing still. The foot brake only just wins
against it, the handbrake alone holds the van but doesn't slow it down, and both together stop it. Let go and it shoots off
again. It ends early when the driver gets up, the tank is empty or the van is put somewhere else.

What the turbo looks like is `Client.Van.TurboView`: a flash and a ring of air when it fires, long jets, sparks and burning
tyre tracks while it pushes, and nozzles that glow and smoke until they are cool. People in the van also get a wider, shaking
view and speed lines (`StarterGui.SpeedLines`). The reduced motion setting leaves those out.

## Finding your way around it

On the test vans, words say what each part is for: **DRIVER** and **RIDERS** on the cab doors, **GAS** over the fuel cap. Handles and shelf edges are yellow. A trip starts behind the van with its back doors open.
They are the `Labels` folder in each test van.

## Trailers

**The hinges are switched off.** The Big Van and the Road Train each drive as one solid piece, held up by their front wheels and
the last trailer's. They steer like a long truck: the Road Train needs about 105 studs to turn around, the Big Van about 50.
To bring the hinges back, set `Trailer.HINGED = true` in `Content.Vans`. The rest of this section is how that works.

The Big Van pulls one trailer, the Road Train two. Each hangs on a hinge and moves by itself: it cuts corners, swings out when
the cab whips around, and climbs a hill after the cab. Backing up folds it slowly, up to a limit.

A trailer in a van model is a Model named `Trailer1` or `Trailer2`. How it feels is `Trailer` in `Content.Vans`.

The trailers still belong to the cab's body, and only the hinge turns (`Shared.Van.VanTrailers`). So they can't be torn off, people
and goods ride in them steadily, and only one body goes over the network.

## Pallets

The Road Train's flatbed has two pallets for crates, wheels and other things.

- Throw or drop something on one and it snaps into a neat stack. Or hold it, look at the pallet and press `T`, the welding key:
  a green box shows the place.
- A pallet holds up to 35 small things or 15 large ones (`Pallet` in `Content.Vans`).
- The load stays put while driving. Grab takes a thing off.
- After changing to a van without pallets, the things lie beside it.

`Shared.Van.PalletStack` finds the places, `Systems.Items.PalletService` keeps them. A pallet is a part named `PalletZone1`, `PalletZone2`
and so on: its bottom is the top of the wood.

## Fuel, damage and doors

- [The fuel promise](TRIP.md#the-fuel-promise) covers the tank. The first tank holds 50 litres and costs $120 to fill.
  [Gas cans](#gas-cans) come in five sizes.
- A crash costs health. Under half health the van gets slower, but it never stops for good. Spare Parts fix 35%; a car
  shop fixes everything for up to $80.
- A flipped van can be turned over by hand, and turns itself after a while. **Unstick** in the menu puts it back on the
  road.
- The back doors take a half second hold to open or close (`Doors.HOLD_SECONDS`).
- **The back doors shut by themselves** when the van drives off. Open them on the move and they shut again after 5 seconds.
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

## Gas cans

| Can | Litres | Price in the first town |
| --- | --- | --- |
| Tiny | 5 | $13 |
| Small | 10 | $25 |
| Medium | 15 | $37 |
| Large | 20 | $49 |
| Huge | 25 | $60 |

Stop pouring early and the rest stays in the can. A can that isn't full can't go on a shelf. Cans [can explode](WORLD.md#blowing-things-up).

## Spray paint

Cans are found or bought in stores. Hold one, point at the van and click: the **whole vehicle** takes that color at once, and the can is used up.
Ten colors are sold, three per store. The color stays for the trip, on a bigger van too. No free cans lie in the van; owners of the Paint Pack
get its three special cans in their pockets. Numbers: `Spray` in `Content.Paints`. Parts of a van model that take the color have the
attribute `Paint`; a union also needs `UsePartColor` on.

## Welding things to the outside

Hold a crate or anything else you paid for, stand outside, and point at a side or the roof. A green box shows where it will sit;
`T`, left on a gamepad's D-pad, or the Weld button puts it there. Grab takes it off.

- It turns square to the van and slides to the nearest free place, clear of the fuel cap, the engines and other welded things.
- Up to 12, only behind the cab, and only while the van stands still.
- They weigh nothing and bump into nothing. Boxes keep what is in them, and you can take single items out.
- After an upgrade they go back to their place. If something is there now, they drop beside the van.

Limits are in `Content.Vans`, `Mount`. `Shared.Van.VanMount` finds the place, `Client.Items.Mounting` shows it, and
`CargoService.Mount` checks and does it.

## Upgrades

Sold at the `UpgradeDesk` with the van on the lift. The menu has two tabs, Upgrades and Wheels. Tires, spare parts, gas cans and spray
paint are not in it: they stand on the [car shop's shelves](STRUCTURES.md#markers) and are paid for at its counter.

| Upgrade | Price | From town | Gives |
| --- | --- | --- | --- |
| Bright Headlights | $120 | 1 | Longer light at night |
| Cold Shelf | $250 | 1 | Ice cream doesn't melt. Not sold for the new van: its freezer does this |
| Strong Doors | $350 | 1 | 12 s to break in, not 4 |
| Extra Shelves | $400 | 1 | A second shelf, on the right side |
| Tuned Engine | $700 | 2 | 100 studs/s |
| Turbo Engines | $900 | 2 | Three rockets and a red button |
| 80 L Tank | $350 | 1 | Fewer stops |
| 120 L Tank | $950 | 2 | Skip a gas station. Filling it costs more too |
| Big Van | $2,200 | 3 | 16 shelf places (8 before), 8 more with Extra Shelves, and a third seat |
| Big Engine | $2,000 | 3 | 115 studs/s |
| Road Train | $3,800 | 4 | A second trailer with [pallets](#pallets) |

The Big Van is the tier `Medium` in `Content.Vans`, the Road Train is `Large`. `Hidden` on a tier takes it out of the shop.

### Wheels

| Set | Price | From town | Does |
| --- | --- | --- | --- |
| All-Terrain | $260 | 1 | Smoother off the road |
| Chrome Spinners | $300 | 1 | Only looks |
| Racing Slicks | $420 | 1 | More grip and pull, worse on dirt |
| Monster Wheels | $900 | 2 | Much smoother off the road, and hitting roadside things costs 60% less health |

Sets you own go back on for free. The models are in `ReplicatedStorage.Assets.Wheels`, the numbers in `Wheels` of `Content.Vans`.

An upgrade rebuilds the van in place. Stock, loose boxes and seated people stay.

## Driving on a phone

Left and Right steer, Gas and Brake are the pedals; hold Brake to reverse ([UI](UI.md#touch)). Whoever sits down looks out of
the windscreen, on every device.

## How to verify

1. Set `TripSeed`, press Play and drive one leg at full speed from a full tank. You cross the next city limit with just
   over 5% left (measured: 5.3%).
2. Get out while the van still rolls: you stand beside it at once, and it parks within a second of stopping.
3. Stand in the back while somebody drives, and walk into every wall and the open doors. You stay inside.
4. `van Large` in the [admin bar](ADMIN.md), then drive around a bend: both trailers follow, and what is on the pallets stays there.
5. Let the tank run dry: the Out of gas menu opens. Paying $150 puts 20% in the tank and the van stays where it is.

## Limits

- Filling up is tested with touch in Studio's simulator, not on a real phone or with a controller.
- Buying the Big Van at the desk with real money is not tested. The swap itself is.
- Walking in the back, trailers too, is not tested with a second player, a phone or a controller.
- The back is 5.9 studs high. Very tall avatars can touch the roof.
- Not tested with a second player. Getting out was tested with 120 ms of lag set in Studio; the rest was not.
- The Van and HeldItem collision groups still collide. If a held box ever shakes the van, start there.
