# UI

A roadside shop: green highway signs for the way, blue signs for services, yellow stickers for money, paper for menus.

## At a glance

| | |
| --- | --- |
| Screens | Built in `StarterGui`. Pieces to copy are in `Templates` and `MenuTemplates` |
| Code | `Client.UI.Kit`, `Client.UI.Hud`, `Client.UI.Menus` |
| Look | `Content.Style` (colors, text sizes, motion), `Content.Icons` (drawn from shapes, nothing to upload) |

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
`ObjectText`. On touch the pill is the button.

## Settings

`Kit.Settings.Options` lists them. Each is an attribute on the player (`SettingFieldOfView`). `Client.Core.SavedSettings`
and `Systems.Trip.SettingsSave` save them. A new option needs a row in `Options` and its range in `SettingsSave`.

## Limits

- Upright phones aren't designed for. Set `StarterGui.ScreenOrientation` to `LandscapeSensor`.
- Not tested on real devices.
