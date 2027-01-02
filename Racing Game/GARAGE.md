# Garage and parts

Park in the part tagged `GarageBay` and press Garage. `Client.Vehicles.GarageMenu` lists what is in `Content.Vehicles.Mods`, so new
slots and parts show up by themselves. The server checks every part, and saves it in `Vehicles.Builds.<Car>.<Slot>`.

Parts have prices, but everything is free for now and no price is shown.

## Comparing and fitting

- **Mouse and gamepad:** pointing at a part compares it, pressing fits it.
- **Touch:** if a part changes how the car drives, the first tap compares and the second (FIT) fits. Looks fit on the first tap.
- Green is better, red is worse. Style and Body show no numbers, except a spoiler.

## Class rating

`Tuning.Rating(stats)` returns a letter and a score from 100 to 999.

| Counts | Share | Nothing at | Full at |
| --- | --- | --- | --- |
| Power per ton (hp) | 35% | 100 | 650 |
| Top speed (mph) | 20% | 120 | 250 |
| Grip | 20% | 0.95 | 1.45 |
| Launch | 15% | 6 | 16 |
| Brakes | 10% | 1.1 | 1.75 |

D from 0, C from 300, B from 400, A from 520, S from 650, X from 800. The coupe is B 420 with its V8 and A 543 with the V10.

## Power curve

`Tuning.PowerAt(spec, rpm)` is the horsepower at full throttle, with the turbo filling over 1200 rpm from where it wakes up.

## Part pictures

`Systems.Vehicles.PartPictures` builds small still models of every engine, turbo and wheel into
`ReplicatedStorage.PartPictures.<slot>.<item>` when the server starts. A slot with a folder there gets pictures; other slots show a
number or a color from `FIGURES` in `GarageMenu`, or just the name.
