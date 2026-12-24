# UI

White text with a dark outline straight on the game, and few boxes. Green is money and what to do next, yellow is a price
not paid yet, red is trouble. Menus are light panels with a dark head.

## At a glance

| | |
| --- | --- |
| Screens | Built in `StarterGui`. Pieces to copy are in `Templates` and `MenuTemplates` |
| Code | `Client.UI.Kit`, `Client.UI.Hud`, `Client.UI.Menus` |
| Look | `Content.Style` (colors, text sizes, motion), `Content.Icons` (drawn from shapes, nothing to upload) |

## The HUD

| Where | What | Module |
| --- | --- | --- |
| Top | Progress along the road, and under it **what to do next** | `TripStrip`, `Guide` |
| Top left | The party's money and what this town pays extra for | `Cash`, `TripStrip` |
| Under the money | Reputation in stars, open or closed, and how good the spot is | `ShopStatus` |
| Under the money, while wanted | The fine, and the key that pays it | `FineTag` |
| Beside the trip bar | Siren while the police are called, coming (with the distance) or here | `PoliceAlert` |
| Over the road | Near misses and their combo | `NearMiss` |
| Top right | Customers' orders | `Orders` |
| In the world | A green diamond on the place the next step is about | `Guide` |
| Middle | What you point at: name, detail and the main action | `Crosshair` |
| Bottom left | Every other key that works right now | `Keys` |
| Right | The receipt after paying | `Purchases` |
| Bottom | Pockets that hold something. In a seat: speed, van and gas | `Hotbar`, `Dashboard` |

A driver in first person reads the dials on the van's own dash, so the bars at the bottom are hidden.

`Guide.STEPS` is an ordered list; the first step that applies is shown. Add one there when a new system gives the party
something to do.

## How it is told things

UI never requires another client system, and none of them requires the UI. They fire signals in
`Client.Core.ClientSignals`; the UI listens. Trip facts come from `Shared.TripState`, the van's from the attributes on its
model.

## Rules

- Drawn for an 844 × 390 phone and scaled up from there (`Kit.Scale`). Buttons are 44 px or more on the smallest phone.
- Every button goes through `Kit.Press`, so it dips, clicks and shows a ring on a gamepad.
- Keys are never written as text: `Kit.Glyph` shows the right one for the player's device.
- **Less movement** in the settings, or the device's own option, stops everything from moving (`Kit.Motion`).
- One menu at a time. World prompts are off while one is open.

## Prompts

Any `ProximityPrompt` with `Style = Enum.ProximityPromptStyle.Custom` is drawn as a pill from its `ActionText` and
`ObjectText`. On touch the pill is the button. With a mouse it is not, so a click near a prompt still
grabs or punches.

## Settings

`Kit.Settings.Options` lists them. Each is an attribute on the player (`SettingFieldOfView`). `Client.Core.SavedSettings`
and `Systems.Trip.SettingsSave` save them. A new option needs a row in `Options` and its range in `SettingsSave`.

## Limits

- Upright phones aren't designed for. Set `StarterGui.ScreenOrientation` to `LandscapeSensor`.
- Not tested on real devices.
