# AI coding guide

How code is written in this game. The template's rules are in
[Game Template asset](../game-templates/game-template.md); this page adds what is particular here.

## Where new code goes

| You are adding… | Put it in |
| --- | --- |
| A server system | A ModuleScript in `ServerScriptService.Modules.Systems.<Department>` |
| Client behavior | `ReplicatedStorage.Modules.Client.<Department>`, with the attribute `ClientOnly` |
| A number, a price, an item | `ReplicatedStorage.Content` ([Adding content](ADDING_CONTENT.md)) |
| A message between client and server | The department's module in `Shared.Packets` |
| A fact everybody can see | A field in `Shared.TripState` |
| Something to save | `Content.Progress`, never `Shared.Data` itself |
| A sound | `Content.Effects.Registry` |

## A server system

```lua
-- Runs on: server
--!strict
--[[
	Systems.Trip.Example

	What it does, in one or two sentences.
]]

local Extensions = require("@Shared/Extensions")
local Notify = require("@Systems/Trip/Notify")

local Example = {}

function Example:Init()
	-- Connect here. Every module's Init runs before any Start
	Extensions.Add("World.CityEntered", function(city)
		Notify.Toast(nil, `Hello, {city.Name}!`, "Info")
	end)
end

return Example
```

## Talking to other systems

- **Something happened:** fire an event with `Extensions.Fire`. The list is in [API](api/index.md#events).
- **Do something:** call the other system's service, such as `VanService.AddFuel`.
- **Tell the UI:** fire a signal in `Client.Core.ClientSignals`. Client systems never require UI modules.

## Checking a client request

Every handler checks type, rate, reach and ownership before it acts, and answers a refusal with a short toast.

```lua
-- Runs on: server
local bucket = TokenBucket.new(4, 2)   -- 4 at once, 2 more a second

Packets.Example.Do.OnServerEvent:Connect(function(player, target)
	if not bucket:allow(player.UserId) or not ItemService.CanAct(player) then
		return
	end
	-- check reach and ownership of target, then act
end)
```
