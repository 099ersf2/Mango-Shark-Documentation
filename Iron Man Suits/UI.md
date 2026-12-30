# UI

One style for the whole game: dark panels, thick dark outlines, slanted titles, and one bright color per hero.

!!! info "Status"

    Current. Last verified: 2026-12-28 in Studio on keyboard. Phones and controllers are **not verified**.

## At a glance

| Concern | Details |
| --- | --- |
| Screens | `StarterGui`: `AbilityHud`, `PowersMenu`, `FoesMenu`, `SuitHud`, `SuitMask`, `OnyxMeter`, `MazeHud`, `Crosshair`, `Threat`, and others |
| Pieces that are cloned | `StarterGui.Templates` (`PowerCard`, `FoeCard`, `HealthBar`, …) |
| Code | `Client.UI.*`, `Client.Suit.SuitHud`, `Client.Camera.PhoneSight` |

Screens are saved with `Enabled = false`, so they don't cover the Studio view.

## The ability bar

`Client.UI.AbilityHud` draws health and one tile for each ability. Heroes describe their abilities and never build UI.

| A tile looks | Meaning |
| --- | --- |
| Bright | Ready |
| Dark, filling from below, with a number | Seconds until it is ready |
| White | In use |
| Red cross | What it needs is broken (power suit) |
| Faded | Not now |

**Runs on:** client.

```lua
local AbilityHud = require("@Client/UI/AbilityHud")

AbilityHud.Add("Titan", {
	Title = "TITAN", Color = AbilityHud.COLORS.Titan,
	Shown = function() return on() end,
	Slots = {
		{ Context = "Titan", Action = "Clap", Name = "Thunderclap", Icon = "clap", Size = "Large", Thumb = 4, State = function()
			return { Left = clapAt - os.clock(), Cycle = Content.CLAP.Cycle }
		end },
	},
	Others = { { Context = "Titan", Action = "Revert", Name = "Turn back", Icon = "off" } },
})
AbilityHud.Say("Clap ready in 3") -- a line under the crosshair
```

`AbilityHud.Always` holds rows that are there with every power, such as **Opponent**.

## Touch

- The tiles are the buttons. `Thumb = 1` to `9` places a tile around the jump button; the lowest numbers are closest, so
  the most used abilities get them.
- `Jump = true` puts an ability on the big jump button. `Touch = true` shows it on touch only.
- There is a button to change between first and third person.
- `Client.Camera.PhoneSight` makes a small screen easier to read: the camera is further back, colors are stronger, and
  everybody they can fight has a red outline.

## Menus

`Powers` (M) and `Opponents` (B) register with `Client.Core.Menus`, so only one is open and gameplay input waits. Cards
have number keys, and work with the mouse, a gamepad and touch.

## The kit

| Module | Use it for |
| --- | --- |
| `Kit.Icon` | Pictures drawn from strokes on a 24 × 24 grid: `Icon.Set(frame, "rocket", color)`. New icons are a line of points, not an image |
| `Kit.Glyph` | The right key or button on a keycap, for the device in use: `Glyph.Set(keycap, action)` |
| `Kit.Motion` | Every movement. Follows the reduced motion setting |
| `Kit.Scale` | `Scale.Attach(gui, "Hud")` or `"Menu"`: sized for an 844 × 390 phone and enlarged from there |
| `Kit.Screens` | `Screens.Get("PowersMenu")`, `Screens.Template("PowerCard")` |

## The helmet

The power suit has its own display (`SuitHud`): speed, height, a compass, the suit's pieces and the target. It keeps its
blue look when the rest of the UI changes. The mask shows it, and H lifts the mask.

## Verify changes

- Look at it at 844 × 390, 1280 × 720 and 1920 × 1080, with every hero.
- Switch between keyboard and gamepad: the keycaps change.
