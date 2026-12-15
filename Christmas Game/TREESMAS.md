# Treesmas: the plaza Christmas tree

!!! note "Status"
    Playtested 2026-12-11: EVENTS opens the view, ORNAMENTS (unlocked and locked), BUFFS and closing. MISSION and
    the Star cutscene were not run (they need all 11 ornaments).

Each lot unlocks the 11 ornaments on the plaza Christmas tree by reaching goals, then the Christmas Star. Each one
gives the lot buffs. Once the Star is lit, **Mission Treesmas** has seven long goals.

## At a glance

| | |
| --- | --- |
| Server | `Systems.TreeLot.Treesmas` (progress, buffs: `Has`, `Mult`, `Star`, `OrderTruckSpeed`, `CarSpeed`, `Price`, `Event`) |
| Client | `Client.TreeLot.Treesmas` (the view, the tree's look, the Star cutscene) |
| Content | `Content.TreeLot.Treesmas`: `Ornaments` (goal, tier, target, reward, `Buffs`), `StarBuffs`, `Mission`, `ActiveBuffs(mask)` |
| Packets | `Lot.TreesmasOpen` (client asks for `"Ornaments"`, `"Buffs"` or `"Mission"`), `Lot.Treesmas` (what to show, or `{ Celebrate = true }`) |
| Save | `save.ChristmasOrnaments["1".."11"]` (progress), `save.TreesMasMission` (mission progress, `Completed`) |
| Attribute | Player `ChristmasOrnamentMask`: a bit per unlocked ornament (all 11 = `Treesmas.ALL`, 2047) |
| Workspace | Each plot's `Plaza.Treesmas.Tree`: ornaments `1`..`11` and `Star` in `QuestOrder`, the trunk `PlazaChristmasTree`, and the spot (`ViewTreeCircle` and `TreeTouchPart` in `TouchPart`). Found with `Content.TreeLot.Treesmas.Place()` (the older `workspace.PlazaChristmasTree` layout still works). The server sets the Tree's `Center` attribute: where a client streams in from far away |

## Opening it

- The **EVENTS** side tile (tree icon, between SHOP and REWARDS). The server first moves the player onto their own
  plot's spot (the view circle), facing the tree, then opens ORNAMENTS.
- The **TREESMAS BUFFS** badge in the boost tray (opens BUFFS; it moves the player to the spot too).
- Walking onto the spot (the view circle or `TreeTouchPart`): opens ORNAMENTS. The tabs go to BUFFS and MISSION.

It closes only two ways: walking off the spot (the server sends `{ Close = true }`; for 1.5 s after a move onto the
spot it waits, because the server still sees the old position), or the red X. Pressing X while standing on the spot
doesn't reopen it until the player steps off and back on.

While it is open, the lot's screens (`Lot`, `Main`) and every character are hidden, so the tree is in clear view.
Closing puts the camera and screens back.

## The view

It uses the game's look (`Content.TreeLot.Style`): pine panels with a gold edge, cream cards, Fredoka titles and
Nunito text.

| Piece | Shows |
| --- | --- |
| Bar (top) | TREESMAS, `n / 11 ORNAMENTS`, the ORNAMENTS / BUFFS / MISSION tabs, the red X |
| Ornament card (right, ORNAMENTS) | Pills: ORNAMENT n, the tier (Easy green, Medium blue, Hard orange, Impossible red), UNLOCKED or LOCKED. Then the goal, progress in gold, a bar, and the REWARD |
| Arrows (bottom, ORNAMENTS) | `‹ n / 12 ›`. The 12th is the Christmas Star: its card lists the Star buffs, with SEE ALL BUFFS |
| List (BUFFS) | How many buffs are active, each active stat and its multiplier, every ornament as a Quests-window row (its goal, bar and count, tier pill, percent or DONE), then the Star buffs |
| List (MISSION) | The seven goals as Quests-window rows (`Templates.QuestCard`): an icon tile, the goal, its bar and count, and LOCKED (until the Star is lit), the percent, or DONE |

Opening, the camera flies in from where the player was looking (about 1.1 s, arcing up). On ORNAMENTS it glides from one ornament to the next and looks at its broad side from outside the tree.
The ornament on screen glows gold; a locked one's "?" pulses.

### The Treesmas Elf

The plaza's elf talks through `StarterPlayerScripts.FestiveDialogueUI`: a card with the speaker, the line and
numbered replies. Since 2026-12-14 it sits just above the lot's DECORATE / MANAGE bar instead of over it, its text is
bigger (22 px line, 20 px replies), and it grows with the screen like the HUD (`size.Y / 620`, 0.9 to 1.45).

## The tree

Each player sees only their own lot's ornaments. A locked ornament is hidden and shows a gold "?" instead. With all 11
unlocked, a small light circles the Star. When the Star unlocks, a cutscene of about 6 s plays: black bars, the
camera sweeps from the whole tree up to the Star, it bursts into light with comets around it, and the banner reads
"Christmas Star unlocked!". Every other screen is hidden while it plays.

## Verify changes

1. Play, open a test lot, click EVENTS: the camera goes to ornament 1, the card matches its goal.
2. Click › a few times: each ornament is centred; a locked one shows a "?".
3. BUFFS lists the active buffs; X brings back the HUD and the side menu.

## Limits

- The "?" markers keep `AlwaysOnTop` off. With it on, a marker this close to the camera isn't drawn.
- The view is client-side only; the server checks nothing beyond which tab was asked for (0.5 s cooldown).
