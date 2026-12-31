# Changelog

Every change, newest first.

## 2026-12-31

- **The Anime Infinites get the unlock cutscene** ([Unlock cutscene](SHOP.md#unlock-cutscene)): unlocking Galaxor, Glint or Lagoro only showed a
  line of text. Now their normal tower fills with shards and bursts into the Infinite card, like the first three. Checked in Studio on PC:
  all three, SKIP and CONTINUE, a real unlock of Galaxor with saving off, and Infinite Pyromancer again. Not tried: a phone.
- **Full screen backgrounds for the Anime Infinites** ([The Anime Infinites](SHOP.md#the-anime-infinites)): Galaxor, Glint and Lagoro had plain space
  behind them in the shop and inventory. Now Galaxor has the void in cracked space, Glint comets over a burning horizon, Lagoro the
  moon over curled clouds. Checked in Studio on PC: all three in the inventory, Galaxor and Lagoro in the shop. Not tried: a phone.

## 2026-12-30

- **The loading screen shows a random Infinite and a random tower**: one of the six Infinites on the left with its wings, orbs and rings
  moving, one of ten Classic or Anime fighters on the right. Before, it was always a flat Pyromancer picture and the Scout. Both are
  smaller than before. Checked in Studio on PC: each Infinite and fighter. The front view for Lagoro came after that. Not tried: a phone.
- **Each Infinite gives a profile picture, border and effect** ([Collecting](PROFILE.md#collecting)). All tower pictures show the new
  models, and the Infinite picture became an infinity symbol in Bronze, Silver, Gold, Platinum and a rainbow one. The lists scroll now.
- **Pressing a profile item twice equips it.** Checked in Studio on PC with saving off: equipping the Supernova picture and effect,
  a locked item staying off, unlocking the Snowballer. That its set then opens was checked in code only. Not tried: a phone, the
  match enter screen with the new sets.
- **Buying takes fewer presses** ([Buying](SHOP.md#buying)): the green UNLOCK under an Infinite card was only a picture, and a locked tower in
  the inventory said VIEW IN SHOP. Now UNLOCK is a button, the inventory shows the price and sells the tower, and the green price on a
  shop tile opens Roblox's purchase at once. Pressing a locked tower twice no longer opens the shop.
- **Shards are never spent without asking:** a popup shows what the player has, the cost and what is left, everywhere an Infinite is unlocked.
- **Six shop tabs instead of eight:** TOWERS holds Classic, Anime and Superhero.
- **No more "Infinite yield" warning for a Humanoid** at the start: `AnimationHandler` waited for a character that was already gone, to preload
  an empty list. All of this checked in Studio on PC with saving off: every tower's price and what its button does, unlocking the
  Snowballer, cancelling, the tabs, a coin pack's button. Not tried: a phone, a gamepad, a finished Robux purchase.
- **Locked Infinites are as bright as owned ones** on their cards: the dark tint dulled their art, and the lock and the button already say it.
  Other locked towers stay dark. Checked in the shop and inventory on PC.
- **Towers stand further apart, winged ones most** ([Placement](TOWERS.md#placement-and-height)): wings covered the tower next to them. Each
  tower now keeps a circle around it free of others: 3 studs for all six Infinites, 2 for wide weapons (Zarek, Sunkeeper, Moon Reaper),
  1.5 for the rest. While placing, winged and wide towers show it as a ring. Paths and walls are as close as before. Checked in a Studio
  match on PC: 6 studs between Infinites, 4.5 to a Scout, 3 between Scouts, and the red and green rings. Not tried: a phone.
- **The first three Infinites' wings move too** ([Models and effects](SHOP.md#models-and-effects)): on the cards and the featured banner of
  Pyromancer, Snowballer and Minigunner the wings beat and the orbs and rings turn. In matches the wings beat wider and give off stars
  and flames, or mist for the Snowballer, at every level. Checked in Studio on PC with
  saving off: the shop, and a match with all three at level 5 and Pyromancer at level 1, 60 frames a second. Not tried: a phone.
- **No more thin flickering lines on the Anime Infinites' cards:** the pieces sat too close together on their sheets, so a small card
  showed slivers of their neighbours. Every piece and flame picture now has empty space around it. The dotted
  lines in Glint's aura are gone too: they jumped from picture to picture.
- **Moving cards and wings for the Anime Infinites** ([The Anime Infinites](SHOP.md#the-anime-infinites)): the borders, wings and
  effects of Galaxor, Glint and Lagoro were still pictures. Now the wings flap, Glint's aura burns, crystals and clouds drift, planets
  turn, lightning strikes and light runs around the frames. In matches their wings beat wider and give off stars, flames or lightning at
  every level, and Glint's are moving fire. Checked in Studio on PC with saving off: shop, inventory and all three at level 5 in a match,
  60 frames a second. Not tried: a phone, many placed at once.
- **New models and cards for the three Anime Infinites** ([The Anime Infinites](SHOP.md#the-anime-infinites)): Galaxor, Glint and Lagoro
  match their new Anime characters, with wings and effects that grow over five levels. Before, every level looked the same. Each
  card has its own background and border. Checked in Studio on PC with saving off: placing and upgrading to level 5, damage, wings,
  Lagoro's fist, the shop, the inventory and its preview. Not tried: a phone, the hotbar, many placed at once.
- **New models for the Anime characters** ([Anime models](TOWERS.md#anime-models)): Galaxor, Glint, Lagoro, Sylvar and Zarek, levels 1
  to 5. Same characters, better made, with Roblox's face. Everyone is as tall as the Classic characters, not counting hair and hats. The
  Infinites are unchanged. Lagoro and Zarek now breathe and move, which they never did: their old models had no `Glow`. Checked in a
  Studio match on PC with saving off: placing, level 5, all five doing damage, Lagoro's punch and the
  Infinite Lagoro's. Not tried: a phone.
- **Slate and Decado are hidden** (`Hidden` in their tower files): they still looked like the old Scout. Players who own one keep it in
  their save. Delete the line to bring one back.
- **New models for every Classic character** ([Classic models](TOWERS.md#classic-models)): Scout, Minigunner, Sniper, Pyromancer,
  Snowballer, Mortar and DJ Booth, 34 levels in all, with Roblox's face and gear that grows per level. Their five skins were redrawn to
  fit. Farm and Military Base are unchanged. Checked in Studio on PC with saving off: levels 1 and 5 in a match (shooting, throwing,
  dancing, the skins), the inventory and the shop. Not tried: levels 2 to 4 in a match, a phone.
- **Bigger Infinite pictures:** the camera fit the wings too, so the character was half as big as on other towers. Now it is about the same
  size everywhere. Checked in the inventory, shop and hotbar on PC, and the inventory at phone size.
- **Inventory on phones, and a BACK button that stands out:** on a phone the picked tower's buttons were 26 to 30 px tall, now 42 to 44.
  BACK was dark on dark and in another corner on the profile; now it is large, pink and always top left, and a shop page opened from
  the inventory returns there. Checked in Studio at 734 x 372 and on PC. Not tried: a real phone, a gamepad.
- **The match enter screen shows each player's profile:** their picture, border and effect, moving, instead of their first tower. It
  never did, because only the owner's client knew what they wear; now the server shares it as the attribute `Profile`. Checked alone in
  a Studio match with saving off. Not tried: several players, a phone.
- **New models for the three Infinite towers** ([Models and effects](SHOP.md#models-and-effects)): hooded, winged characters with Roblox's
  face, five looks each, with wings and effects that grow per level. They replace the placeholders, and their cards show them too.
  Checked in a Studio match with saving off: placing, upgrading to level 5, shooting, throwing, 60 FPS on PC. Not tried: levels 2 to
  4 in a match, the shop and inventory, a phone, many players' Infinites at once.
- **The player's card in the lobby** ([Profile](PROFILE.md)) replaces the PROFILE button: what they wear, their name, level and XP bar, at the
  top left. SHOP, TOWERS and DAILY are now one row under it, with SKILLS below.
- **Admin panel on phones** ([The panel](ADMIN.md#the-panel)): the top row is clear of Roblox's buttons and the notch, and a player's
  page fits the screen. The ADMIN button no longer covers menu titles, or the wave bar in a match on a phone. All checked in
  Studio at 1538 x 866 and on a simulated iPhone 14, with saving off. Not tried: a real phone, a tablet, a gamepad.
- **Profile screen** ([Profile and leaderboards](PROFILE.md)): 15 pictures, 10 borders and 10 effects to collect from VIP, daily
  rewards and playing; wins, losses, favorite towers, lifetime counts and the last six matches. New saved root `Profile`. Checked in
  Studio on PC with saving off. Not tried: a won or endless match, a party, a phone, a gamepad, a published server.
- **Leaderboards in the lobby** ([The boards](PROFILE.md#the-boards)): highest level and best run, kept by Scribe.
- **Fixed**: `Shared.ReadOnly` blocked connecting to Scribe's client events (`OnLeaderboard` and three more).
- **Infinite towers have their own place and sell sounds** ([Sounds and art](SOUNDS_AND_ART.md#sound-effects)), heard by everyone near.
  `TowerService` sends `TDEffect` kinds `PlacedInfinite` and `SoldInfinite`. Checked in a Studio match on PC: both play at once,
  and a normal tower keeps its thump. Not heard on a phone or in a published server, and Roblox was still reviewing the audio.
- **Match enter screen** ([Interface](UI.md#the-match-enter-screen)): a rift opens in the travel tunnel, the camera flies over the map, its name and
  the party's cards land, then DEFEND! New: `Client.TowerDefense.MatchIntro`, `UILoader.MatchIntro`, `Intro` on a map. The
  first countdown is now 30 seconds. Checked in Studio on PC. Not tried: a real party, a real teleport, a phone, a gamepad.
- **Admin panel and commands** ([Admin tools](ADMIN.md)): look up any player by user id or username, see and change their save,
  ban, kick, message, go to or bring them, on any server. Cmdr now opens with F2: the server had it, but no client ever started
  it. 45 commands of the game's own. Match servers now know their own id, so they can be joined. Checked in Studio on PC with
  saving off. Not tried: real bans, offline saves, anything between servers, a phone.
- **Glitch replaces the Ghost, and the Summoner has a new look** ([Enemies](ENEMIES.md)). Glitch keeps the Ghost's camo, health, speed
  and wave, is see-through to show its camo, and has moving effects (new: `Visuals.GlitchFx`). The Summoner is a coach with a megaphone instead of a witch,
  because the owner doesn't want it to look like magic. The enemy Id `Ghost` is now `Glitch`. Checked in a Studio
  match on PC: both models, the effects and the death, 60 fps with 40 Glitches at once. Not tried on a phone or in a published server.
- **Daily rewards** ([Daily rewards](DAILY.md)): 28 days of Coins, shards, boosts, five skins and two towers that are never sold,
  Sunkeeper (day 7) and Moon Reaper (day 28). The menu opens by itself when a reward is waiting and closes after the claim.
  Checked in Studio on PC with saving off: claims, reveals, the pop-up, a worn skin, and both towers in a match. Not tried:
  a phone, a gamepad, a published server.
- **Boosts add up**: a daily 2X with the matching pass makes 3X, not 4X.
- **Inventory**: Infinite towers come last, and locked ones are wrapped in glowing chains of infinity signs with a padlock.
  The border of a picked card no longer cuts through its slot number.
- **Travel screen redone** ([Interface](UI.md#the-travel-screen)): a colorful flight through a multiverse tunnel with an
  animated infinity symbol. It keeps moving while the match loads.
- **Enemy death sounds** ([Sounds and art](SOUNDS_AND_ART.md#enemy-deaths)): every enemy has its own, 15 in all, instead of one
  squish for small and one for big. New packet `TDDeath` says which enemy died. Checked in a Studio match: every enemy plays the
  right one at once, and 40 dying together play 7. Not heard with towers firing, on a phone, or in a published server.
- **New main theme, battle songs and a calm lobby song** ([Match](MATCH.md#music)), in the style of Between Worlds because the owner
  loves that one. Rift Runners and Glitch in the Sky replace Across Every Sky and Hold the Rift in matches. The lobby starts with
  Between Worlds, then plays Between the Stars and Every World At Once. Songs now overlap for a second instead
  of leaving a gap. Checked in Studio: every switch in the lobby and in a match, and a stand-in boss that brings in World Eater and
  gives way again. Not heard in a published server.
- **Pack animation** ([Shop](SHOP.md#pack-animation)): bought Coins and Shards burst out of their bundle and fly into the counter,
  which counts up in a second. Packs bought on the Roblox site or never shown ask to be claimed first, one by one. New:
  `Client.Lobby.PackClaim`, packet `SeenPack`, save field `Unclaimed`. Pass cutscenes now also wait for the loading screen to
  be gone. Checked in Studio on PC with simulated packs: three waiting packs, each claimed on its own with the right totals,
  60 fps. Not tried: a purchase on the Roblox site, a phone, a gamepad.
- **16 new sounds** ([Sounds and art](SOUNDS_AND_ART.md#interface-sounds)): eight for buttons and menus, and eight for unlocking and
  equipping towers, buying Coins and Shards, skills and tower upgrades. Upgrades climb in pitch and end with a bigger sound.
  All of them load in Studio, and nearly all were heard being played by the game there.

- **Pass cutscenes** ([Shop](SHOP.md#pass-cutscenes)): VIP, 2X Coins and 2X XP each have a cutscene and a sound, with confetti and
  fireworks. They also play for passes bought on the Roblox site or given while the player was away, and wait for a pre-roll
  ad to end. New: `Client.Lobby.PassUnlock`, `Client.Lobby.Cutscene` (split out of `InfiniteUnlock`), packet `SeenPass`, save
  field `SeenPasses`. Checked in Studio on PC: all three on joining with an unseen pass, one after another, each marked as seen,
  nothing for passes already seen, and the Infinite cutscene still works. Not tried: a real purchase, a real ad, a phone, a gamepad.
- **[Sounds and art](SOUNDS_AND_ART.md)**: the music and sounds can be played in these docs, next to the SVG drawings.
- **Infinite unlock cutscene** ([Shop](SHOP.md#unlock-cutscene)): shards fill the spinning normal tower, it bursts into its
  Infinite card, and confetti and four fireworks go off with a new 10-second sound. Checked in Studio on PC: a real unlock
  with shards, all three towers, SKIP and CONTINUE, no console errors. Not tried on a real phone or with a gamepad.
- **New win music** ([Match](MATCH.md#music)): a deep hum that swells into the World Eater boss riff, 10 seconds long, replaces
  the first Rift Sealed in the `TDVictory` effect. Checked in Studio with a simulated win.
- **New lobby song** ([Match](MATCH.md#music)): Between Worlds is now dark futuristic trap with a chopped synthetic voice,
  because the first version was not cool enough. Same name and place in `Assets.Sounds.Music.Lobby`, new `SoundId`.

## 2026-12-29

- **Music** ([Match](MATCH.md#music)): six original songs, uploaded to the group. The lobby, matches, boss waves, wins and
  losses each have their own, and they follow the Music slider. Checked solo in Studio with simulated match states: lobby
  loop, song order, wave 10 boss, break, win and loss. Not heard in a real boss fight or a published server.
- **Shop and inventory** ([Shop](SHOP.md)): full-screen SHOP and TOWERS menus with instant previews, search, filters,
  categories and three saved loadouts. Sniper, DJ Booth, Military Base and Minigunner must now be unlocked. The ten Robux
  products and three passes are on sale (2026-12-30), the Starter Pack for 17 Robux.
- **Levels in the inventory**: arrows show a tower's numbers and look at every level.
- **Infinite cards redone** to match the mockup: rays that shoot out one by one, two comets racing around the edge, rising
  embers and a breathing halo.
- **Featured card redone** to match the mockup, **shards shine** everywhere in the shop and inventory, and VIP, 2X Coins and
  2X XP have new icons. Pass, Coin and shard pictures float when
  their card is hovered, and always in the preview.
- **Moving backgrounds** in every menu, on cards and on panels ([Interface](UI.md#moving-backgrounds)).
- **Infinite towers**: stronger Pyromancer, Minigunner and Snowballer with two powers each and animated cards, unlocked with
  Infinite Shards from bosses and wins. Their characters are placeholders.
- **Skill tree** ([Skill tree](SKILLS.md)): the lobby's SKILLS panel is now a full-screen tree of 48 hexagonal upgrades in
  six branches, with hidden sections behind key upgrades and a neon infinity symbol behind it. Every upgrade works in
  matches, and all can now be bought. Checked solo in Studio at level 0 and at max; parties, gamepad and a real phone
  are not tested.
- **Easier placing** ([Towers](TOWERS.md#placement-and-height)): a tower takes up the rectangle it stands on instead of
  a wide circle, and the preview slides to the closest free spot. The invisible spawn pad no longer blocks building
  under it.
- **Touch controls redone**: drag a tower out of the hotbar or tap a spot. The preview stays put while the camera turns,
  and turning the camera no longer counts as a tap.
- **Easier selecting**: a click or tap near a tower counts, and PC shows an outline first.
- **Interface redrawn in SVG** ([Interface](UI.md)): shard panels, bigger cards with centered characters, names and
  prices, new key badges, and the next level's stats in the tower panel.
- **Smaller on PC**: the hotbar, top bar and tower panel take less of the screen and no longer grow with a wide window.
- **Only bosses are announced ahead of a wave.** Other waves no longer say what is coming.
- **Assets folder reorganized**: `Enemies`, `Towers`, `Units`, `UI`, `Vfx`, `Sounds`. `Assets.TowerDefense` is gone.
- **Phones**: the cash stays visible while a tower is open, and nothing sits under the joystick or jump button.
- **Wave banner removed.** Bosses, cleared waves and rift cards show a short line of text, and "Defend the base" is gone.
- **PC interface** about 12% bigger again: hotbar, top bar, buttons, tower panel and messages.
- **Top bar**: on phones it keeps to the safe area and beside Roblox's buttons, and the cash has
  a fixed place at the top left.
- Checked in playtests with no console errors: placing, selecting and upgrading on PC, and on a simulated iPhone 16
  tapping a card, dragging a tower out, tapping a spot, dragging the preview, PLACE, turning the camera while placing
  and an off-center tap on a tower.

- **New interface, Astral Rift** ([Interface](UI.md)): every game screen rebuilt in an original anime-inspired cosmic
  style, with a universe and stars for each tower. The old UI is in `ServerStorage.OldTowerDefenseUI`.
- **Rift cards** ([Rift cards](RIFTS.md)): after wave 2 and every 4 waves, players vote for one of three cards.
- **Match speed** 1×, 2× and 3×, **AUTO** skip, and **cash for skipping a break** ([Match](MATCH.md)).
- **Combos** ([Towers](TOWERS.md#combos)): Mortar and Sniper shatter frozen enemies and ignite burning ones.
- **Tower scores**, the top tower on the results screen, and a **saved record** for waves cleared.
- **Endless mode** after winning.
- **Balance**: smaller first four waves. Pyromancer range 7–13 → 10–14, Snowballer 7–15 → 10–16, both with more damage
  from level 2 or 3. Mortar damage 8/10/12/20 → 12/20/36/75. Warlord armor 5 → 3 and health 350 → 300. In simulated
  matches, mixed defenses went from losing around wave 10 to often winning.
- **Documented** what was in the place but not here: Sniper, Troll, Summoner, Broodmother, Overlord, the win at wave 30
  and the next-wave line.
- Checked in solo playtests with no console errors, and every script compiles. Not checked: [Next steps](NEXT_STEPS.md).

## 2026-12-28

- **Pyromancer is a continuous splash flame** ([Towers](TOWERS.md)). It deals `Damage / Cooldown` per second to
  everything in splash range of its target, instead of a shot every 0.5 s. Any tower can use the new `Continuous`
  field. Checked in a server simulation: it burned down three bunched Runners as they passed.
- **Fixed: picking a tower did nothing.** `Client.TowerDefense.Build` had two functions named `Start`: the one that
  starts placing a tower, and the loader's start-up hook. The hook won, so picking a tower built a second hotbar
  instead of placing. The placing function is now `Build.Begin`. Checked in a playtest: picking from the hotbar
  shows the preview, a placed tower costs cash, and clicking a tower fills its panel.
- **Fixed: `Client.Effects` failed to load.** `Content.Effects.Parts.Template` needed `Assets.Models`, which the
  owner removed. It's now optional, so Effects and UIFeel load again.
- **Towers use the owner's models** ([Towers](TOWERS.md)). The roster is now Pyromancer, Snowballer, Mortar, Farm,
  DJ Booth and Military Base, from `Assets.Towers`, and an upgrade swaps in that level's model. Every stat is in
  the tower's module in `Content.TowerDefense.Towers` (and `Content.TowerDefense.Units`), and none is read from
  attributes. New: `Shared.TowerDefense.Models`, `UnitService` (Hummers), Mortar shells that land after a flight,
  freeze hits, and a doc section on adding a tower. Starting cash is now $350 and wave bonuses are smaller, to fit
  the models' prices.
- **The template's `Main` HUD was removed by the owner.** `Client.Core.UI`, `Core.Notice`, `Core.Tooltip` and
  `Settings.SettingsMenu` now have `IgnoreLoader`, so the loader doesn't wait for `Main` forever. The game has no
  Settings menu, Notice or Tooltip until `Main` is back.
- Checked without a playtest: 0 compile failures, 95 aliased requires resolve, every level's model is found, and
  probes stood the models flush on ground and cliffs.

- **The game** ([Match](MATCH.md), [Towers](TOWERS.md), [Enemies](ENEMIES.md)): a map with a winding path and three
  height levels; seven towers with four levels, targeting modes and abilities; nine enemies with passives and
  abilities; endless waves that grow in size and strength with a boss every 10 waves; cash per kill and per wave;
  the base and game over; HUD, hotbar, placing preview and tower panel; inputs for keyboard, gamepad and touch.
  Checked without a playtest (compiles, aliases resolve, placement and waves probed in Edit mode).
- **Game Template installed** in the "Tower Defense" place: 12 items added, none kept. Saved data uses the DataStore
  `TowerDefenseData`. Checked without a playtest: every script compiles and all 58 aliased requires resolve.
- **Docs started**: this folder.
