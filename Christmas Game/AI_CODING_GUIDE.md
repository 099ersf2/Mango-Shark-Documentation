# AI coding guide

How code is written in the Christmas Game. The rules every Mango Shark game shares are in
[For AI agents](../ai-agents.md); this page adds what is particular to this game.

## The shape of a lot system

Every server system in `Systems.TreeLot` is a ModuleScript with `Init` (and sometimes `Start`). It never names the
others' features: it plugs into `LotService` hooks and actions.

**Runs on:** server.

```lua
--!strict
--[[
	Systems.TreeLot.Example

	One paragraph that says what this system does. This header is the contract: keep it true.

	Actions: Wave { Times }.
]]

local LotService = require(script.Parent.LotService)

local Example = {}

function Example:Init()
	-- Set up per-lot state when a save is put on a plot
	LotService.Hook("Load", function(lot)
		lot.Waves = 0
	end, 50)

	-- Once a second while the lot is open
	LotService.Hook("Tick", function(lot, dt)
	end)

	-- What clients see (Client.TreeLot.State)
	LotService.Hook("Snapshot", function(lot, snapshot)
		snapshot.Waves = lot.Waves
	end)

	-- Write runtime state into the save before it is stored
	LotService.Hook("BeforeSave", function(lot)
	end)

	-- A player asks for something: check every argument
	LotService.Action("Wave", function(player, lot, args)
		local times = type(args) == "table" and tonumber(args.Times)
		if not times or times < 1 or times > 3 then
			return
		end
		lot.Waves += times
		LotService.Toast(lot, `{player.DisplayName} waved!`, "Good")
		LotService.Sound(lot, "Good")
		LotService.Changed(lot) -- send a new snapshot
	end)
end

return Example
```

**Runs on:** client.

```lua
local State = require(script.Parent.State)

State.Action("Wave", { Times = 2 })
State.Changed:Connect(function(snapshot)
	if snapshot then
		print(snapshot.Waves)
	end
end)
```

## Rules for this game

| Rule | Why |
| --- | --- |
| Money only through `LotService.Spend` / `Earn` | Stats, quests, analytics and the HUD read from there |
| Rating changes only through `LotService.Score` / `SetLive` | The rating is the average of four parts (`Economy.RATING_PARTS`) |
| Quest progress through `LotService.Progress(lot, kind, n)` | `Systems.TreeLot.Quests` listens; nothing else needs to know |
| Sounds through `LotService.Sound` (server) or `Sfx.Play` (client) | One list of sounds in `Assets.TreeLot.Sounds`, played through the volume groups |
| Call `LotService.Changed(lot)` after changing anything a client shows | Snapshots are only sent for changed lots, 4 times a second |
| Anything saved goes in `lot.Save` | `SaveStore` stores `lot.Save` as it is; runtime-only fields go on `lot` |
| Check `lot.Closed` after every yield | The lot can close (everyone left) while a customer is walking or a truck is driving |
| Long jobs run in `task.spawn` with `pcall` | A failing customer or truck must not stop the lot |
| Plot changes for upgrades use attributes | `ShowWhen` / `HideWhen` ([Plot and upgrades](PLOT.md#changing-the-plot-for-upgrades)), not code |
| NPCs walk with `Npc.WalkTo` (or `Npc.WalkLine` for known clear straight routes: sidewalks, through a gate) and vehicles drive with `Npc.Drive` | They handle pathfinding, stuck characters and smooth physics |

## Saved data

A lot's save is a plain table kept by `SaveStore` (see [Lots, saves and co-op](LOTS_AND_SAVES.md)). When you add a
saved field:

1. Give it a default in `SaveStore.NewSave`.
2. Fill it in for old saves in your system's `Load` hook (`lot.Save.MyField = lot.Save.MyField or {}`).
3. If it changes at runtime outside `lot.Save`, write it back in a `BeforeSave` hook.

Per-player data that isn't the lot's (daily rewards) lives in its own DataStore key (`TreeLotPlayers_v1`), not in
the lot save.

## UI work

The screens are built in Studio. A script that needs a new piece of UI either finds one built in Studio or clones a
template from `Assets.TreeLot.Templates`. New panels:

1. Build the frame in `ReplicatedFirst.UILoader.Lot` on `Content.TreeLot.Style` (see [UI](UI.md#the-look)):
   `ServerStorage.TreeLotUIRestyle` has `dialog`, `tile`, `icon`, `closeButton` and `contrast` for this.
2. Register it with `Menus.Register(name, frame)` so only one panel is open at a time.
3. At most 1000 × 430 design px; `Client.TreeLot.Fit` scales it for phones automatically.
4. Colors come from `Style`; text must reach 4.5:1 (`Client.TreeLot.Contrast` corrects it at runtime, but pick
   readable colors first). Icons come from `Content.Icons` (the cartoony full-color sheets), never emoji or new decals.

## Verify a change

1. Compile every module you touched: `loadstring(module.Source)` in the command bar returns nil and an error when
   it doesn't compile.
2. Playtest on a test lot of your own, and measure: positions, counts, attributes, toasts. How to do that without
   kicking the player or touching a real lot: [Testing in Studio](CLAUDE.md#testing-in-studio).
3. Check the Output for `TreeLot:` warnings (a failing hook prints `TreeLot: <hook> hook failed`).
