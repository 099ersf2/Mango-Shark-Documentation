# Areas: more businesses on one plot

The plot can run several businesses side by side: the **Tree Lot**, the **Pumpkin Patch** and the **Mall**. Each is
an *area* with its own unlock, upgrades, extras and employees, all on the same plot and the same save, with shared
cash.

!!! info "Status"

    New 2026-12-03. Verified in Studio: older saves convert (land kept, old copy as `LandBackup`), a new lot gets
    every area, Lot2 is built as a copy of Lot1 (2,084 parts, offset exactly 295.25), a disabled area's folder is
    hidden, and the rule language passes its checks (area-local names, `TreeLot.Hq>=2`, area unlocked, typos warned).
    With the pumpkin patch switched on for a test (then off again): `UnlockArea` showed its folder on that plot only,
    `BuyAreaLevel` showed a part tagged `ShowWhen = "Size>=1"`, and a level whose `Needs` wasn't met was refused.
    **Not verified yet:** the Land tab's area cards and an area role's hire on screen.

## At a glance

| Concern | Details |
| --- | --- |
| Content | `ReplicatedStorage.Content.Areas` (registry) and one ModuleScript per area under it: `TreeLot`, `PumpkinPatch`, `Mall` |
| Save | `save.Areas[AreaId] = { Unlocked, <track> = level, Extras = { [id] = true } }` |
| Plot | `Workspace.Lots.Lot1` is the template. An area's things live in its folder there (`Lot1.PumpkinPatch`) |
| Rules | `ShowWhen` / `HideWhen` ([Plot and upgrades](PLOT.md#changing-the-plot-for-upgrades)), area-aware |
| Staff | Roles in `Content.TreeLot.Staff` with `Area = "<Id>"`; each area has its own staff cap |
| Actions | `UnlockArea { Area }`, `BuyAreaLevel { Area, Track }`, `BuyExtra { Area, Id }` |
| UI | Walking into an area pops up its name; the bottom bar's area tile opens its menu (its employees, upgrades, birds, analytics). Locked areas are opened from their chip in the Manage window (UPGRADES side tile. See [UI](UI.md#where-you-are) |

## How an area is described

One ModuleScript per area under `Content.Areas`. Nothing else needs to change to add one.

```lua
-- Content.Areas.PumpkinPatch
return {
	Id = "PumpkinPatch",          -- save key; never rename
	Name = "Pumpkin Patch",
	Order = 2,                    -- where it sits in lists
	Enabled = false,              -- true puts it in the game
	Folder = "PumpkinPatch",      -- its folder in Lot1
	Menu = { "Order", "Employees", "Upgrades" },
	SupplierTitle = "PUMPKIN SUPPLIER", -- its Order tab's title
	Unlock = { Cost = 25000, Needs = "TreeLot.Hq>=2", Text = "Open a pumpkin patch beside the tree lot." },
	Tracks = {                    -- upgrades bought one level at a time
		{ Id = "Size", Name = "Patch Size", Start = 0, Levels = {
			{ Name = "More Rows", Cost = 8000, Text = "More room for pumpkins." },
			{ Name = "Back Field", Cost = 20000, Needs = "TreeLot.Hq>=3" },
		} },
	},
	Extras = {                    -- one-off upgrades
		{ Id = "HayMaze", Name = "Hay Maze", Cost = 12000, Needs = "Size>=1", Appeal = 10, Text = "..." },
	},
	StaffCap = function(state) return 2 + 2 * (state.Size or 0) end,
}
```

| Field | Meaning |
| --- | --- |
| `Menu` | The area's tabs. **Order** lists only the products in `Content.TreeLot.Trees` whose `Area` is this area (no `Area` = the Tree Lot), so pumpkins are bought in the Pumpkin Patch and trees in the Tree Lot |
| `SupplierTitle` | The Order tab's title for an area other than the Tree Lot. Its Order has no decor Catalog |
| `Unlock` | Price, an optional `Needs` rule and card text. Leave it out for an area that is open from the start |
| `Tracks` | Level N means levels 1..N are bought. `Start` is the level a new lot has (0 for most) |
| `Levels[i]` | `Name`, `Cost`, optional `Needs` and `Text`; any other fields are yours to read in code |
| `Extras` | `Id`, `Name`, `Text`, `Cost`, optional `Needs` and `Appeal` (lot appeal, like decor) |
| `StaffCap(state)` | How many of this area's employees may work at once |
| `Zone` | The plot folder that counts as standing in the area (default `Folder`). An `AreaZone` part inside sets it exactly |
| `Icon` | The popup and area tile picture, flat and still: `{ Glyph = "tree" }` (an icon from the icon set), `{ Image = "rbxassetid://..." }` or `{ Model = "Trees.MPineTree" }` (under `Assets.Models`, shown still) |
| `Color` | The popup tile's color |
| `Menu` | The area's tabs in the Manage window, in order, from `"Order"`, `"Employees"`, `"Upgrades"`, `"Birds"`, `"Analytics"` |

Player upgrades (`Content.TreeLot.PlayerUpgrades`) with `Area = "<Id>"` are that area's perks (the PERKS button in Upgrades); with no
`Area` they are for the whole lot (the Manage window's WHOLE LOT chip).

The Tree Lot is an area too (`Content.Areas.TreeLot`): its tracks are the existing expansions, parking and HQ
(`Content.TreeLot.Land`, marked `Custom` because the Land tab buys them with their own actions), its extras are
`Land.Extras`, and its staff cap is the HQ's `Staff`.


## Placing things that come and go

Build in **Lot1 only**; every other plot is a copy made when the server starts ([one template](PLOT.md#one-plot-template)).

1. Put the area's things anywhere inside its folder (`Lot1.PumpkinPatch`; see [how Lot1 is laid out](PLOT.md#how-lot1-is-laid-out)). The whole folder stays hidden until the
   area is unlocked.
2. Give a part, model or folder a String attribute:
    - `ShowWhen = "Size>=2"`: there from Patch Size level 2.
    - `ShowWhen = "HayMaze"`: there once the Hay Maze extra is bought.
    - `HideWhen = "Size>=1"`: the old fence that goes when the first upgrade is bought.
3. Inside an area's folder, bare names mean that area. Name another area to look at it: `TreeLot.Hq>=3`,
   `PumpkinPatch.HayMaze`. An area's id alone means "unlocked": `ShowWhen = "Mall"`.

Things outside any area folder belong to the Tree Lot, so `Hq>=2` there still means the tree lot's HQ. A typo
prints a warning naming the object, for example `"Sise" isn't one of PumpkinPatch's tracks (Size)`.

## Employees

Add a role to `Content.TreeLot.Staff.Roles` with `Area = "PumpkinPatch"` and add it to `ROLE_ORDER`:

```lua
PumpkinPicker = {
	Name = "Pumpkin Picker", Area = "PumpkinPatch", Needs = "Size>=1",
	Handles = "Picks pumpkins and stocks the stand",
	Hire = 1500, UpgradeBase = 700,
	Stats = {
		{ Id = "Speed", Name = "Speed", Text = "Walk speed", Base = 10, PerLevel = 2 },
		{ Id = "Stamina", Name = "Cold resistance", Text = "Jobs before warming up", Base = 8, PerLevel = 3 },
		{ Id = "Recovery", Name = "Warm-up", Text = "Seconds to warm up", Base = 30, PerLevel = -4 },
	},
},
```

- Hiring checks the area is open, the role's `Needs`, and that area's own `StaffCap`. The Tree Lot's cap counts only
  tree roles.
- They spawn at a part named `StaffSpot` inside the area's folder (else the lot's staff spot).
- Hiring, firing, stat upgrades, looks and the cold meter work as they are. What they *do* is code: a system calls
  `Staff.AddJob("PumpkinPicker", function(lot, member) ... end)` and loops while `Staff.Alive(lot, member)`,
  calling `Staff.BreakIfAsked` and `Staff.SpendStamina` between jobs. A role with no job waits at its spot.

## Reacting in code

`Systems.TreeLot.Plot` runs these LotService hooks after a purchase, so a pumpkin system can react:

| Hook | Arguments |
| --- | --- |
| `AreaUnlocked` | `lot, areaId` |
| `AreaLevel` | `lot, areaId, trackId, level` |
| `AreaExtra` | `lot, areaId, extraId` |

Read progress with `Content.Areas`: `Areas.Unlocked(save, id)`, `Areas.Level(save, id, track)`,
`Areas.State(save, id).Extras`. These take a save or a snapshot.

## Saves

`save.Areas` holds every area's progress. Saves from before areas had `save.Land`; when one loads,
`Areas.Upgrade` copies it to `save.Areas.TreeLot`, keeps the old table untouched as `save.LandBackup`, and adds
every other area at its starting state. Snapshots still carry `Land` (the Tree Lot's state) for the client, and
`Areas` for all of them.

## Switching an area on

1. Fill in its unlock, tracks, extras and staff cap; add its roles.
2. Build its things in `Lot1.<Folder>` with `ShowWhen` / `HideWhen`.
3. Give it an `Icon` (a flat icon or image), a `Color` and a `Menu`.
4. Set `Enabled = true`. It gets a chip in the Manage window, locked with its requirements and price until opened; once open, walking in pops up its name and its area tile
   shows its track and extra cards.

## Verify changes

1. Play, open a test lot: the area's folder is hidden on every plot.
2. Open the area from Upgrades → LAND, buy a level: things tagged for it appear on that plot only.
3. Hire one of its roles: it walks to the area's `StaffSpot`.

## Pumpkins

Pumpkins (`Content.TreeLot.Trees`, `Area = "PumpkinPatch"`) are ordered from the Pumpkin Patch's own **Order** tab
(PUMPKIN SUPPLIER) once the patch is open; the Tree Lot's supplier never lists them. They arrive in the bays like
trees. They can only be set down on the patch ground (`Lot1.PumpkinPatch.PumkinPatch3`), and trees can't be set down
there (`Display.Room`); placing, auto-fill and lot workers all follow this.

## Advent calendar

Standing at the plaza calendar (its `AdventTouchPart`, found anywhere in the world; the Calendar model is in `workspace.Treesmas`) opens the **Advent Calendar** window; walking
away or the X closes it. Each December day (UTC) up to today can be opened once per lot (`save.AdventCalendar`):

| Day | Gift |
| --- | --- |
| Most days | $500 times the day ($500 on the 1st, $15,000 on the 30th) |
| Every 5th day | 2 hours of 2x cash |
| 31st (finale) | 5x cash and 3x tree orders for 24 hours |

Days you missed can still be opened. The numbers are in `Content.TreeLot.AdventCalendar`; the server is
`Systems.TreeLot.Advent` and the window `Client.TreeLot.Advent`. The window is the Daily Rewards window's look with
Daily's day cards in a 7-wide grid: green and gold for ready, pale with a check once opened, a lock for later days,
red for the finale.

## Café and corn maze

- **Café** (`Systems.TreeLot.Cafe`, `Client.TreeLot.Cafe`, `Content.TreeLot.Drinks`): the DrinksComputer's prompt
  opens DRINK SUPPLIER (`Packets.Lot.CafeOpen`); choose amounts per drink and PLACE ORDER (`Packets.Lot.CafeOrder`,
  answers `{ Ok, Message }`). Stock is in the Cafe area state (`Stock`); the CafeShelf extra adds room. Customers
  sometimes stop at the counter and ask for a drink in stock; serve it with F.
- **Corn Maze** (`Systems.TreeLot.CornMaze`, `Client.TreeLot.CornMaze`, `Content.TreeLot.Land.CornMaze`): walk in
  (or use the greeter) to start at a random spot; the exit pays the reward, gives 25 minutes of faster walking and
  earnings, and starts the cooldown (a maze skip lets you in early). Inside, the camera is first person. Customers
  visit too and pay admission.
- **Doghouse raccoon** (`Systems.TreeLot.MazeRaccoon`, `Client.TreeLot.MazeRaccoon`): searching the doghouse is
  free (once every 30 minutes; buying a maze skip readies it again) and lets out a raccoon only you see
  (`Packets.Lot.Raccoon`). Reaching the exit while it chases you pays $5,000 (`MazeRaccoon.REWARD`; `CornMaze` calls
  `MazeRaccoon.Escape` and sends "Escaped" with the amount in the frame's X), shown once the screen fades back in as
  a pile of cash (the HUD's own cash icon, stacked) with "+$5,000" over it and a little confetti, whose bills then
  fly one by one into the HUD's cash counter, which bumps as each lands (`Utilities.Confetti.Cash`). If it catches you, you're knocked out and
  lose nothing.

These were rewritten on 2026-12-11 as modules on the game's packets (they used loose scripts and RemoteEvents); the
old scripts are in `ServerStorage.TeamCodeBackup_2026_12_11`, disabled.

## Talking to NPCs

The plaza's Treesmas Elf and the corn maze's Maze Guide use one card (`StarterPlayerScripts.FestiveDialogueUI`; the
server side is the `Festive NPC Dialogue` script, which sends the NPC's head along). The card types each line out
(click it to show the whole line) and numbers the replies, which keys 1-4 also pick. A question reply disappears
once it's been asked (until the next talk). The talk ends when the player
walks more than 16 studs from the NPC, presses Bye (the NPC says goodbye first) or X, presses Escape or B, or their
character goes. The NPC's Talk prompt is hidden while they talk.

**Corn maze teleports.** `ServerStorage.CornMazeInterior` moves into the world once when the server starts. It is a
small Persistent model, so every client always has it and walking in doesn't wait on streaming. On the way out,
`CornMaze` calls `RequestStreamAroundAsync` at the door before moving the player back, because the maze is far enough
away for the lot to have streamed out. `Client.TreeLot.CornMaze` dips the screen dark on both teleports and fades it
back once the character has arrived (up to 0.3 s going in, up to 4 s coming out).

## Corn maze screen

`Client.TreeLot.CornMaze` (`watchScreens`) clears the screen while `InCornMaze` is on: every ScreenGui in PlayerGui
is turned off except Cmdr, Freecam, the curtain and its own `CornMazeObjective`; the Lot screen stays on but only its
`Toasts` show; Roblox's player list, backpack and emotes are off (chat stays). Anything that opens during the maze is
held closed and shown after. Everything goes back when the player leaves the maze, dies or respawns.

The objective bar reads "Find the exit". When the doghouse raccoon is let out, `Client.TreeLot.MazeRaccoon` sets the
player's `RaccoonChase` attribute on their own client ("Coming", then "Chasing" once it runs, cleared when it
stops), and the bar changes to "Reach the exit before the raccoon catches you" with a red chase bar under it
showing how far away the raccoon is.
