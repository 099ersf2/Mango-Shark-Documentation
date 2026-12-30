# Interface: Astral Rift

!!! info "Status"

    Redrawn in SVG and played 2026-12-29 on PC and on a simulated iPhone 16 (hotbar, placing, tower panel). Not tried
    yet: a real phone and a gamepad.

The look is original, inspired by anime game UIs, with a multiverse and cosmic theme. Everything is a **shard**: a slab
with two broken-off corners, a cyan to gold rim, and a nebula, stars and print dots inside. Titles are loud.

## Parts of `ReplicatedFirst.UILoader.TowerDefense`

`UILoader` moves its ScreenGuis (`TowerDefense`, `RiftScreen`) into the player's PlayerGui as the game loads.

| Part | Shows |
| --- | --- |
| `Top` | Wave, base, enemies, a countdown when there is one, and the next wave's boss (nothing for other waves) |
| `Controls` | SKIP, SPEED, AUTO, top right |
| `Announce` | A short line of text under the top bar: bosses in red, a cleared wave's bonus, rift cards. Normal waves start without one |
| `Hotbar.Slots` | One card per tower (template `Assets.UI.Templates.TowerSlot`): the character, the name, the price. Dimmed when you can't buy it. Sized for eight cards |
| `Hotbar.CashChip` | Match cash. On a phone it moves to the top left, under Roblox's buttons |
| `Hotbar.PlaceBar` | Place, turn and cancel while placing |
| `DragPad` | Invisible, over the preview on touch: catches the finger that drags it |
| `TowerPanel` | The selected tower: stats, traits, next level's stats in green, damage dealt, upgrade, sell, target, ability |
| `RiftScreen.RiftVote`, `RiftList` | The rift cards, and the ones taken this match ([Rift cards](RIFTS.md)) |
| `Toast` | Short messages |
| `Results` | Victory or defeat, the top tower, the record, KEEP GOING |

The lobby's shop and inventory are the ScreenGui `Store` ([Shop](SHOP.md)).

## Style

- Colors and fonts come from `Content.Theme` (Rift, Accent, Gold, Success, Danger…).
- A button is a TextButton with empty text, a `Skin` image tinted by `ImageColor3`, and a `Label`.
- Key badges have a `KeyFor` attribute naming an input action. `Client.TowerDefense.KeyHints` writes the right key for
  the device in use and widens the badge for longer words.
- Each tower module has a `Universe` (name, two colors and `Scene`, the picture on its card), a `Tier` (stars), and
  an optional `Portrait` (`Zoom`, `Lift`, `View`) that frames the character. The character is centered on its `Space`
  part, so a long gun doesn't push it to one side.
- `Hotbar`, `Top` and `Controls` fit inside a share of the screen's width and height, whichever is smaller, so a wide
  window doesn't blow them up. The hotbar is 17% of the height on PC. On a phone the open tower panel hides the
  cards, `Controls` and Roblox's joystick and jump button. The cash stays on screen.
- Phones keep to the safe area, clear of the notch and rounded corners, with `Top` and `Controls` placed beside
  Roblox's own buttons. A computer uses the whole window. `Client.TowerDefense.Layout` does both.
- On a phone the hotbar and `PlaceBar` stay between the joystick and the jump button.
- A part with `PhoneSize` and `PhonePosition` attributes uses them on screens under 520 px tall
  (`Client.TowerDefense.Layout`).

## Moving backgrounds

`Client.Core.Backdrop` moves every picture tagged `Living`. The attribute `Living` says how: `Space` (flies through it, with
stars), `Zoom`, `Dots`, `Sheen` (a light crosses it), `Spin`, `Pulse`, `Spike`,
`Drift` (the picture itself slowly moves, sharp), `Shine` (a light and glints on a shard icon) or `Text` (a light through a number). Give a new menu's background the tag and
`Space`. Nothing runs while the picture is hidden.

A wide button needs the attribute `HoverScale` (about 1.01 to 1.02), or it grows over its neighbor when hovered.

## The travel screen

Going to a match or back flies through a multiverse tunnel: nebulas, star streaks, planets and galaxies, a sky that changes
color at every new universe, and the neon infinity symbol with two lights racing around it.

- The pictures and words are in `UILoader.TravelScreen.Cover`. `ReplicatedFirst.TravelTunnel` moves them; speeds, sizes and colors
  are constants at its top. Reduced Motion slows it down and removes the flashes.
- `Client.Lobby.TravelScreen` shows it before the trip. `ReplicatedFirst.LoadingScreen` keeps flying in the match server
  until the match is loaded (`TravelTunnel.Arrive`). Coming back to the lobby shows the normal loading screen.
- The art is painted by `Tower Defense/Images/travel-tunnel/build.py` in the owner's folder.
- Roblox text stops at 100 px, so the map's name is scaled with `UIScale`.

Checked in Studio on PC and at phone size. A real teleport doesn't work in Studio, so that is not tested.

## The match enter screen

About seven seconds at the start of a match, before wave 1:

1. A rift opens in the travel tunnel and grows into the map.
2. The camera flies over the map. Its name lands with the mode, the waves, the bosses and the base's health.
3. A card drops in for each player: their first equipped tower (with its skin), level, name and all their towers.
4. DEFEND! lands and the camera goes to the player. SKIP jumps here.

| | |
| --- | --- |
| Code, with every time and size as a constant on top | `Client.TowerDefense.MatchIntro` |
| Screen | `UILoader.MatchIntro`, templates `Assets.UI.Templates.IntroCard` and `IntroTower`. A card shows the player's own [profile](PROFILE.md) picture, border and effect, moving |
| The flight of a map | its `Intro` in `Content.TowerDefense.Maps` |
| Sound of the big words | effect `TDIntroSlam` |
| Art | `Tower Defense/Images/match-enter/build.py` in the owner's folder |

- It waits for the party and everyone's towers. Somebody who joins with too little of the countdown left doesn't see it.
- The first countdown is 30 seconds instead of 25, because the intro takes some of it.
- **A new map** needs an `Intro`: where the camera starts and ends, where it looks, and `Image`, a square picture from the start with a
  field of view of 117, so it lines up with the real view when the rift is open. Without one the rift is plain light.
- Reduced Motion: no flight, no flashes, no slams.
- To see it in Studio, set the Workspace attribute `TestMatch` to `Kingdom,Campaign`.

Checked in Studio on PC: the whole sequence, SKIP, two modes, 60 fps. Four cards were checked with copies of one card.
Not tried: a real party, a real teleport, a phone, a gamepad.

## The pictures are SVG

The sources are in the owner's `Tower Defense/Images/astral-rift-svg/` folder. Roblox can't show SVG files, so
`build.py` writes each SVG and renders it to `png/`, which is what gets uploaded. To change one, edit `build.py`, run
`python build.py <name>`, upload the PNG and put its id on the image.

- Roblox shrinks pictures wider than 1024 px, so measure a `SliceCenter` on the shrunk size.
- A new tower needs a card scene: add a function and a line to the list of universes in `build.py`.

Older versions are in `ServerStorage.AstralRiftFirstUI` and `ServerStorage.OldTowerDefenseUI`. Delete them once this one
is approved.
