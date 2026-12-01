# Security

How the game keeps clients honest.

| Concern | How |
| --- | --- |
| Clients only ask | Every change goes through `Packets.Lot.Action(name, args)`; the system checks every argument (types, ranges, ownership, cash, HQ level, room on the land) |
| Only members act | `LotService` drops actions from a player who isn't a member of the lot they are on, or when the lot is closed |
| Rate limits | Actions: 80 per 10 s per player. Saves menu requests (list, create, join, start, forget, rename, follow): 8 per 10 s (`Helpers.TokenBucket`) |
| Names | Lot names go through `TextService` filtering (`cleanName`) with the player's own UserId (live servers refuse 0; Studio skips filtering); 1–`Economy.NAME_MAX` characters. New lots get a server-made default name that always fits (`defaultName`) |
| Reach | Planting and moving trees must be within reach of the player (`PLACE_REACH`) |
| Money | Only `LotService.Spend` / `Earn` change cash; Spend refuses when the lot can't afford it |
| Saves | Only the server writes DataStores; `SaveStore.Save` never overwrites a lot another server holds the lock for |
| Co-op | Joining by code checks the lot's mode cap; following checks the player is a member |
| Teleports | `Follow` teleports only to the server that holds the lot's lock, with the lot id as teleport data; the arriving server still checks membership |

!!! warning "Not covered"

    `Packets.Lot.Daily` reads the DataStore on every "Get"; it isn't rate limited beyond the client polling once a
    minute.
