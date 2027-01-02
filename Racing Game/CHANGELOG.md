# Changelog

Every change, newest first.

## 2027-01-01, the Mustang

- **A third car**, modelled in Blender, with its own engine, wheels, trunk and optional spoiler. Its logos are separate parts
  ([Adding content](ADDING_CONTENT.md#a-car)).
- **Spoilers can be models** ([A spoiler](ADDING_CONTENT.md#a-spoiler)).
- Checked in a Studio playtest: getting in, driving and the live gauges. The ride height was lowered afterwards and not driven again.

## Sounds without code

- **Every car and menu sound** is now a Sound object in `ReplicatedStorage.Assets.Sounds` ([Sounds](SOUNDS.md)). Ids, volumes and speeds
  are the same as before. Checked without playing; not heard in a playtest yet.

## 2027-01-01, broadcast driving screen and the Ridgeback

- **Driving screen redrawn** in the approved broadcast look, with a map ([UI](UI.md#screens)). Checked in a Studio playtest on desktop
  and at phone size.
- **The Ridgeback**, an original muscle coupe, is modelled ([Adding content](ADDING_CONTENT.md#a-car)). Its setup tool passed a dry run
  with stand-in blocks; the real model is not imported or driven yet.

## 2027-01-01, new driving and garage screens

- **New look** for the driving screen and the garage menu, for desktop and phone ([UI](UI.md)).
- **Class rating and power curve** in the garage ([Class rating](GARAGE.md#class-rating)).
- **Pictures of the real parts** for engines, turbos and wheels ([Part pictures](GARAGE.md#part-pictures)).
- **Switching the gearbox** no longer opens a box in the middle of the screen.
- **Less sliding:** traction control eases the power in a slide. A full-gas turn at 60 mph slides about 3 degrees.
- Checked in Studio playtests: driving, manual shifting, comparing and fitting an engine, and the phone layout.

## First version

- A sports coupe with six engines and every part slot, a test track, a tuning garage, automatic, manual and clutch gearboxes,
  five cameras, seats with get-in animations, lights, signals, sounds and vibration.
