# Quests and daily rewards

Hourly quests the whole lot works on together, and a daily reward streak for each player.

!!! info "Status"

    Current. Last verified: 2026-11-30 in Studio (daily reward state loads; quests roll on load). Claiming quests and
    the daily reward through the panels is **not verified** in play.

## At a glance

| Concern | Details |
| --- | --- |
| Runtime | Server: `Systems.TreeLot.Quests`. Client: `Client.TreeLot.Panels` (Quests and Daily panels, side tiles) |
| Tuning | `Content.TreeLot.Quests` |
| Actions | `ClaimQuest { Index }`, `ClaimBonus` |
| Packet | `Packets.Lot.Daily:Fire("Get")` or `Fire("Claim")` |
| Saved | `save.Quests = { Hour, List = { { Kind, Goal, Progress, Reward, Claimed } }, Bonus = { Reward, Claimed } }`; daily: DataStore `TreeLotPlayers_v1`, key `p_<userId>` = `{ Streak, LastDay }` |

## Quests

- Every hour on the hour (`HOUR` = 3600 s), `COUNT` (3) quests are picked from `POOL`, then a **bonus** for finishing
  them all worth `BONUS_SHARE` × their rewards.
- A quest's goal comes from its `Goals` list by HQ level; its reward is `Reward × goal × HQ level`, rounded to $10.
- Co-op partners share them. CLAIM pays into the lot.

| Kind | Counts | Reported by |
| --- | --- | --- |
| `Sell` | trees paid for | `Customers.Checkout` |
| `Revenue` | cash from tree sales | `Customers.Checkout` |
| `Order` | trees ordered from the supplier | `Supply` order |
| `Serve` | trees loaded into cars | `Customers` |
| `Fast` | trees loaded within `Economy.FAST_LOAD` | `Customers` |
| `Plant` | trees put out by players (and FILL) | `Display` |
| `Turkey` | turkeys sold (prompt or offer) | `Turkeys`, `Customers` |

Report progress from any system with `LotService.Progress(lot, kind, amount)`.

## Daily rewards

One claim per UTC day, into the lot the player is playing. Day N of the streak pays `DAILY[N]`:
$500, $900, $1,400, $2,000, $3,000, $4,500, $8,000. Missing a day starts over; after day 7 it starts over too.

## UI

**Advent calendar** (`Systems.TreeLot.Advent`, `Client.TreeLot.Advent`): only today's door opens. A day that has
passed unopened shows DEC N MISSED and can't be claimed later (2026-12-14).

The REWARDS side tile shows a red "!" when a quest or today's daily reward can be claimed; it opens Daily when the daily reward waits, else Quests, and the QUESTS / DAILY switch in either header goes to the other. The Quests panel shows each quest as a
card (number, icon, task, progress bar, reward, CLAIM) plus the gold bonus card, and counts down to new quests. The
Daily panel shows the 7 days with claimed and TODAY marks and one CLAIM button.

*2026-12-14:* Daily Rewards opens by itself the first time today's reward is seen waiting in a session (so the first
join each day) and about 5 s after the tutorial ends, but not during the tutorial or over another open window
(`Client.TreeLot.Panels` `autoDaily`). A finished quest's toast says "Claim it in REWARDS" (the tile's name; it
said QUESTS). The objective card also points at REWARDS ([Tutorial](TUTORIAL.md#after-the-tutorial-next-steps)).

## Examples

**Runs on:** server.

```lua
local LotService = require(game.ServerScriptService.Modules.Systems.TreeLot.LotService)

LotService.Progress(lot, "Sell", 1)
```

**Runs on:** client.

```lua
local Packets = require(game.ReplicatedStorage.Modules.Shared.Packets)

local daily = Packets.Lot.Daily:Fire("Get")   -- { Streak, Next, CanClaim, Rewards, ResetsAt }
if daily.CanClaim then
	local result = Packets.Lot.Daily:Fire("Claim") -- also { Ok, Claimed } or { Error }
end
```

## Adding a quest kind

1. Add it to `Quests.POOL`: `{ Kind = "Decorate", Text = "Place %d decorations", Goals = { 3, 5, 8, 12 }, Reward = 40, Icon = "Gift" }`.
2. Call `LotService.Progress(lot, "Decorate", 1)` where it happens (here, `DecorService`'s `PlaceDecor`).
3. Optionally map its icon in `Client.TreeLot.Panels` (`QUEST_ICONS`).
