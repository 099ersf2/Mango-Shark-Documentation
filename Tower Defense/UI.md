# Interface: Astral Rift

!!! info "Status"

    Built 2026-12-29 and played at 1366×768. The iPhone 16 layout was only checked in the editor. Not tried: gamepad
    and real touch.

The look is original, inspired by anime game UIs, with a multiverse and cosmic theme: dark nebula panels, slanted
buttons, neon edges and loud titles.

## Parts of `StarterGui.TowerDefense`

| Part | Shows |
| --- | --- |
| `Top` | Wave, base, cash, enemies, status, SKIP, SPEED, AUTO, the next wave |
| `Announce` | The slanted banner for waves and bosses |
| `Hotbar` | One card per tower (template `Assets.UI.Templates.TowerSlot`) |
| `PlaceBar` | Place, turn and cancel while placing |
| `TowerPanel` | The selected tower: stats, traits, damage dealt, upgrade, sell, target, ability |
| `RiftVote`, `RiftList` | The rift cards, and the ones taken this match ([Rift cards](RIFTS.md)) |
| `Toast` | Short messages |
| `Results` | Victory or defeat, the top tower, the record, KEEP GOING |

## Style

- Colors and fonts come from `Content.Theme` (Rift, Accent, Gold, Success, Danger…).
- A button is a TextButton with empty text, a `Skin` image tinted by `ImageColor3`, and a `Label`.
- Key badges have a `KeyFor` attribute naming an input action. `Client.TowerDefense.KeyHints` writes the right key for
  the device in use.
- Each tower module has a `Universe` (name and two card colors) and a `Tier` (stars).
- The source images are in the owner's `Tower Defense/Images/astral-rift/` folder.

The UI from before is kept in `ServerStorage.OldTowerDefenseUI`. Delete it once the new one is approved.
