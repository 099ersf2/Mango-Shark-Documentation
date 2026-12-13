# Performance

| Area | Notes |
| --- | --- |
| Snapshots | Sent only for lots that changed, at most every 0.25 s, to that lot's players only |
| Ticks | Each lot's `Tick` hooks run once a second |
| Customers | One thread per customer; they wait with `task.wait` loops of 0.25–0.5 s |
| Vehicles | Each driving vehicle updates once per Heartbeat. Up to 6 traffic cars plus customers' cars and trucks |
| Plot rules | `ShowWhen` / `HideWhen` are applied only when a lot loads or buys something, not every frame |
| Billboards | World billboards have `MaxDistance` limits; customer cards live in PlayerGui and are only enabled when hovered or selected |
| DataStore | Saves every 60 s per lot plus a debounced save after orders; the plot picker reads each lot's summary once per open |
| Client polling | The daily reward is fetched once a minute while on a lot |
| Streaming | `StreamingTargetRadius` is 400 (was 1024), so plots two road pieces away stream out instead of always rendering. The plot picker and the Treesmas tile ask the server to stream around what they show |
| Weather | `Client.TreeLot.Weather` moves `Lighting.ClockTime` only in steps of 0.1 s while it is more than 0.02 h from its goal, then snaps. Every ClockTime write redoes the sky and shadow lighting |
| Analytics | `Systems.TreeLot.Analytics` sends frequent cash sources and counters every 2 minutes (`FLUSH_SECONDS`), and at most 40 + 5 per player events a minute (`BUDGET_BASE`, `BUDGET_PER_PLAYER`). A busy co-op lot sent about 7 events a minute before this |

Measured on a running co-op lot in a Studio playtest (2026-12-12): before, about 50 fps client with 17.5 ms render CPU and a
50 Hz server with frequent 25–38 ms spikes; after, 60 fps with 11.9 ms render CPU, and a 60 Hz server with no spikes. The Tag
Editor Studio plugin was the largest script cost in Studio playtests; it doesn't run for players.

## Choppy camera in Studio (2026-12-13)

A Studio playtest on a lot, walking with real keyboard input, recorded every frame: 1,640 frames on the normal camera,
no character jumps, no camera snaps, no streaming pauses. About one frame a second takes 19–30 ms (a dropped frame),
but on those frames rendering is ~7 ms, scripts ~0.5 ms and physics ~0.7 ms, so the time goes outside the game.

The client script profile (10 s) put the **Tag Editor** Studio plugin (`cloud_948084095`) at about three times all the
game's code and Roblox's camera together. It redraws its tooltip every time a CollectionService tag changes, and the
game tags customers, cars and staff all the time. Players don't run plugins, so this is Studio only: turn Tag Editor
off (Plugins > Manage Plugins; Studio's Properties window edits tags now) and compare with the Roblox player.

Checked and fine: the camera and controls are Roblox's stock `PlayerModule`; the `Freecam` in PlayerGui is Roblox's
own FreeCameraIAS for developers; no game code sets the camera's CFrame, field of view, mouse behaviour or
sensitivity outside the Treesmas window and its cutscene.

### With Tag Editor off: the camera snapping

With the plugin off, the biggest client cost left was Roblox's Poppercam (`StarterPlayer.PlayerModule ... ZoomController.Popper`),
the default `DevCameraOcclusionMode` (Zoom). Walking through the lot, the camera slammed from 12.5 studs to 0.7 studs
(inside the character) whenever a wall of the HQ house (`TreeLot.HouseFree`) came between it and the player, then
crawled back out: 13 zoom pops on one walk. Invisicam (parts in the way fade instead) took that walk to 0 zoom pops, but it was turned off again on request:
`DevCameraOcclusionMode` is back to **Zoom**, Roblox's default.

## Trees

Checked 2026-12-13. Every tree comes from `Shared.TreeLot.Models`: one prepared copy per kind, cloned, all parts
anchored with collisions and touch off. Identical parts render instanced, so they are cheap: 100 extra trees
(5,900 parts) in view added about 0.4 ms of render CPU and 1 ms of GPU. Their shadows are most of that GPU time
(turning them off saved about 3 ms of GPU) but that changes the look, so they stay on. `CanQuery` stays on because
decor placement (`DecorFit`) checks for trees with a box query. The 26 border pines per plot are the same models.
