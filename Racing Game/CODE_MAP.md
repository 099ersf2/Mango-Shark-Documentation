# Code map

| Where | Modules |
| --- | --- |
| `Content.Vehicles` | `Cars`, `Engines`, `Mods` (slots and parts), `Tuning` (numbers, stats, rating), `Sounds` (finds the Sound objects in `Assets.Sounds.Cars`), `TrackMap` (the map's roads) |
| `Shared.Vehicles` | `VehicleSim` (physics), `VehicleData` (saved fields), `SeatTiming`, `GarageBays`, `Circuits` (tracks, racing line, corner speeds) |
| `Shared.Packets.Vehicles` | Control, Exit, Recover, Mod, Lap, Race, RaceNews, Notice, Event |
| `Shared.UnreliablePackets.Vehicles` | CarState, about 12 times a second |
| `Shared.PlayerSettings.Vehicles` | The driving settings |
| `Systems.Vehicles` | `VehicleService` (cars, seats, parts, checks), `CarAssembler`, `EngineFactory`, `PartPictures`, `CarBreakage`, `LapTimes` (checks and saves laps), `Races` (racing a friend) |
| `Client.Vehicles` | `CarClient` (state of every car), `DriveInput`, `Driver`, `CarVisuals`, `CarPose`, `VehicleCamera`, `VehicleAudio`, `CarHaptics`, `CarKit` (UI pieces), `DriveHud`, `RacingLine`, `LapTimer`, `RaceScreen`, `Coach`, `GarageMenu` |
| `ServerStorage.CarTools` | `CarBuilder`, `Shapes`, `WheelBuilder`, `TrackBuilder`, `GarageBuilder`, `PorscheSetup`, `RidgebackSetup`, `MustangSetup` (imported cars) |
| `ServerStorage.Vehicles` | The built cars and wheels |

Tags: `CarSpawn` (where cars appear), `GarageBay` (where the garage works). Saves use the store name `DrivingGameData`.
