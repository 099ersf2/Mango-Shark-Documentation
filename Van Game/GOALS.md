# Classes, challenges, collection and hard trips

Reasons to come back, and the class system that waits for its first class.

## At a glance

| | |
| --- | --- |
| Server | `Systems.Trip.Classes`, `Challenges`, `Collection`, `HardMode` |
| Client | `Client.UI.Menus.ClassPage`, `DailyPage`, `BookPage`, `Client.UI.Hud.GoalSign`, `HardTag` |
| Content | `Content.Classes`, `Challenges`, `Collection`, `HardMode` |
| Saved in | `Content.Progress` |

## Classes

**The list is empty on purpose.** While it is, no page, button or text about classes shows. Copy the example in the header of `Content.Classes` into
the table and everything appears.

- Bought once with Hearts, picked in the lobby, locked during a trip. A class can also ask for a skill level or a saved count.
- `Perks` are multipliers on top of the [skills](PROGRESSION.md#skills). `Skills.GetPerk(player, "Tips")` includes both, so systems never ask about classes.
- `StartItems` go into the player's pockets when the trip starts.

## Daily challenges

Three a day, the same for everybody, chosen from the UTC date. One player alone can do all of them. The reward is skill XP, given the moment one
is done. Hearts still come only from giving gifts.

A new one is a row in `Content.Challenges`. `Stat` is a name from `Stats.Add` ([API](api/index.md#events)).

## Collection book

Four pages: goods sold, hitchhikers met, events survived and surprises seen. What is missing shows as a silhouette with a hint. A full page gives 100 XP in
every skill. Goods come from `Content.Items` by themselves; the others are rows in `Content.Collection`.

## Hard trips

Once the party leader has finished a trip they can pick **Hard** in the lobby. The server checks it.

| Harder | Better |
| --- | --- |
| One more robber in every raid, and raids 50% more often | 50% more Hearts for gifts given away |
| Customers wait 25% less | 50% more cash for robbers |
| More happens [on the open road](ENCOUNTERS.md) | |

Numbers are in `Content.HardMode`. In Studio the workspace attribute `HardTrip = true` forces it.

## Limits

- Tested with one player in Studio: rejoining, teleports and friends' screens still have to be tried.
