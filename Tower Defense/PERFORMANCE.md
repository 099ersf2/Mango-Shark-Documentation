# Performance

Performance notes for Tower Defense. Add a section here for each system that runs every frame or spawns many
instances (enemies, projectiles, towers).

## Enemies and towers

- The server moves every enemy in one `workspace:BulkMoveTo` call per frame; at most `MAX_ENEMIES` (160) live.
- An enemy's `Health` attribute is written only when its rounded value changes (burns tick every frame).
- Shots and effects are unreliable packets (`UnreliablePackets.TDShot`, `TDEffect`, `TDDeath`); clients draw them locally and
  each removes itself.
