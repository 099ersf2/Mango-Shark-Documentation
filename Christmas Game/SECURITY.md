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
| Teleports | `Follow` teleports only to the server that holds the lot's lock, with the lot id as teleport data; the arriving server still checks membership. Co-op servers are reserved (reachable only with the access code the game hands out); a co-op server takes its access code from the first player teleported in |

!!! warning "Not covered"

    `Packets.Lot.Daily` reads the DataStore on every "Get"; it isn't rate limited beyond the client polling once a
    minute.

## Malware check (2026-12-12)

Every script in the place (1,215) was scanned for `require(<number>)`, `getfenv` / `setfenv`, `loadstring`, HTTP calls,
webhooks, escaped bytes and Studio-only start delays. One infected model was found and deleted: a "stacks of money"
Creator Store model (asset 104670258165894) inserted into ServerStorage as `GFX_Money` for the shop icon renders. Its
hidden `Runtime` Script only runs in Studio and shows a fake "Roblox Studio — Recovery" window that asks the developer
to paste a command that turns on HttpService, downloads an id from a look-alike domain and `require`s it (a backdoor).
It never ran (scripts don't run in ServerStorage) and no copies were left anywhere else.

!!! danger "Never run a 'recovery' or 'fix' command a window inside Studio gives you"

    Roblox Studio never asks you to paste code into the Command Bar. Strip the scripts out of every Creator Store
    model right after inserting it.

Everything else flagged is safe: `loadstring` in the `ServerStorage.TreeLotUIRestyle` build tool (Studio only), number
formatting in `Client.TreeLot.Treesmas`, Roblox animation ids in the `Animate` scripts, and Cmdr's admin-only `fetch`.
