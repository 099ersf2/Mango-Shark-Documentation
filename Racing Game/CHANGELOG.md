# Changelog

Every change, newest first.

## 2027-01-02, a driving coach, driving fixed

- **The coach** studies each lap and shows which turns cost time and why ([Driving coach](COACH.md)).
- **Driving works again.** The nitrous update had stopped the controls from turning on.
- Checked in Studio: planned mistakes on every circuit with three cars (278 of 295 named correctly, before the last small fixes), two
  pretend laps through the real screen, and that the game starts without errors. Not driven in a playtest.

## 2027-01-01, nitrous works

- **Hold Left Shift for nitrous** in a car with a kit ([Driving](DRIVING.md)). Before, the bottles were only for looks.
- It has a bar on the driving screen, blue flames, a hiss and a wider view.
- Checked in Edit mode: speed, time and top speed for the three kits. The button, bar, flames and sound were not seen in a playtest.

## 2027-01-01, no more flipping, music, gear sounds

- **Cars stay on their wheels** after hitting a guardrail at speed ([Driving](DRIVING.md)).
- **Music** plays from `Assets.Music` ([Sounds](SOUNDS.md)).
- **Gear shift and clutch** are separate sounds, and automatics never play the clutch.
- Checked in Edit mode: the driving code step by step with three cars, and that every recording loads. Not checked in a playtest.

## 2027-01-01, racing a friend, steering and camera

- **Race a friend** on any circuit ([Racing a friend](RACES.md)).
- **Arrows show in first person**, and on the raised part of the test circuit, where they were under the road.
- **Steering** starts and stops gently, stability control no longer jolts, and automatic gear changes keep pulling.
- **Camera**: follows smoothly, tilts and shakes less, and widens less at speed.
- Checked in Studio: steering, both cameras, and a race with one driver from the lights to the result. The invite, two real drivers, the
  gap between them and the phone layout were not tried.

## 2027-01-01, racing line and lap times

- **Colored arrows** show the fastest way round every circuit and when to brake, worked out for the car you drive.
- **A lap clock** compares you with your best lap as you go, and saves the best on each circuit ([Racing line and lap times](LAPS.md)).
- The test circuit has a painted start line.
- Checked in Studio with a robot driver: full laps on the test circuit and Hill Climb, saving, going off the road and the wrong way. The
  new Sound objects gave no errors in those drives, but nobody listened to them.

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
