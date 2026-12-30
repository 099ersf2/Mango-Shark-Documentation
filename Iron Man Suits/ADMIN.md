# Admin commands

Commands for testing, in the template's Cmdr bar. Only user ids in the template's admin list can run them
(`Services.CmdrSetup.Hooks.BeforeRun`).

| Command | Short names | What it does |
| --- | --- | --- |
| `hitboxes [on/off] [player]` | `hitbox`, `hb` | Shows where abilities really hit |
| `powersuit [action] [player]` | `suit` | `call`, `remove`, `recall` or `destroy` the power suit |
| `announce <text>` | | A banner for every player |

## Hitboxes

The server reports each shape it checked, at the same place and with the same numbers, and
`Client.Combat.HitboxView` draws it.

| Color | Meaning |
| --- | --- |
| Green | It hit somebody |
| Red | Nobody was in it |
| Blue | How big everybody is to a hit; the pale part is what moving fast adds |

New attacks through `WeaponService` show up by themselves. For anything else, report it.

**Runs on:** server.

```lua
local Hitboxes = require("@Systems/Combat/Hitboxes")

Hitboxes.Ball(position, radius, hitSomebody, "40 damage")
-- also Hitboxes.Arc, Hitboxes.Beam and Hitboxes.Box
```

## Adding a command

A command is two modules in `Services.CmdrSetup.Commands`: `<Name>` says what it is called and takes, `<Name>Server`
runs it. Copy `Announce` and `AnnounceServer`.
