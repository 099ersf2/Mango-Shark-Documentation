# Sounds

Every sound is a normal Sound object in `ReplicatedStorage.Assets.Sounds`. Change them in Studio, without code.

## Change a sound

1. Stop the playtest, and open `ReplicatedStorage > Assets > Sounds` in the Explorer.
2. Click a sound. Its `About` attribute says when it plays.
3. In Properties, paste a new `SoundId`. Change `Volume` and `PlaybackSpeed` (higher is faster and higher pitched) if needed.

Keep the names: the game finds sounds by name. The folders are only for sorting.

| Folder | Sounds |
| --- | --- |
| `Cars.Engine` | Engine, Growl, Bass, Spool, Start, Stall, BlowOff, Pop, Nitrous |
| `Cars.Driving` | Road, Skid, Wind, Land |
| `Cars.Gears` | Shift, Clutch, ShiftBark, Grind |
| `Cars.Doors` | DoorOpen, DoorShut, LidOpen, LidShut |
| `Cars.Crashes` | Crash, CrashMetal, CrashDeep, Scrape |
| `Cars.Switches` | Horn, Tick, Tock, Switch |
| `Menus` | MenuOpen, MenuClose, Confirm, ConfirmEnd, Error, Countdown, Notify, NotifyEnd, ButtonHover, ButtonClick |

## Music

`Client.Core.Music` plays every Sound in `ReplicatedStorage.Assets.Music`, in a random order, one after another. Add or delete songs
there; each song's `Volume` is how loud it is. Players have a Music slider in Settings.

## Good to know

- **Gears:** an automatic plays only Shift, for each gear and for P, R, N and D. A manual also plays Clutch, with ShiftBark on the gas.

- **The engine is three sounds at once:** Engine, Growl and Bass. To hear only a new one, set the other two to Volume 0. Use a
  steady recording that loops well: the game raises its pitch with the revs.
- **Trimmed sounds:** some recordings play only a few seconds (`PlaybackRegion`). A sound that gets a new `SoundId` plays whole. To
  trim it, change `PlaybackRegion` and leave `PlaybackRegionsEnabled` on.
- **Permission:** the game can only play sounds that are free to use, or that its owner uploaded or was given access to.

`Content.Vehicles.Sounds` finds the car sounds and `Client.Vehicles.VehicleAudio` plays them. Menu sounds go through
`Content.Effects.Registry`.
