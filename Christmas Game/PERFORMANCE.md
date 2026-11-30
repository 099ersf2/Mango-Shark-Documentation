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
