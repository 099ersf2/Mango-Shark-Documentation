# Skills, Tix and paint

What a player keeps forever. Cash, stock and the van last one trip.

## At a glance

| | |
| --- | --- |
| Saved fields | `Content.Progress`, a [Scribe](../game-templates/game-template.md) fragment. DataStore name: `VanTripData` |
| Skills | `Content.Skills`, `Systems.Trip.Skills` |
| Paint | `Content.Paints`, `Systems.Trip.Paint` |

## Skills

Four jobs, levelled by doing them, up to level 25. Each level after the first costs 30 XP more than the one before: 60,
90, 120 …, 9,720 in all.

| Skill | XP from | Perks per level |
| --- | --- | --- |
| Driver | 8 per 1,000 studs driven | Fuel use −0.6%, crash damage −1.5% |
| Seller | 4 per sale | Tips +3%, customer patience +2% |
| Packer | 1 per unit stocked | Stocking speed +4%, walking with a box +1% |
| Guard | 15 per robber | Damage +2.5%, health +2% |

```lua
-- Runs on: server
local Skills = require("@Systems/Trip/Skills")
local tip = baseTip * Skills.GetPerk(player, "Tips")   -- a multiplier, 1 when they have none
```

XP comes from extension events (`Sales.Sold`, `Items.Stocked`, `Robbers.Defeated`, `Trip.Driven`), so a system never has
to know about skills to feed them. Levels are mirrored to the player attributes `SkillDriver`, `SkillSeller`,
`SkillPacker` and `SkillGuard`.

**A new perk:** add it to a skill in `Content.Skills`, then ask for it with `GetPerk` where it matters.

## Tix and paint

Tix come only from the gifts at [the end of a trip](TRIP.md#the-ending). They are never sold. They buy paint, horns and
classes. In the save they are still called `Hearts`, their old name, so nobody lost any. The van wears the party leader's paint.

A van part is painted when it has the attribute `Paint = true`, or `Paint = "Trim"` for the trim color. This works on any
van model.
