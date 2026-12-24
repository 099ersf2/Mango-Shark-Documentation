# Challenges, collection and hard trips

Reasons to come back. Classes have [their own page](CLASSES.md).

## At a glance

| | |
| --- | --- |
| Server | `Systems.Trip.Challenges`, `Collection`, `HardMode` |
| Client | `Client.UI.Menus.DailyPage`, `BookPage`, `Client.UI.Hud.GoalSign`, `HardTag` |
| Content | `Content.Challenges`, `Collection`, `HardMode` |
| Saved in | `Content.Progress` |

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
