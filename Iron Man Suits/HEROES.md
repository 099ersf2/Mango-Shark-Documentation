# Heroes and controls

The seven powers a player can have, how to control them, and what they share.

!!! info "Status"

    Current. Last verified: 2026-12-28 in Studio on keyboard. Gamepad and touch bindings exist but are **not verified**
    on real devices.

## At a glance

| Hero | Attribute | Health | Good at | Guide |
| --- | --- | --- | --- | --- |
| Power suit | `Suit` | 100 + 479 armor | Flying fast, fighting from far away | [Power suit](POWER_SUIT.md) |
| Titan | `Titan` | 1000 | The hardest punches, leaps, healing | [Titan](TITAN.md) |
| Weaver | `Weaver` | 250 | Swinging, holding people still | [Weaver](WEAVER.md) |
| Size Shift | `Size` | 130, 200 or 700 | Being tiny or a giant | [Size Shift](SIZE_SHIFT.md) |
| Dread | `Dread` | 540 | Blasts, blocking and giving it back | [Dread](DREAD.md) |
| Thor | `Thor` | 340 | Flying, lightning that jumps | [Thor](THOR.md) |
| Onyx | `Onyx` | 340 | Turning movement and hits into power | [Onyx](ONYX.md) |

Colors for all of them are in `AbilityHud.COLORS`.

## Controls for everybody

| Action | Keyboard | Gamepad |
| --- | --- | --- |
| Pick a power | M | Y |
| Choose an opponent | B | Right stick press |
| Sprint or boost | Left Shift | Left stick press |
| First or third person | V | D-pad up |
| Free the mouse | Ctrl | |
| Finisher | F (power suit: G) | D-pad right (power suit: B, Size Shift: LB) |
| Turn back, suit off | T | Select |
| Take off, for those who fly | Jump twice | A twice |

On touch the ability tiles are the buttons. See [UI](UI.md#touch).

## What they share

- **One at a time.** A player turns back before picking another power.
- **Changing never heals.** The share of health stays the same both ways.
- **A wait after turning back:** 2 to 6 seconds, `AGAIN` in the hero's content (`RECALL_AFTER` for the suit).
- **R15 characters.** Pieces are fitted to a blocky body and stretched to the avatar.
- **Dying ends it.** A new character has no power.

## Change a player from code

**Runs on:** server.

```lua
local Dread = require("@Systems/Dread/Dread")

local why = Dread.Change(player) -- nil when it worked, or a sentence for the player
if why then
	print(why)
end
Dread.Revert(player)
```

The others work the same: `Titan`, `Weaver`, `SizeShift`, `Thor`, `Onyx`. The suit is `PowerSuit.Call` and
`PowerSuit.TakeOff`.

## Adding a hero

1. **Content:** a module in `Content` with `HEALTH`, `AGAIN` and the attacks
   ([An attack is a table](AI_CODING_GUIDE.md#an-attack-is-a-table)). Add impact names to `Content.PowerSuit.IMPACT`.
2. **Assets:** `Assets.<Hero>.Plates`, one model per body part, and `Assets.<Hero>.Sounds` with cues in
   `Content.FormSounds`.
3. **Packets:** `Shared.Packets.<Hero>` with `Act`, `Acted` and `Refused`.
4. **Server:** `Systems.<Hero>.<Hero>` with `Change` and `Revert`. `SizeBody.Dress(character, plates, name)` puts the
   plates on.
5. **Other heroes:** each `Change` lists the attributes that stop it. Add the new one to all of them, and to `POWERS` in
   `Systems.Robots.Robots` and `Client.UI.Opponents`.
6. **Input:** a context in `ReplicatedStorage.Input`, and the next `Pick` action in `PowersMenu`.
7. **Client:** `<Hero>View` and `<Hero>Control`, both with `ClientOnly`. The control calls `AbilityHud.Add`.
8. **Menu:** a card in `Client.UI.Powers`, a color in `AbilityHud.COLORS`, an icon in `Client.UI.Kit.Icon`.
9. **Finisher:** an entry in `Content.Finishers.Heroes` and a scene in `Client.Combat.Finishers`.
10. **Arms:** attacks made with the arms go in `Content.BodyMaze.ARM_WEAPONS`.
11. **Bot:** a kind in `Content.Robots` ([Adding an opponent](OPPONENTS.md#adding-an-opponent)).

## Verify changes

- From a fresh spawn: change, use every ability once, turn back, and check health, walk speed and jump height are what
  they were.
- Join with a second client while somebody is changed: the newcomer sees the body.
