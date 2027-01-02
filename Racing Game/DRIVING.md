# Driving

`Shared.Vehicles.VehicleSim` is the physics of one car: a ray and spring per wheel, engine, clutch and gearbox, and one budget
of grip per tire shared between turning, braking and power. `Content.Vehicles.Tuning` turns a car and its parts into the
numbers it uses; `Tuning.FEEL` changes every car at once.

It runs on the driver's device (`Client.Vehicles.Driver`). The server runs it only to stop a car nobody is driving, then
anchors it.

## Helpers

Steering help, stability control, traction control and ABS are on by default and can be turned off in Settings. Traction
control also eases the power while the car slides sideways.

## Controls

They are in `BUTTONS` and `AXES` in `Client.Vehicles.DriveInput`; key hints on screen come from there.

| Action | Keyboard | Gamepad |
| --- | --- | --- |
| Gas, brake, steer | W, S, A and D | R2, L2, left stick |
| Handbrake, clutch | Space, Left Shift | A, X |
| Nitrous, with a kit (hold) | Left Shift; Left Ctrl with a clutch | X; L3 with a clutch |
| Shift up, down | E, Q | R1, L1 |
| Camera, lights, exit | V, L, F | B, D-pad up, Y |
| Signals, hazards, horn | Z and X, B, H | D-pad left and right, D-pad down, L3 |
| More switches: gearbox, engine, reset | T opens the list; M, I, R | |
| Garage (parked in the bay) | G | Select |
| Race a friend (outside the bay) | J | Select |

Touch has steering (further out turns more), pedals (higher on the gas is more), a drift button, and shift and clutch buttons
with a manual.

## Steering and camera

The wheel follows the keys like a soft spring (`quick` in `steering`, in `VehicleSim`), so it starts and stops turning gently. The chase
view does the same behind the car (`FOLLOW` in `Client.Vehicles.VehicleCamera`; higher is tighter). First person, hood and bumper keep
the horizon calm: bumps move the car, not the view.

Nothing see-through shows behind a windshield, because it is Roblox's Glass material. Anything on the road that must be seen from
inside, like the racing arrows, has to be solid.

## Nitrous

Fit a kit in the garage, then hold the button. It also presses the gas. The bar under the speed shows what is left; the tank fills
while you drive, in 20 seconds. Each kit's `Push` and `Time` are in `Content.Vehicles.Mods`, and `NitrousRefill` and `NitrousTop` in
`Tuning.FEEL`. It pushes the body, not the wheels, so it never spins the tires, and fades out 12% above the car's own top speed.

| Kit | Push | Lasts |
| --- | --- | --- |
| Street | 15 | 3 s |
| Twin | 18 | 6 s |
| Race | 28 | 4.5 s |

## Staying upright

A hit on a guardrail can throw one side of a car up. Past 7 degrees of lean, more than any corner causes, `VehicleSim` pushes it back
level. The `UPRIGHT_` numbers at its top set when and how hard.

## The map

The driving screen draws the road nearest to the car, from the points in `Content.Vehicles.TrackMap`. They are the same points
`CarTools.TrackBuilder` builds from, so change both together.

## Seats

Doors have prompts. `SeatTiming` holds how long getting in takes; `CarPose` moves the character, and `CarVisuals` the doors,
wheel, shifter and engine. Everyone sees the same, because it all comes from attributes on the car (listed in the header of
`Systems.Vehicles.VehicleService`).

## Crashes

`Systems.Vehicles.CarBreakage`: hard hits knock panels off. Standing in a garage bay repairs them.
