# Security

How the game keeps clients honest.

| Concern | How |
| --- | --- |
| Clients only ask | An `Act` packet names an ability and a direction. The server decides whether it happens and what it hits |
| Directions | Must be real numbers with a length of 1 |
| Cooldowns | Kept on the server for each player and ability, from the same `Content` numbers |
| Rate limits | A `TokenBucket` for each player and system: for example Dread 16 at once and 9 a second, finishers 6 and 2, choosing an opponent 4 and 1 |
| State | Hero attributes are written by the server only. The client reads them |
| Opponents | Only kinds with a `Name` in `Content.Robots` can be chosen |
| Commands | Cmdr runs commands only for user ids in the admin list |

!!! warning "Not covered"

    Movement belongs to the player's own client, as walking does in Roblox. The Weaver's swinging and all flying are
    moved there, and the server doesn't check how fast somebody moves.
