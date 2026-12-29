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
