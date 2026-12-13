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
