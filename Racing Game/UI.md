# UI

## The look

Approved 2027-01-01, after studying F1 and Forza. The colors and fonts are `CarKit.Look`.

- **Graphite glass** panels with nearly square corners, not near-black.
- **White** is what is picked. **One blue accent** marks the open tab. **Green** is better or on, **red** is worse.
- **Builder Extended** for the car's name, gear, speed and big numbers; **Builder Sans** for everything else.
- **White key caps** show the keys of the device in use.
- **Real parts** as pictures and **real numbers** in the curve and bars.
- The middle stays clear for the car. Nothing pops up there while driving: switching the gearbox shows a small word by the dial.

Rejected: the first HUD and garage menu (a thin arc and plain lists), and a garage menu with labels pointing at the car's parts.

## Screens

- **Driving** (`DriveHud`): rev lights around a big gear and the speed, with thin brake and gas bars. Bottom right, or top right
  on touch. Key hints bottom left; "More" opens the rest.
- **Garage** (`GarageMenu`): name, tabs and rating on top, slots left, parts along the bottom, comparison right, keys at the foot.

## Sizes

`CarKit.Screen` scales each screen. Sizes are written for a window 820 tall, or 390 tall on a phone: the garage has a table for
each (`BIG`, `PHONE`). Text is at least 12 px and buttons 44 px on a phone. Screens reach up beside Roblox's top bar, so start
below `CarKit.TopBar()`.
