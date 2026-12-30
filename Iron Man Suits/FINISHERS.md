# Finishers

The one big move of every hero. Each has a scene of its own for whoever does it, and everybody else sees it happen.

!!! info "Status"

    Current. Last verified: 2026-12-28 in Studio, one player on keyboard, against robots and a hero bot.

## At a glance

| Concern | Details |
| --- | --- |
| Server | `Systems.Combat.Finisher`; the power suit's is in `Systems.Suit.PowerSuit` |
| Client | `Client.Combat.Finishers`, `Client.Suit.SuitBodyCam`, `Client.Combat.SceneStage` |
| Tuning | `Content.Finishers`; `Content.PowerSuit.BODYCAM` |
| Input | Action `Finisher` in each hero's context; `BodyCam` for the suit |

## The moves

| Hero | Name | Seconds | What happens |
| --- | --- | --- | --- |
| Power suit | Bonk | 9.4 | It asks for its body camera to be turned off. The screen goes black, there is a lot of noise, and then everybody rains from the sky |
| Titan | EARTHBREAKER | 5 | Up into the sky, and the ground breaks where it comes down |
| Weaver | PUPPET SHOW | 4.6 | Everybody is wrapped up, hung over the street and pulled down |
| Size Shift | SMALL STEP, BIG STEP | 5 | Tiny and through everybody, then a giant boot |
| Dread | LAST LIGHT | 5.2 | They hang around a green sun until it goes out |
| Thor | THE SKY FALLS | 5 | The whole storm goes through the hammer into the ground |
| Onyx | NIGHT HUNT | 4.8 | It gets dark, and something is between them |

## How it works

For every hero but the power suit, whose finisher has its own code and numbers:

- 35 seconds between two. (The power suit: 18.)
- They have to be within 60 studs of the ground. Size Shift has to be at normal size.
- Nothing can hurt them during the scene: the server adds an invisible `ForceField` for `Seconds`.
- Each entry in `Hits` is a blow all around them, `At` seconds after the start, up to 16 targets.
- `Lift` holds everybody near in the air from `Take` to `Drop`. Bodies taller than 18 studs aren't lifted.
- If they die or turn back, the rest of the blows don't come.

## Scenes

`SceneStage` gives a scene the camera and black bars and takes everything else off the screen. A scene must stop as soon
as `running()` is false, and `Tidy` must take away all it made.

**Runs on:** client.

```lua
local SceneStage = require("@Client/Combat/SceneStage")

SceneStage.Register("Streamer", {
	Play = function(data, running)
		-- move the camera with SceneStage.Shoot, and stop when running() is false
	end,
	Tidy = function()
		-- take away everything Play made
	end,
})
SceneStage.Run("Streamer", {})
```

## Verify changes

- Do it next to three robots, and check the damage of every blow.
- Do it with nobody near, over a roof edge, and too high up (it refuses).
- After the scene the camera, the HUD and walking are back.
