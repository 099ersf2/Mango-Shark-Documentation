# Code map

Where every module lives. The game so far is the [Game Template](../game-templates/game-template.md#what-is-in-it)
as installed on 2026-12-28; add each system here as it lands.

| Where | Holds |
| --- | --- |
| `ReplicatedStorage.ModuleLoader` | The loader (off limits) |
| `ReplicatedStorage.config` | The game-wide settings table |
| `ReplicatedStorage..config`, `ServerScriptService..config` | Require aliases |
| `ReplicatedStorage.Modules.Shared` | Data (store `TowerDefenseData`), Packets, UnreliablePackets, Extensions, PlayerSettings, ReadOnly |
| `ReplicatedStorage.Modules.Client` | The template's Effects, Audio, Settings and Core menus |
| `ReplicatedStorage.Modules.Handlers`, `Helpers`, `Classes`, `Templates` | Shared helpers from the template |
| `ReplicatedStorage.Content` | Theme, Icons, Effects |
| `ReplicatedStorage.Assets` | Sounds, Vfx, UI, Models |
| `ServerScriptService.Modules.Services` | PlayerJoin, SettingsService, CmdrSetup |
| `ServerScriptService.Modules.Systems` | Effects, Combat |
| `Workspace.HummerVisualTemplates` | The owner's vehicle models |
