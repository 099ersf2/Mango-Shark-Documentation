# Performance

Measured in Studio on 2026-12-23 with one player and placeholder buildings.

| What | Result |
| --- | --- |
| Driving a whole leg (12,650 studs) | 60 frames/s, longest frame 25 ms, no frame under 30 |
| Instances in the world | About 1,200 to 1,500 on the open road, about 3,200 in a city |
| Building one chunk of road | 1.6 ms on average, 4.1 ms at worst |
| 13 people walking | About 0.015 ms of server time a frame |
| Upgrading to the medium van | 6 ms |

## Keep it that way

- Stay under the part counts in [Building structures](STRUCTURES.md#kinds). `Check` warns about them.
- Shelf goods, loose items and people are drawn by each client, only when near.
- Workspace streaming: 256 studs at least, 1,024 target, opportunistic. `ModelStreamingBehavior` should be **Improved**.
