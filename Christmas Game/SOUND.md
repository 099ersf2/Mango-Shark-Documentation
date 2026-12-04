# Sound

Every sound in the tree lot, and what plays it.

!!! info "Status"

    Current. Sound ids are free Creator Store audio (2026-11-30). **Not verified** by ear in every case.

## At a glance

| Concern | Details |
| --- | --- |
| Sounds | `ReplicatedStorage.Assets.TreeLot.Sounds`: one `Sound` per name, with its volume and pitch |
| Client | `Client.TreeLot.Sfx`: `Sfx.Play(name)`, `Sfx.PlayAt(name, at)` |
| Server | `LotService.Sound(lot, name, at?)` → `Packets.Lot.Sound` to everyone on the lot |
| Volume | Plays through the template's `UI` or `Effects` sound group when present, so the Settings sliders apply |

## The sounds

| Name | When |
| --- | --- |
| `Click` | Any button in the lot screens, Settings and menus |
| `Open` / `Close` | A menu opens / closes |
| `Tab` | Page flip |
| `Good` / `Error` / `Info` | Toasts by kind; a red placement |
| `Coin` | Cash goes up |
| `Register` | A checkout (at the register); a turkey sold |
| `Order` | An order placed |
| `TruckHorn` | The truck turning in |
| `Unload` / `Place` / `Load` | Bundles landing; a tree or decor placed; a tree on a car roof |
| `Pickup` | Starting to carry something |
| `Rotate` | Turning the placement ghost |
| `CarDoor` | A customer getting out of or into their car |
| `Crate` | Unpacking a decor crate |
| `Gobble` | Turkeys |
| `Bells` | A new day |
| `Quest` / `Reward` | A quest complete; a quest, bonus or daily reward claimed; a rich tip |
| `Upgrade` | Land, parking, HQ, extras, hiring, staff upgrades, a lot changing size |
| `Offer` | A new turkey offer |
| `StarUp` / `StarDown` | The rating crosses a whole star |
| `Whoosh` | Spare |

The same sound never plays twice within 0.06 s. 3D sounds are heard from 12 to 140 studs.

## HQ Radio

The radio in the HQ (a prompt with the `TreeLotRadio` attribute) opens **HQ Radio** (`Client.Core.Music`): a now
playing card (gold disc, NOW PLAYING / PAUSED, the song name on up to two lines, a progress bar, back / play-pause /
next and a volume slider) and the playlist (the playing song green). The playlist loops; only you hear it.

## Examples

**Runs on:** server.

```lua
LotService.Sound(lot, "Register", register.Part.Position) -- 3D, at the register
LotService.Sound(lot, "Reward")                           -- no place
```

**Runs on:** client.

```lua
local Sfx = require(game.ReplicatedStorage.Modules.Client.TreeLot.Sfx)
Sfx.Play("Good")
```

## Adding a sound

Add a `Sound` named for it under `Assets.TreeLot.Sounds` (set `SoundId`, `Volume`, `PlaybackSpeed`), then play it by
name. Names in `Sfx`'s `UI_SOUNDS` go through the UI group; the rest through Effects.
