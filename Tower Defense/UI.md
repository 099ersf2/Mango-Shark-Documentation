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

## The pictures are SVG

The sources are in the owner's `Tower Defense/Images/astral-rift-svg/` folder. Roblox can't show SVG files, so
`build.py` writes each SVG and renders it to `png/`, which is what gets uploaded. To change one, edit `build.py`, run
`python build.py <name>`, upload the PNG and put its id on the image.

- Roblox shrinks pictures wider than 1024 px, so measure a `SliceCenter` on the shrunk size.
- A new tower needs a card scene: add a function and a line to the list of universes in `build.py`.

Older versions are in `ServerStorage.AstralRiftFirstUI` and `ServerStorage.OldTowerDefenseUI`. Delete them once this one
is approved.
