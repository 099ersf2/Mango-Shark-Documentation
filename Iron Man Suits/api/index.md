# API

How to call the game's systems from code.

| Page | Covers |
| --- | --- |
| [Server systems](server.md) | Heroes, `WeaponService`, `Combat`, `Shots`, `Hitboxes` |
| [Packets](packets.md) | Every message between client and server |
| [Attributes](attributes.md) | State on players, characters and opponents, and tags |

Client modules are used in the guides where they matter: [UI](../UI.md) for `AbilityHud` and the kit,
[Finishers](../FINISHERS.md#scenes) for `SceneStage`, and the [code map](../CODE_MAP.md) for the rest. Every module's
header comment lists its functions.

Require by alias:

```lua
local Thor = require("@Systems/Thor/Thor")         -- server only
local Packets = require("@Shared/Packets")
local Content = require("@Content/Thor")
local AbilityHud = require("@Client/UI/AbilityHud") -- client only
```
