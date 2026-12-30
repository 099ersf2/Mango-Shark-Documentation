# Security

Exploit notes for Tower Defense. The template's rule holds: the server decides, clients send intent only, and the
server checks every argument. Add a section here for each system that takes client input.

## Tower requests

Every `Packets.TowerDefense` request goes through a token bucket (12 per 3 s per player). `Place` checks the tower Id,
the point (a finite Vector3), the player's tower count and cash, and runs the same placement check the client shows;
the client's preview decides nothing. `Upgrade`, `Sell`, `Target` and `Ability` check that the model is a live tower
owned by the player. Cash, damage, rewards and the base are server-only.

## Match requests

`Skip`, `Speed`, `Auto`, `RiftVote` and `Endless` only record that player's own choice. The server accepts only speeds in
`Config.SPEEDS` and cards on offer, and works out votes, cash and the match speed itself.

## Shop requests

`UnlockTower` and `SaveSet` share a token bucket (8, refilled 3 a second). The client sends only a tower Id or a loadout number. The
server reads the price, the Coins or shards and the ownership itself, with no yield between check and payment.
`SaveSet` saves what the server has equipped, not a list from the client. `SetLoadout` refuses towers the player doesn't
own. Robux items are granted only by Scribe's receipt handling.

`SeenPass` uses the same bucket. It takes a pass's `Key`, is refused for a pass the player doesn't own, and only marks its cutscene as
watched.

`SeenPack` uses it too. It takes a pack's `Key`, is refused for a pack that isn't in `data.Shop.Unclaimed`, and pays nothing: the pack was
paid by its receipt.
