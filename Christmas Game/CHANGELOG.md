# Changelog

Every change, newest first.

## 2026-12-14

- **Loading cars after the tutorial** ([Tutorial](TUTORIAL.md#after-the-tutorial-next-steps)): while a paid order
  waits and no Lot Worker is hired, the card reads **Load order #N onto its car** with its time left, and the arrows
  point at the tree, then at its car (`snapshot.Loading`). The end-of-tutorial toast says you still carry trees.
  EVENTS warns first when orders wait ("Press it again to go").
- **Move tree is on F** ([Trees](TREES.md#planting)): held 0.8 s within 6 studs, so E is only "Carry to car". A wrong
  tree at a car says "Press Q to put it back".
- **Tutorial cash**: the Parking top-up also covers the 15 trees of the next goal (cheapest Medium × 15, about $450).
- **Rating messages** compare with the level before: "rated 2 stars! +56% customers and +9% budgets", with a tip
  for the weakest part. A drop says "dropped to". None during the tutorial.
- **Staged unlocks**: SHOP appears after the first sale after the tutorial, EVENTS 3 minutes later (lots that finish
  the tutorial from now on).
- **Tutorial arrows** inside Manage are smaller and come from below; "Put out 15 trees" points at a tree's **+** and
  PLACE ORDER, not Close. No arrow over a shop popup.
- **Boost badges** without a timer are labelled: INSTANT, BUFFS.
- **Advent calendar** ([Quests](QUESTS.md#ui)): only today's door opens; a missed day shows MISSED.
- **Group reward** ([Shop](SHOP.md#group-reward)): members of the game's group earn +5% forever; a join screen and a
  +5% GROUP tile for non-members.
- **Starter Bundle** ([Shop](SHOP.md#starter-bundle)): 15 Robux for $20,000 and 30 min of 2x Cash, offered for 5 hours
  after the tutorial ("INSANE DEAL!"), with a countdown tile.
- **Instant Delivery popup** 5 minutes after the tutorial, saying how much waiting it saves.
- **Polish**: HQ requirements short (have/need) so they fit; "Instant Delivery: the truck leaves as soon as you order"
  instead of "Arrives within 01:00"; "Placed 1 medium tree"; one toast while the area banner or delivery timer shows;
  customer bubbles don't overlap; Treesmas pager counts 1 / 11 and the Star page says STAR; the Mission tab explains
  how to light the Star and dims the world more; tier tags are outlined, not button-like; Co-op SURE? keeps its size;
  "Just you" uses the panel font; cash only rolls when its length stays the same; empty rating stars are outlines.

- **Next steps after the tutorial** ([Tutorial](TUTORIAL.md#after-the-tutorial-next-steps)): the objective card keeps
  leading: claim the daily reward, put out 15 trees, hire a Lot Worker, upgrade the HQ, then the current quest.
- **Orders that leave say so** ([Customers](CUSTOMERS.md#a-tree-customers-visit)): "Order #N waited too long and
  left: refunded $X." and a patience bar plus "leaves in M:SS" on each order card.
- **Daily Rewards opens by itself** on the first join each day and after the tutorial; the quest toast says REWARDS
  ([Quests](QUESTS.md#ui)).
- **Arriving on a lot**: the character starts inside the gate facing in, the camera looks over them into the lot.
- **Manage window** hides the bottom bar and the order, offer and delivery cards while open.
- **Carrying and placing** ([Trees](TREES.md#planting)): the carried tree fades when the camera is inside it, the
  ghost's outline shows through trees, and a line over the bar says why PLACE is grey.
- **Toasts**: 2 at once (1 on phones), the rest queue. "No trees of that kind left in the bay" no longer follows your
  own FILL or last planted tree.
- **Cold staff** ([Staff](STAFF.md)): the toast says how to help (Cold resistance, Sheltered Campfire); a cold
  employee's BREAK reads WARM UP.
- **Treesmas Elf dialog** ([Treesmas](TREESMAS.md#the-treesmas-elf)): bigger text, scales with the screen, sits above
  DECORATE / MANAGE.
- **Night is lighter** (`Client.TreeLot.Weather`): night brightness ×0.88 (was ×0.69), exposure +0.04 (was −0.18), a
  lighter blue outdoor ambient and almost no grade darkening.

## 2026-12-13

- **ADMIN side tile** ([Admin tools](ADMIN.md)): admins get a tile in the side menu that opens the Cmdr bar, for
  phones and tablets. The server gives the tile's script (`ServerStorage.AdminTools`) only to admins.
- **Admin Panel and test commands** ([Admin tools](ADMIN.md)). `adminpanel` gives an admin a panel (kept in
  ServerStorage) to unlock or set anything on their lot: areas, levels, extras, signs, the bird house, plus quick
  actions. New commands: `maxlot`, `spawncars`, `spawnwalkins`, `spawnbus`, `skiptutorial`, `newday`, `truck`,
  `setcash`, `setrating`, `addserved`, `sethq`.
- **Fix: customers gave up at once at the Winter Market (HQ 4).** Its register spots are on a porch 0.7 studs up,
  and paths were computed from the customer's root, which found no path there, so every customer walking from the
  line to a register said "I've waited long enough!" and left. `Npc.WalkTo` now paths from just above the feet.
- **Fix: players stayed invisible after closing Treesmas.** The hidden-parts list was a weak table and lost parts;
  it is a normal table now, every character is shown again on close, and turning the Treesmas screen off any way
  restores the world.
- **Birds only on the bird laptop.** The Birds tab is gone from Manage; the bird house laptop is the only bird menu.
  The FREE first turkey hint points at the laptop.
- **Tutorial says why.** Pressing something the tutorial doesn't allow yet (grayed Manage buttons, or an action the
  server refuses) shows "Not yet! Finish the tutorial first. Now: <step>." at most once every 1.5 s.
- **Shop:** pass icons (Instant Delivery, Candy Cane) are round; the cash pack icons are smaller so they no longer
  run into the pack names and tags.
- **Boost tray icons:** 2x CASH shows the green rising arrow and INSTANT DELIVERY the red truck (Shop cards keep the
  product icons).
- **Weather row colors** match the rating's: green when an effect helps, red when it hurts, muted when normal.
- **Fix: toasts no longer highlight digits inside player names** ("Dragon99"); only standalone numbers are gold.
- **Fix: placement bar buttons out of place** (tutorial and normal play). Button art didn't follow padding changes, so
  it hung off the side of ROTATE and other buttons when their key badge showed or hid; it now redraws on padding
  changes. The carry bar sizes itself to its buttons instead of a fixed 734 px, and the boost timers step up above a
  carry or Decorate bar that would cover them. See [UI](UI.md#action-buttons-and-key-hints).
- **Fix: tree placement.** A half-finished change had broken planting and moving trees everywhere, tutorial
  included: the ghost was always red (it read a `TreeBoxes` list the server never sends), the server's check called
  a missing `Plot.TreeBlocked`, and every tree's placement radius used a missing `Trees.PLACEMENT_RADIUS_SCALE` (also
  erroring when customers picked trees). All three are back; the ghost is green where the server allows a tree. See
  [Plot](PLOT.md#where-trees-may-stand).
- **Fix: carry and Decorate bars** lay their buttons out from their words in design px, so every word and key fits
  on any screen size. See [UI](UI.md#action-buttons-and-key-hints).
- **Icons match the game's art.** The icon set was redrawn in a soft glossy style: color-matched edges instead of
  the thick dark outline, stronger gradients and shine, a soft green shadow. Arrows, settings, check and X are
  unchanged. See [UI](UI.md).
- **Real pass and product icons** everywhere a Robux item shows (Shop cards, boost tray), and the game's green
  bills are the only cash icon.
- **Birds unlock with the Back Lot.** Buying the first expansion shows BIRDS UNLOCKED and points at a FREE first
  turkey. The tutorial no longer has a turkey step (its bonus is now $3,200). See [Turkeys](TURKEYS.md#unlocking).
- **Cartoony icons.** Every icon in the game is now a bright full-color cartoony icon (117 drawings on two sheets)
  instead of the white solid ones, and each name has its own picture. Icons are no longer tinted; off states show a
  light dim. See [UI](UI.md).
- **Tutorial:** Settings and Co-op stay on screen from the start, and only Shop, Events and Rewards get the unlock
  show at the end; the rest simply comes back. See [Tutorial](TUTORIAL.md#the-unlock-show).
- **Tutorial unlock show.** When the tutorial ends, every piece it hid gets its own reveal: it pops up big over
  spinning gold sunbursts with "SHOP UNLOCKED!" and sparkles, shakes, and flies home with a sparkle trail and a gold
  ring. Covers the side tiles, DECORATE and every HUD row. The right tiles come back (REWARDS, not the old DAILY). See
  [Tutorial](TUTORIAL.md#the-unlock-show).
- **Fix:** boost badges no longer twitch during the tutorial (the tray respects the tutorial's hold).
- **Fix:** the tutorial arrow moves on as soon as you buy, hire or place an order (about 0.1 s).
- **Fix:** the carry bar fits the screen again (worded buttons no longer grow with their art). See
  [UI](UI.md#action-buttons-and-key-hints).
- **Settings icon** redrawn in the cartoony icon preview (not in the game yet).
- **Tutorial.** A new lot walks you through ordering 5 trees (fast truck), putting them out, selling 3 trees, and
  buying a turkey, parking tier 2 and a cashier, with gold arrows on screen and over the lot and an objective card.
  Everything that isn't needed is hidden or grayed out, and the server refuses unsafe actions. Once per lot, shared
  by co-op partners, survives rejoining. When it ends, the side tiles shake and fly into place. See
  [Tutorial](TUTORIAL.md).
- **Funnels.** Onboarding follows the tutorial's steps; the Robux shop funnel ends with Purchase Completed and
  Purchase Processed. See [Tutorial](TUTORIAL.md#funnels).
- **Instant Delivery:** an empty truck run waiting for its slot ends early when an order comes in, so the truck
  leaves at once.
- **Customers on an empty lot** no longer say "Ooh, look at them all"; they wonder where the trees are. See
  [Customers](CUSTOMERS.md#what-customers-say-when-they-arrive).
- **Instant Delivery in co-op:** an order placed while the truck is on its way in rides on that truck. See
  [Supply](SUPPLY.md).
- **Boost popups** don't play when you join or load a lot (6 s settling time).
- **Cash popups** only for your own actions, never staff or partners (tied to the action's own thread).
- **Fix:** starting the lot you're already on no longer closes it under you, and reopening a lot that is still
  closing waits for it to close first.
- **Cash popups everywhere.** Any money a player earns by doing something shows the cash pile flying into the
  counter: small for sales, tips and deliveries, full for claimed rewards. See [UI](UI.md#cash-popups).
- **Cars and side parking.** Cars going to side spaces (parking tiers 5-9) now drive down the side driveway instead
  of through the middle of the lot. See [Vehicles](VEHICLES.md#side-parking).
- **Loading screen.** A quick one with the game icon, a tip and a progress bar. See [UI](UI.md#loading-screen).
- **Co-op servers.** Co-op lots run on reserved servers instead of public ones: starting one teleports you there and
  you land on the lot without picking a plot; partners and invited friends follow by the server's access code; a
  co-op lot on a public server moves when a friend accepts. See
  [Lots and saves](LOTS_AND_SAVES.md#co-op-servers). Not testable in Studio.
- **Boost popup.** A boost starting (2x Cash, Instant Delivery, an ad) pops its icon up mid-screen with its name
  and timer, shakes for a second, then flies down to its badge, shrinking. Adding time to a running boost shows the time added ("+3:00") and merges the popup into its badge
  (the badge stays, swells and flashes) instead of hiding it. See [UI](UI.md#boost-popup).
- **Candy Cane trees** stand with the bow to the front and the hook in profile. The shop's Candy Cane card uses the
  pass icon. In the supplier, a locked Candy Cane shows the tree under a lock and clicking it opens the purchase.
  See [Trees](TREES.md#candy-cane-trees).
- **Doghouse raccoon pays out.** Searching the maze doghouse is free; escaping to the exit while it chases you
  pays +$5,000: a pile of cash pops up with a little confetti and flies bill by bill into your
  cash counter; getting caught costs nothing. Buying a maze skip readies the
  doghouse again too. See [Areas](AREAS.md#cafe-and-corn-maze).
- **Cash purchases fly into your cash.** Buying a Stack, Bag or Vault of Cash shows the same cash pile as the
  raccoon reward, flying into the shop's cash pill (or the HUD counter). See [Shop](SHOP.md).
- **Confetti on every Robux purchase**, shop open or not. See [Shop](SHOP.md).
- **Dialogue:** a question you've asked disappears from the replies.
- **Clean screen in the corn maze.** Inside the maze every other screen is hidden (toasts still show, chat stays);
  only a "CORN MAZE · Find the exit" bar shows at the top. After you search the doghouse, a red bar says the
  raccoon is out, then how many studs away it is, beating faster as it gets close. See
  [Areas](AREAS.md#corn-maze-screen).
- **Talking to NPCs.** The Treesmas Elf and Maze Guide card is in the game's look, types its lines out (click to
  show all), numbers its replies (keys 1-4), and ends when you walk away (16 studs), press Bye or X, or press Escape.
  The NPC's Talk prompt hides while you talk. See [Areas](AREAS.md#talking-to-npcs).
- **Smoother corn maze.** The maze interior stays loaded (no streaming burst when you walk in); coming out, the server
  streams your lot back in before moving you; the screen dips dark around both teleports. See
  [Areas](AREAS.md#talking-to-npcs).
- **Camera occlusion back to Zoom.** Invisicam was tried and turned off again on request.
- **Trees checked.** No change needed: 100 extra trees cost about 0.4 ms CPU and 1 ms GPU. See
  [Performance](PERFORMANCE.md#trees).
- **Treesmas opens at the tree.** EVENTS moves you onto your plot's tree spot and opens ORNAMENTS; walking onto the
  spot opens ORNAMENTS too (it used to open MISSION). It closes only when you walk off the spot or press X. See
  [Treesmas](TREESMAS.md#opening-it).
- **Malware removed.** A Creator Store money model in ServerStorage (`GFX_Money`) carried a Studio-only fake
  "recovery" window that asks you to run a backdoor command. It never ran; it is deleted and every other script is
  clean. See [Security](SECURITY.md#malware-check-2026-12-12).
- **Less lag.** The weather no longer writes `Lighting.ClockTime` every frame (each write redoes the lighting; this made
  the camera stutter), far plots stream out (`StreamingTargetRadius` 400), and analytics batches every 2 minutes with a
  lower cap. See [Performance](PERFORMANCE.md).
- **Plots side by side, facing each other across the road.** One plot per road piece (Offsets 160 / 320 / 480), with
  Lot2 and Lot4 turned 180°, so all four share the one road. Plot copies can now be turned (`Turn`). Every plot has its
  own plaza, so the systems that looked for one copy at the top of Workspace now use the player's own plot: the
  Treesmas tree, the corn maze entrance (fixes the Customers and Staff modules failing to load), the elf and maze
  guide, the Advent calendar and the leaderboards. See [Plot](PLOT.md#one-plot-template).
- **Turned plots line up with the road.** Lot1's `Centre` was 27 instead of 27.25 (the middle of its road piece), so
  Lot2 and Lot4 sat half a stud off and left a gap. Each plot's snow now covers exactly one 160-stud road piece.
- **Four plots work.** Lot2, Lot3 and Lot4 all had the same `Offset`, so they were built on top of each other and
  only two plots could be used. They now sit in a row (Lot3 at 590.5, Lot4 at 885.75), the border fence's right end
  and side walls moved out past Lot4, and the baseplate shifted under it. The plot picker no longer breaks on a plot
  that hasn't streamed in: the server stamps each plot's `ViewFocus` / `ViewToRoad`. See [Plot](PLOT.md#one-plot-template).
- **Candy Cane pass and Corn Maze Skip are on sale.** Made on Roblox (pass 2120596950 for 199 Robux, product
  3744651154 for 15 Robux) and their ids put in `Content.TreeLot.Shop`. See [Shop](SHOP.md#the-products-on-roblox).
- **New shop icons.** 3D icons for every pass and product, uploaded to Roblox.

## 2026-12-11

- **Admin `weather` command.** `weather <player> "<name>"` sets the weather on that player's lot right away (Snow,
  Snowstorm, Blizzard, Hail, Windy, Clear Skies, Christmas Eve or Christmas!), through `Plot.SetWeather`. Used to fill
  a lot with cars for the new game icon and thumbnails.
- **Fixed: EVENTS showed the lot instead of the tree.** The tree was rebuilt as `workspace.Treesmas.Tree` (ornaments in
  `QuestOrder`), so the camera found no ornaments, and the view circle stopped opening the view. Both now find the
  tree with `Content.TreeLot.Treesmas.Place()`, wait for ornaments that haven't streamed in yet, and the camera
  flies in from the player's view (about 1.1 s, arcing up) before gliding between ornaments as before.
- **Treesmas goals match the Quests window.** MISSION goals and the ornament list in BUFFS use the Quests rows: icon
  tile, bar and count, tier pill, and LOCKED / percent / DONE.
- **Menus close with animation, and Settings animates too.** Closing a window (or the Treesmas view) shrinks and
  fades it out; the Settings window now pops open and fades closed like the others. See
  [UI](UI.md#opening-animations).
- **Fixed: the game would not start.** The Calendar model moved into `workspace.Treesmas`, and the Advent calendar
  waited for it at `workspace.Calendar`, holding up every module after it. It now finds the calendar wherever it is,
  on its own thread, so it can never hold up loading.
- **Advent calendar matches the game.** It opens in the game's window (snow cap, holly, cash chip, red X) with the
  Daily Rewards day cards: ready days in green and gold, opened days checked, later days locked, the finale in red.
  The old loose scripts became `Systems.TreeLot.Advent` / `Client.TreeLot.Advent` with `Packets.Lot.Advent`; the
  old copies are disabled in `ServerStorage.TeamCodeBackup_2026_12_11`. See [Areas](AREAS.md#advent-calendar).
- **Menus open with animation.** Windows pop open with a small bounce, HUD pieces grow in, and the Treesmas view's
  pieces pop in one after another (also on a tab switch). See [UI](UI.md#opening-animations).
- **Cash rolls and fits.** Header cash chips and the HUD's CASH roll to each new amount (NumberSpinner). Header chips
  shorten a million and up ($1.67M) so they no longer wrap.
- **HIDE animates.** The burger's lines cross into an X; the side tiles shrink and spin away, and pop back in order.
- **Fixed: Treesmas BUFFS and MISSION rows had their rounded edge cut off.**
- **New Treesmas view in the game's style.** The plaza Christmas tree's ornaments, buffs and Mission Treesmas now
  open in a view with the game's look (pine panels, gold edges, cream cards, Fredoka and Nunito), with the camera
  flying to each ornament. A new **EVENTS** side tile opens it. Locked ornaments show a gold "?". See
  [Treesmas](TREESMAS.md).
- **Older team scripts rewritten as modules.** The ornament code, café order, corn maze entrance and camera, and the
  maze raccoon now live in `Systems.TreeLot` / `Client.TreeLot` modules using `Packets.Lot` instead of loose scripts
  and RemoteEvents. The old copies are disabled in `ServerStorage.TeamCodeBackup_2026_12_11`.
- **Deeper Pockets works on budgets.** Each level now makes customers bring 25% more money (was +$150).
- **High Demand is easier to read.** The HUD's list shows one tree a row with its name and size instead of three
  small pictures that were cut off.
- **Key numbers stand out.** Money, counts, percents, order numbers and times in toasts and weather effects are bold gold.
- **Fixed: key hint over PUT BACK.** The carry bar's Q hint now sits in its own space at the button's right.
- **Fixed: Birds page title over the TURKEYS / GEESE picker.**

## 2026-12-08

- **Pumpkins have their own Order tab.** The Pumpkin Patch's menu now starts with **Order** (PUMPKIN SUPPLIER),
  which lists only pumpkins; the Tree Lot's supplier lists only trees. Pumpkins still go only on the patch ground.
- **Fixed: lot workers walking around the outside of the plot.** Loading a car, they now cross the gate in a
  straight line and step inside before routing back, so they no longer take the long way round on the sidewalk.
  Stocking, they stand on the plot side of the free spot (`standBeside`) and set the tree down instead of
  getting stuck trying to reach a point off the land.
- **Instant Delivery truck starts near the lot.** It used to drive the whole road (20 s or more); it now appears
  45 studs up the road and parks at the bays in about 7 s.

## 2026-12-04

- **Fixed: customers frozen by their reserved tree.** Only one customer walks into the line at a time. If that
  walk never finished, or a customer in line disappeared, everyone behind them stood by their tree for good. The
  lock now comes off after 20 s, gone customers are dropped from the line, and a customer whose visit ends early is
  always sent off. Customers also carry a `Stage` attribute for debugging.
- **Fixed: lot workers standing still.** NPCs could sit on the Sheltered Campfire bench by brushing it and never
  get up; now only a break sits them there, and they always stand up after. A walk with no route steps them clear
  instead of leaving them frozen. With the line moving again, cashiers and workers get orders to work on.

- **Marketing is a Manage tab.** WHOLE LOT › Marketing is now a page inside the Manage window, styled like the
  other tabs (title, cream page, side rail), instead of a separate window opened over it. ADS / SIGNS sits beside the
  title; the boost banner and cards scroll together. The old `Lot.Marketing` window is gone.
- **Analytics: Your lot now is back.** Under the chart: rating, trees on display, lot appeal, appeal price boost,
  decor tip chance, line patience, car wait patience, and customers served · walked out (all time).
- **Extras are now Improvements** (the heading in Upgrades; the content key is still `Extras`).
- **Player upgrades are now Perks.** The switch reads LAND / PERKS, cards say "PERK · 1 OF 3", and WHOLE LOT's tab
  is Perks ("Perks for your plot").

- **One place to manage the lot.** The Lot Manager is now the **Manage** window, opened by MANAGE at the bottom
  (it shows the area you're in) or the supply computer. A row of chips picks the area: Tree Lot, Pumpkin Patch and
  WHOLE LOT (any new area adds its own chip). An open area shows its tabs, with **Order** (Supplier and Catalog) as
  the Tree Lot's first tab. A **locked area** shows a card instead of tabs: its picture, what it does, each
  requirement ticked or crossed (cash included) and an OPEN / LOCKED button with the price. WHOLE LOT has the
  plot-wide upgrades and **Marketing**, which opens over the window and goes back to it when closed.
- **Fewer buttons.** The UPGRADES side tile and the bottom MARKETING tile are gone (both live in Manage now), and
  QUESTS and DAILY are one **REWARDS** tile with a QUESTS / DAILY switch in each panel. The side menu is HIDE and
  SETTINGS, SHOP and REWARDS, then CO-OP.

- **Express Delivery is now Instant Delivery.** Same pass (149 R$, same id). Instead of trucks coming twice as often,
  the truck heads out the moment an order is placed. It still drives in from the road, backs up to the bays and unloads
  with the usual animations, so the delivery timer shows just the drive. The order toast says "Instant Delivery: the
  truck is on its way!". The shop card, boost badge, admin `boost ... express` command and toasts use the new name.
- **Top stack follows the bottom buttons.** The Now entering banner, the delivery timer and the toasts are centered
  over the MARKETING / DECORATE buttons instead of the gap between the orders column and the HUD.

- **Settings no longer breaks the main menu.** Opening Settings from the plot picker or Your tree lots used to
  close that screen for good, leaving an empty screen. Settings now opens over the menu and gives it back when it
  closes (`Menus.SetOverlay`); the same goes for Settings opened over a lot window.

- **The Cafe is gone.** Its area, server module, drinks menu, recipe screen, remotes, building (`Lot1.Cafe`) and
  path were removed; customers no longer stop for a drink on their way in. That detour was keeping customers from
  reaching the pay line after reserving a tree. Checked: customers reserve, line up and pay. A copy is in
  `ServerStorage.CafeBackup_2026_12_04` (doesn't run); old saves that unlocked it still load.

- **UI fixes from playtest feedback (2).**
  - **Plot picker:** "PLOT 1 OF 2 · ..." sits inside the title card, so the title no longer covers it on big screens.
  - **Co-op lots** in Your tree lots show a green ONLINE or grey OFFLINE pill at the start of the line under the name.
  - **Side tiles** are two columns: HIDE and SETTINGS, SHOP and UPGRADES, QUESTS and DAILY, then CO-OP.
  - **Employees:** no LOOK button; BREAK and FIRE share the row.
  - **YOUR RATING** opens beside the HUD instead of over it.
  - **Delivery arriving** no longer has the misplaced art edge behind it.
  - **Toasts** are smaller (34 px). A new day is one toast ("Day 5 begins!  Snow · 3 high-demand trees") instead
    of separate day, weather and High Demand toasts.
  - **Top stack:** the Now entering banner, the delivery timer and the toasts are one column in that order. When one
    goes away the others slide up into its place. The banner is shorter (72 px) and now scales with the screen like
    everything else, so there's no big gap under it.

- **Closer to the Figma designs.**
  - **Marketing:** ad and sign tiles show what they do in caps ("+25% CUSTOMERS · +6% WALK-INS"), how long they last
    and a clear button (RUN AD, ADD TIME, LOCKED, FULL, BUY, OWNED); the top shows TOTAL BOOST NOW and each running ad
    with its time left.
  - **Birds:** Your flock and Offer settings are two cards side by side. Gold Turkeys sort first on a gold row, and
    turkeys, geese and gold turkeys have different tile colors. Each row shows its age and a bar to the next age.
  - **Analytics:** a board with today's tiles and the change from yesterday, earnings by hour and best sellers. The
    server now keeps earnings per in-game hour.
  - **Decorate:** pill buttons in a row like the Carry bar, a gold caption, and a hint when nothing is stored.
  - **Staff card:** shows the level ("CASHIER · LV 3") and a softer blue cold meter.
  - **Toasts:** gold edges; "+n more" has a dashed gold border. **Now entering** shows at the top with the toasts.
  - **Settings:** rows are no longer cut off at the left and bottom; bigger tab labels.
  - **Quests:** a bigger, green timer clock. The area action button's label is the same size as DECORATE.
  - Catalog ability lines drop the part in brackets (the tooltip keeps it).

- **Playtest fixes.**
  - **Customers and tree / decor orders work again.** They stopped with `attempt to call a nil value` because the
    running copy of `Content.TreeLot.Trees` had no `Trees.Available`. The saved Trees module has it; the playtest was
    started before that version was in. Checked: a Pine order and a Hay Bale order both went through and customers came.
  - **Hiring is its own screen** (Figma): Your team with HIRE STAFF, and Hire staff with a back arrow. Hire buttons
    show a full-size icon beside the words.
  - **Birds:** the flock fills the page, three birds to a row; offer settings open from OFFER SETTINGS with a back
    arrow instead of always showing.
  - **No MY LOTS button** in the Lot Manager.
  - **Decorate:** ROTATE, PICK UP and DONE are shorter (60 px).
  - **Co-op hover:** INVITE FRIENDS (and the window's other buttons) grow from their center; the online friends'
    INVITE buttons now grow on hover; teammate and friend rows are only rebuilt when they change, so a hovered
    invite button stays hovered.

- **UI fixes from playtest feedback.**
  - **HIDE** is now the first side tile, at the very top.
  - **Birds:** bird rows no longer overlap. Each row is the name, the info line and a full-width SELL; with an
    offer, the amount and ACCEPT / DECLINE (half width each) take the place of SELL.
  - **Can't afford = red.** Price buttons you can't pay for yet are red instead of grey (Lot Manager, cart, Marketing).
  - **Icon gaps and long labels.** Button icons sit 8 px from the words (11 for cash, e.g. REVENUE), and text
    shrinks to fit, so BACK TO WORK stays inside the staff card's button.
  - **Decorate** is a strip at the bottom middle with items scrolling sideways, instead of a tall panel at the top.
  - **Boosts / effects** on touch screens line up with the HUD's real edge, the offers stop above them and they draw
    under windows, so they no longer cover frames.
  - **Quests:** the `0 / 30` count sits right after the bar on every quest.
  - **Shadows:** windows, panels, side tiles and cards cast a soft `UIShadow`, like in Figma.

- **Screens matched to Figma (two passes).** Every screen, menu and popup was compared with the Figma renders and
  restyled to match:
  - **Plot picker:** a small dark title card ("Choose your plot", `PLOT 1 OF 2 · NORTH SIDE OF THE ROAD`), round dark
    arrows with gold chevrons, page dots (the current one a gold pill) and a green SELECT THIS PLOT button.
  - **Lots panel:** flat dark header (no sheen), PLAY with a plus on the top lot and a chevron on the others, the code
    hidden from the card, and the round-badge popup (JOIN, NAME, LEAVE and error looks; sentence-case titles).
  - **Lot Manager:** Fredoka title and gold info line in the header ("Supply Shop · ORDERS COME ON THE NEXT TRUCK",
    "Lot Manager", "Upgrades"); "Hire staff" with an `n OF cap HIRED` pill; title-case upgrade cards; Birds shows
    the flock and the offer settings side by side; the cart is dark with a gold total.
  - **Locked upgrade cards** stay cream with a small lock badge; only the button greys out.
  - **Carry bar:** one centered gold line (`MOVING Species · size`, `CARRYING ...`) over four colored buttons.
  - **Popups:** the co-op invite ("Duo Invite", red gift badge, NO THANKS / ACCEPT), the "Now entering" banner (a
    dark pill with a gold edge, snow cap and the area's round tile), YOUR RATING (star rows, no numbers) and the
    staff card (name, gold role, a checked status line, the cold meter and a red WARM UP).
  - **Settings:** larger row labels and values.
- **Button icons sit beside the words.** Buttons tagged `CenterIcon` keep their icon just left of the centered text,
  so icon and words are centered together like in Figma (`Content.Icons`, UI.md "Button icons").
- **Figma art.** Buttons, side and action tiles, the delivery pill, tabs, chips, toasts and cards now wear the
  static art from the Figma redesign (bevels, shadows and strokes), exported at 1.5x with the text hidden. Text,
  icons, bars and counts are still drawn live by the code (`Client.TreeLot.Art`, UI.md "Figma art").
- **Fixed: Marketing overlap.** TV ADS wrapped under the SIGNS heading; ad and sign cards are now a third of the
  list's width each, three to a row, and each grid grows with its rows.
- **LAND / PLAYER switch.** The open page's button is the green Figma tab, the other the plain button.
- **Fixed: Daily timer.** "Next reward in" shows hours (7:53:01) instead of minutes past 60 (477:50).
- **Toasts fit their text.** A toast's width is measured from its message, so the art behind it sits right.

## 2026-12-03

- **Solid icons.** Every icon is now a white solid icon (Heroicons 2 solid, plus tree, turkey, pumpkin, snowflake,
  coffee and wreath drawn to match) on one new sprite sheet; the Lucide line icons are gone.
- **Cash icon.** Money is a pile of green bills everywhere: the HUD cash, the 2x CASH badge and the cash packs.
- **Green main buttons.** The main action color (`Style.Action`) is green; red (`Style.Danger`) is kept for
  decline, cancel, fire, leave, close, alerts and ribbons.
- **Fredoka titles.** Window and page titles and shop prices use Fredoka One.
- **Shop refresh.** 2x CASH has a glass cash badge with a red 2× tag; cash packs show bill piles; EXPRESS DELIVERY
  is blue.
- **Employee level badge.** Each employee card shows `LV n` in a tier color (copper, frost, holly, gold ★,
  cranberry ★).
- **HQ Radio redone.** New radio window with a now playing card, controls, volume slider and playlist; long song
  names wrap to two lines.

- **UPGRADES window trimmed.** The UPGRADES side tile's window shows only the cash, the close button and an
  UPGRADES page across the whole width (no badge, lot name, MY LOTS or tab rail).
- **Fixed: locked OPEN cards.** The lock moved to the card's corner so it no longer covers the text, and what a card
  needs is written out one line each, ticked when met ("HQ 4 (now 1)") instead of the raw rule.
- **Tabs stay button-sized.** The Lot Manager's tab rail no longer stretches its tabs to fill the column.
- **Order panel inset.** YOUR ORDER sits inside the page instead of running into the window's edge.
- **Auto-decline up to +$5,000** over a bird's value (was +$1,000).
- **Employee cards.** Employees is cards three to a row: one per role to hire, one per employee. UPGRADES drops an
  employee's card down to show each stat with its level squares and upgrade button.
- **Offer settings in dollars.** Auto-accept is an offer amount, $1,000 to $10,000; auto-decline is measured from
  the bird's value, -$5,000 to +$1,000, OFF at $0. Both snap to $100. Older share-of-value settings reset to OFF.
- **Choose which ages take offers.** OFFER SETTINGS has a chip per age (Poult to Prize); an age switched off gets no
  offers, so a bird you're growing isn't bothered.
- **No toast for a declined offer.** Auto-declines are quiet; auto-sold is "Auto-sold a turkey for $X!".
- **Area popup.** Shows only when you walk into a different area, and sits under the toasts. Area pictures are flat
  and still: a tree icon for the Tree Lot, an outline pumpkin for the Pumpkin Patch.
- **Smaller menus on computers.** The Lot Manager and Marketing fill 80% of what they did and never exceed their
  design size; phones are unchanged.
- **Upgrades as a grid.** Upgrade cards are three to a row, like Marketing.
- **Fixed: cut-off Analytics.** Lists leave room for their scrollbar, and the TREES / REVENUE buttons are wider.
- **Where you are.** Walking into an area of the plot pops up its picture and name (a turning pine on a green tile:
  TREE LOT). A new tile in the bottom bar, after MARKETING, shows the area you're in and opens its menu: Employees,
  Upgrades, Birds and Analytics, each only for that area (`Client.TreeLot.AreaTracker`).
- **Purchase computer.** The tree lot's `PurchaseComputer` opens BUY STOCK: Tree Supplier and Catalog only.
- **UPGRADES side tile.** Upgrades for the whole lot (Walk Speed) and an OPEN card for each area not open yet. Tree
  Quality, Order Reach and Patient Lines moved to the Tree Lot's menu (Upgrades → PLAYER). Player upgrades have an
  `Area` (none: whole lot).
- **Marketing is for the whole plot.** Signs are saved in `save.Marketing.Signs` (moved from the Tree Lot's extras on
  load) and their models go in `Lot1.Shared`; ads and signs count for every area.
- **Bus stop moved to `Lot1.Shared`.**
- **Lot1 sorted into folders.** Lot1's top level is now `Shared` (parking, paths, posts, snow), `TreeLot` (everything
  for the tree business), `PumpkinPatch`, `Cafe` and `Mall`. Code finds things through `PlotLayout.Find`, so moving
  them between folders needs no code change. The pumpkin patch fence moved from `Fences` into `PumpkinPatch`. See
  [how Lot1 is laid out](PLOT.md#how-lot1-is-laid-out).
- **Cafe area (switched off).** Opens once the tree lot is finished ($100,000); no upgrades or employees, the player
  runs it. The Cafe building and the pumpkin patch now stay hidden until their areas are on and unlocked.
- **Fixed: Lot2's bus stop.** The copied plot now finds its bus stop (`BusStopLot1` inside the copy).
- **Decor checks every folder.** Where decor may stand now counts solids in `TreeLot` and `Shared` too.
- **Areas: room for a pumpkin patch and a mall.** The plot now runs businesses as areas (`Content.Areas`): the Tree
  Lot, the Pumpkin Patch and the Mall (the last two switched off until they are filled in). Each has its own unlock,
  leveled upgrades (tracks), extras and staff cap, described in one file; the Land tab builds their cards and the
  server their purchases (`UnlockArea`, `BuyAreaLevel`, `BuyExtra { Area }`). See [Areas](AREAS.md).
- **Saves per area.** Progress is saved in `save.Areas`. Older saves convert when they load: `save.Land` becomes
  `save.Areas.TreeLot`, and the old table is kept as `save.LandBackup`.
- **Area-aware ShowWhen / HideWhen.** Inside an area's folder, rules name that area's tracks and extras
  (`Size>=2`, `HayMaze`); `TreeLot.Hq>=3` and `PumpkinPatch` (unlocked) work anywhere. An area's folder is hidden
  until it is unlocked.
- **One plot template.** Lot1 is the plot you build; Lot2 is now an empty folder (`CopyOf = "Lot1"`, `Offset`)
  filled with a copy of Lot1 when the server starts, so Lot2 gains the Cafe and pumpkin patch it was missing. The old
  Lot2 is in `ServerStorage.PlotBackup_2026_12_03`.
- **Staff per area.** Roles can have an `Area` and `Needs`; each area has its own staff cap. Other systems give a
  role its work with `Staff.AddJob`; a role without one waits at its area's `StaffSpot`. Unknown roles no longer
  fall into the Lot Worker's job.
- **Decline slider centered on 0%.** OFF is now the 0% spot (the bird's value, with a tick), where the knob rests.
  Left of it the bar is red (decline offers under value), right of it green (up to +15%), and the fill runs from 0% to
  the knob in that color.
- **Auto-decline goes to +15%.** The bird offer decline slider now reads above or below the bird's value, from
  -100% up to +15% (decline offers under 115% of value). `Turkeys.AUTO_DECLINE` is 0–1.15; older settings above that
  count as 115%.
- **Fixed: Analytics groups ran into the chart.** The three new Your lot now rows made the groups taller (196 → 258)
  but the chart stayed at y 208; it now starts at y 270 (template `Analytics`, 582 tall).
- **Tooltip numbers stand out.** Numbers in lot tooltips are bold and colored: money green, minuses red, the rest gold.
- **Cashier Quick checkout buffed.** 0.9 s less a level (was 0.8): 1.5 s per customer at level 5 (was 2).
- **Decor abilities.** Some decor now buffs one thing, capped across the lot: Generous Tippers (tip chance, up to
  +15%), Line Comfort (line patience, up to +50%) and Cozy Wait (patience at the car, up to +50%). The extra patience
  also eases how slow waits are scored, so stars drop less. Catalog tiles have a tooltip with each item's ability;
  Analytics → Your lot now shows the totals.
- **Patient Lines upgrade.** A new player upgrade: +15% line patience a level (3 levels: $3,000, $8,000, $18,000).
  Customers wait longer in line, and slow lines cost fewer Checkout stars.
- **Fixed: tooltips squeezed on phones.** By the right-hand ad badges the tooltip wrapped one letter per line. Its
  width is now measured from the text (up to 260) instead of automatic.
- **Lot Manager tabs fill their column.** The tab rail's list layout stretches the six tabs to its full height
  (`VerticalFlex = Fill`).
- **Fixed: walk-ins lost outside the lot.** Customers stalled in the front gate (pathfinding kept bumping the gate
  posts) and walk-ins with no trees to look at wandered outside the fence. Customers now cross the gate in a straight
  line through its middle; walk-ins walk straight between the gate and the sidewalk and along the middle of the
  sidewalk (`Npc.WalkLine`), and so do passers-by. Looking-around spots stay inside the gate.
- **Offer settings per bird.** Birds → OFFER SETTINGS has a TURKEYS / GEESE picker; each kind keeps its own
  auto-accept and auto-decline (`save.OfferRules = { Turkey = {...}, Goose = {...} }`, `SetOfferRules { Kind, ... }`).
  Older saves' single rule still applies to both until changed.
- **Offer sliders restyled and re-ranged.** Auto-accept reads in green as `+#%` and runs 15%–250% of the bird's value;
  auto-decline reads in red as `-#%`, with a red fill, and runs 0%–150%.

## 2026-12-02

- **Side menu: SETTINGS replaces MENU.** The tiles are now HIDE and SETTINGS, SHOP and QUESTS, DAILY and CO-OP.
  SETTINGS opens the Settings window. My Lots moved to a MY LOTS button in the Lot Manager's header; renaming is the
  pencil there.
- **Bigger Lot Manager.** It's designed at 1060 × 500 and scaled to fill 94% of the screen (`FillScreen`, read by
  `Client.TreeLot.Fit`), instead of a fixed 980 × 410 box.
- **No more custom prices.** The Pricing tab and the `SetPrice` action are gone. Every lot sells at the species' fair
  price (`Trees.TypicalPrice`). The snapshot no longer has `Prices`.
- **Upgrades tab.** Land and Player Upgrades are one tab with a LAND / PLAYER bar.
- **Fixed: hire button text running out of the button** ("STAFF FULL · UPGRADE HQ"). It now says STAFF FULL or
  REGISTERS FULL, and the Employees title says to upgrade the HQ.
- **Marketing window.** The Lot Manager's Marketing tab moved to its own window, opened by a phone tile beside
  DECORATE. It shows each ad and sign with what it adds, plus the lot's total of everything running and owned.
  Running ads show as badges with timers bottom left, next to the boosts. Buying a running ad stacks its time (up to
  15 minutes; the button then says FULL).
- **Bird offer settings.** Birds → OFFER SETTINGS has auto-accept (80–200% of value) and auto-decline (50–120%)
  sliders, off by default and shared by the lot (`save.OfferRules`, `SetOfferRules`). Offers between the two still
  show ACCEPT and DECLINE.
- **Walk-ins carry a bundle to the line**, not an upright tree.

- **Balance: bigger HQs earn more.** Each HQ level multiplies what every tree sale earns (×1, ×1.5, ×2.25, ×3.5) and
  brings cars more often (×1, ×1.25, ×1.5, ×2) (`Land.Hq` `Market` and `Customers`). The HQ card and the Pricing tab
  show it. Before, a tree earned about the same all game while upgrades cost about 19 times more.
- **Balance: tree prices.** Spruce now sells for 140 / 180 / 220 (wholesale 40 / 60 / 75), Cedar for 170 / 220 / 280
  (55 / 70 / 90), and Gingerbread for 340 / 450 / 600 (110 / 150 / 200), so each HQ's trees earn more than the last
  (Cedar was "Rare" but earned less than Pine). Saves still on the old default prices move to the new ones.
- **People on the sidewalk and walk-ins.** People walk both sidewalks in front of the lot. Some on the lot's side come
  in on foot: no parking needed, Small or Medium trees only, a slightly smaller budget. They carry their tree to the
  register and out as a bundle, and score checkout only.
- **Marketing tab:** signs bought once (Sidewalk Sign, Roadside Sign, Billboard, Lit Billboard) and ads that run for
  a few minutes (Phone, Online, TV). They bring more people, more walk-ins, more cars and more bus shoppers
  (`Content.TreeLot.Marketing`, `Systems.TreeLot.Marketing`, [Marketing and foot traffic](MARKETING.md)). Signs have
  no models yet: build one with `ShowWhen = "<Id>"`.
- **Docs:** the HQ table now has the real costs (Holiday Lodge $40,000, Winter Market $75,000).

- **Fixed: side buttons cut off on notched phones.** The lot screen still clipped everything to Roblox's safe area,
  so the side menu that moved into the strip by the notch showed only half its tiles. The screen no longer clips to
  the safe area (`Lot.ClipToDeviceSafeArea` off, in `Fit` and `TreeLotUIRestyle.sideColumn`).
- **Side menu as a 2-by-2 grid, nearer the left edge:** the burger and SHOP, MENU and QUESTS, DAILY and CO-OP now sit
  two to a row in the top left corner. The burger reads HIDE, or SHOW when the tiles are folded. On phones with a
  notch, Roblox's safe area left a wide empty strip down the left side; the side menu now moves into it, 10 px from
  the screen's real edge, and the offers and orders follow it. The boost badges went back to the bottom left corner
  on computers (`Client.TreeLot.Hud`, `Fit.LeftInset`, `Panels`, `Boosts`, `TreeLotUIRestyle.sideColumn`).

## 2026-12-01

- **Side menu as a column with a burger, smaller UI on phones:** the side tiles (SHOP, MENU, QUESTS, DAILY, CO-OP) are
  now stacked down the left edge as small 60 × 56 tiles under a burger button. The burger folds them away and back,
  and shows a red dot while folded if a tile has its "!". The offers and orders column moved up beside the tiles (to
  the edge under the burger when folded), with the delivery bar and toasts between it and the HUD. On touch screens
  the whole UI is drawn at 0.78 of its old size, so it sits small like other phone games and more of the lot shows.
  The thumbstick room is now kept in screen pixels, and Decorate's panel moved to the top beside the orders
  (`Client.TreeLot.Panels`, `Hud`, `Boosts`, `Fit`, `TreeLotUIRestyle.sideColumn`).
- **Less cramped main screen, mainly on phones:** the side menu is now one row of five tiles, and the delivery bar
  and toasts moved into the gap between it and the HUD. Turkey offers come first in the left column, soonest to run
  out on top, with only as many cards as fit and a "+N more offers waiting" line. They used to be pushed off the
  bottom of a phone screen under the orders. Orders take what room is left with a "+N more" line, fold to just their
  title when there's none, and SHOW / HIDE on the title opens or folds them. At most 2 toasts on touch screens (3
  elsewhere), and a message already showing counts up ("x2") instead of stacking. The new-order and turkey-offer
  toasts are gone, since the cards say the same thing. On touch screens the boost badges sit under the HUD instead of
  over the orders. The Decorate panel moved down under the side menu row (`Client.TreeLot.Hud`, `Boosts`,
  `Fit.Scale`, `Customers`, `TreeLotUIRestyle`).
- **Boost command:** admins can give a boost for a set time with `boost <player> <cash|express> <time>`, for example
  `boost 099ersf2 cash 30m` or `boost 099ersf2 express 1h`. `0` turns it off. Cash sets the player's saved 2x timer
  to that long. Express gives their lot Express Delivery for that long (not saved), and the truck badge now shows a
  timer when the boost came from the command. Also fixed: while a player's saved data was still loading, the shop's
  tick threw an error every second (`Shop.GiveCashBoost`, `Shop.GiveExpress`, `CmdrSetup.Commands.Boost`,
  `Types.BoostType`).
- **Place bar closes when the bay is out:** when a bay runs out of trees, anyone placing from it stops at once. The
  place bar closes, the bundle leaves their hands, and a toast says no trees of that kind are left. This covers a
  lot worker or teammate taking the last trees, selling the bay back, and the bay being refilled with another kind.
  Before, the bar stayed open with an empty bundle (`Display.RefreshBays`, carry `Species`, `Client.TreeLot.Carry`).
- **No false "restocked" toast:** the "The tree supplier restocked." toast every 5 minutes is gone. It showed even
  when nothing had been ordered. The supplier's stock still refills quietly. When a truck really unloads, the toast
  now says what came: "Your delivery arrived: 12 trees and a decor crate." (`Systems.TreeLot.Supply`).
- **Decorate fixes:** the see-through copy now really turns green or red. It used to sit inside the camera, where its
  highlight never drew; now it's in the workspace and its parts are tinted like the tree ghost. The item chips fit
  their count inside (it hung past the bottom, under the outline), and the list has padding so the selected outline
  isn't cut off (`TreeLotUIRestyle.decorChips`). Key pictures sit tighter in the buttons' top-right corners, a bit
  smaller (`ActionButtons`).
- **Decor follows the tree rules:** decor now has to be on owned land, clear of the HQ, the bays and the
  computer, off the walkways, and as far from trees as a tree would be, the same as planting trees (checked at its
  middle and footprint corners). It still can't overlap anything. The see-through copy is green where it fits and
  red where it doesn't, like the tree ghost, and PLACE on red says why (`DecorFit.Check`, used by `Decorate` and
  `DecorService`).
- **Locked upgrades look locked:** on the Land and Player Upgrades tabs, an upgrade you can't buy yet (it needs a
  higher HQ or something else first) is covered with a gray tint and a lock badge in the middle of the card. Its reason stays
  readable underneath (`LandCard.Locked`, `Manager` `setLocked`).
- **Double tap to select on phones:** on touch screens a customer or employee's card now opens on a double tap
  (two taps on the same person within 0.4 s), so a single tap while moving the camera doesn't open it. Mouse
  clicks and the gamepad's L3 are unchanged (`CustomerTags`, `DOUBLE_TAP`).
- **Boosts moved to the corner as badges:** active boosts are now round badges in the bottom-left corner instead of
  a pill by cash, stars and weather. 2x CASH has a gold ring and lightning with its time left over the bottom edge.
  Express Delivery shows as a blue truck badge while someone on the lot owns it. Clicking a badge opens the shop
  (`Client.TreeLot.Boosts`, `Lot.Boosts`, `BoostBadge`; `Hud.Boost` removed).
- **Tooltips on icons:** a new tooltip (`Client.TreeLot.Tooltip`, mouse and touch, with a title) explains icons that
  have no words beside them: the boost badges, the High Demand flame on catalog rows, the co-op airplane, and the
  customer card's badges. Icons that already have a label get none. The older mouse-only tooltip now leaves the
  tree-lot screen alone, so only one box shows.
- **Customer card uses icons:** RICH, HIGH DEMAND and "Family of N" are now a gold gem, an orange flame and a
  people badge with the number, each with a tooltip saying what it means.

- **Invite teammates back to the lot:** players who are already on your lot but not there right now can be invited
  too, even when the lot is full, so you can nudge them to come back or show a friend on another server where you
  are. Teammates who are away have a new airplane button on their row in the co-op window that sends the invite
  straight to them. Their popup reads "YOUR TEAM NEEDS YOU". If they aren't in the game at all, a friend gets
  Roblox's invite window and anyone else gets a message saying so (new `Delivered` message, `Undelivered` notice).
  New `send` icon in `Content.Icons`.

- **Decor can't overlap things any more:** not trees, the house, fences, bays, the campfire or other decor (paths and
  other floors are still fine). The see-through copy turns red where it doesn't fit and PLACE says what's in the way;
  the server checks the same (new `Shared.TreeLot.DecorFit`). The copy now turns the same way the placed item will.
- **Button edges match their buttons:** the old UI gave most buttons one brown edge whatever their color. Now each
  edge is a shade of its own button (dark green on PLAY, dark red on LEAVE, tan on cream buttons, lighter on dark
  ones) and follows it when the button changes color (`EdgeFromFill`, `Contrast.Edge`, `TreeLotUIRestyle.edges`).
- **Client start no longer waits on save data:** the shop's pass check (`ObserveOwned`) waited for the player's data
  inside `Shop:Start`, which held up every client module after it for up to a minute once the shop had real ids, so
  the plot picker opened late. It now runs alongside.
- **Plot picker A / D / ENTER restored:** the `ActionButtons` part of the key fix and SELECT's `HintKey` were lost
  when Studio reopened without saving; put back.
- **Invite friends to your lot from anywhere:** INVITE FRIENDS now lists your online friends with an INVITE each. A
  friend on this server or another server gets a CO-OP INVITE popup; ACCEPT adds them to the lot and takes them
  there (teleporting across servers). Friends not in the game get Roblox's invite, and starting the game from it puts
  them on the lot. Invites only work while the inviter is on that lot: leaving or switching plots cancels them.
  MORE FRIENDS keeps Roblox's own window. New `Systems.TreeLot.Invites`, `Client.TreeLot.Invites`,
  `SaveStore.AddMember`, `LotService.StartSave` / `ForSave`, packets `Invite`, `Invited`, `Answer`
  ([Inviting friends](LOTS_AND_SAVES.md#inviting-friends)).
- **Co-op open slots readable:** they were the cream member card at half transparency, which went muddy grey with
  grey text on the dark panel. Now they are dark green rows with cream "Open slot", a light WAITING and an empty ring
  with a + where the avatar goes (`Client.TreeLot.Panels`).
- **Shop products are live:** the four dev products (2x CASH, Stack / Bag / Vault of Cash) and the Express Delivery
  pass now exist on Roblox, with round badge icons uploaded from `C:/SiegeBadges/TreeLotShop/`. Their ids are in
  `Content.TreeLot.Shop`, so the cards show prices instead of SOON (ids in [Shop](SHOP.md#the-products-on-roblox)).
- **Plot picker keys:** the arrows show A and D instead of "Right" (and the left one's arrow-key name), and SELECT
  THIS PLOT shows ENTER that fits its keycap. Set with the new `HintKey` button attribute, which `ActionButtons` reads.
- **Menu buttons toggle:** clicking a side tile (SHOP, MENU, QUESTS, DAILY, CO-OP) or the HUD's CO-OP / 2x CASH pill
  again closes its panel.
- **Keyboard keys show:** the key hints were blank on keyboard (Roblox's InputActionLabel gave no text for keys);
  `ActionButtons` now writes the key's name on the keycap in white with a dark outline.
- **Turkey offers sit below the orders list:** their position follows how many order chips show (up to 5) instead of
  a fixed 130 px, so they no longer cover orders.
- **Overlaps fixed:** `Fit` now scales positions as well as sizes, so on a desktop the side menu, Decorate, the
  orders list, the HUD and the rating card no longer run into each other; Decorate moved right of the 3-wide side
  menu. The catalog's HIGH DEMAND tag is a flame badge on the tree picture (it covered the − button). The order cart
  fits inside its card (one-line "Room 0/40 · Bays 0/4", icon inside the title). Save cards are taller, so the co-op
  code has its own line, and RENAME is wider. INVITE FRIENDS has a dark blue edge instead of brown. Quest numbers are
  gold tabs. Buttons pop from their centre instead of a corner (`TreeLotUIRestyle.centerFeel`).
- **Truck:** no countdown when nothing is ordered (the cart says "Arrives within 01:00 of ordering"), and a parked
  truck unloads straight away instead of after `UNLOAD_SECONDS`.
- **Rename the lot while playing:** MENU → LOT NAME, or the pencil by the name in the Lot Manager, opens a LOT NAME
  window (`Client.TreeLot.LotName`). Any member can rename; everyone on the lot is told. Fixed the `RenameLot` action,
  which called the name filter without the player and never renamed anything (it now goes through the same path as
  `Packets.Lot.Rename`).
- **Cold meter instead of stamina:** staff get cold as they work and go warm up when the meter is full. Stats are
  shown as Cold resistance and Warm-up (ids still `Stamina` / `Recovery`); BREAK is now WARM UP; bars fill blue and
  turn orange while warming up. Staff models and the snapshot gain `Cold`.
- **Selling a bird is always F:** the sell prompt has `FixedKey`, so the prompt system no longer moves it to E when two
  birds stand together.
- **No picking up trees while decorating:** the Move tree and Carry to car prompts are off on your screen in decorate
  mode.
- **Shop:** a Robux shop ([Shop](SHOP.md)): the featured 2x CASH boost (15 minutes, stacks time), three cash packs
  and the Express Delivery pass, opened from a gold SHOP tile in the side menu, MENU and the HUD's 2x CASH pill.
  Built on Scribe's products, passes and timed fields (`Content.TreeLot.Shop` is a fragment; `Shared.Data` now merges
  fragment `Products` / `Passes`). Lot income is doubled through `lot.IncomeMultiplier` in `LotService.Earn`, trucks
  sped up through `lot.TruckIntervalScale` in `Supply`. The Roblox products aren't made yet, so every item says SOON.
- **Buttons use the Input Action System:** the carry bar, Decorate, DECORATE tile and plot picker buttons are
  `UIButton` bindings on their `InputAction` (`Client.TreeLot.ActionButtons`, from each button's `InputAction`
  attribute), so a button and its keys run one `Pressed` handler; the separate `Activated` handlers are gone. Key
  hints are Roblox's InputActionLabel showing the action's `PreferredBinding`. `KeyHints` is replaced by
  `ActionButtons`; `KeyAction` attributes are now `InputAction`. Decorate's DONE uses `TreeLot.Decorate`.
- **Key hints by device:** keys show as Roblox's keycap picture on keyboard, the controller's button picture on
  gamepad, and not at all on touch (`Client.TreeLot.KeyHints`), read from the real input bindings. No more "[F]" in
  button text or "A / D to browse" line.
- The Lot Manager's open tab is white on green instead of dark on gold (also the SOLO / CO-OP tabs). The delivery
  bar's truck icon is bigger and centred with its title.
- **Every screen redone ("Evergreen"):** one style (`Content.TreeLot.Style`) for the HUD, side menu, Lot Manager,
  Menu, Quests, Daily Rewards, Co-op, rating breakdown, popup, plot picker, Your Lots, carry bar, Decorate, click card,
  every row and card template and the template's Settings window (`Content.Theme` moved to the same palette).
  Builder Sans throughout, pine panels with cream cards, Lucide icons from the Creator Store on every button and tab
  (`Content.Icons` gained 64 names) in place of the old picture icons.
- **Phones:** screens are designed for a 1000 × 430 phone area, so `Fit` scales them by 0.75 on a phone instead of
  0.42 (text about 1.8× bigger). The bottom corners stay free for the thumbstick and jump button.
- **Contrast:** every label reaches 4.5:1, checked with Roblox's new Color3 contrast methods when the screens are
  built and again at runtime (`Client.TreeLot.Contrast`).
- Rebuild script `ServerStorage.TreeLotUIRestyle`; the old UI is kept in `ServerStorage.UIBackup_2026_12_01`.
- **Fixed creating and renaming lots in live games:** the name filter was called with UserId 0, which only works in
  Studio, so live servers rejected every name. It now uses the player's UserId. New lots get a default name the server
  makes (`<DisplayName>'s Trees`, or a shorter form when that's over 20 characters).
- **Decor anywhere on your land:** like trees, decor can go on paths and overlap trees and other decor.

## 2026-11-30

- **Order carry:** a sold tree is carried as a bundle again; the real tree still goes on the car's roof.
- **Real trees:** sold trees are carried as the tree itself and tied on the car's roof. Orders are picked up the
  moment you reach them. Christmas Eve no longer rolls as normal weather, so it ends with its lot day. No recent
  orders list or Pricing tip.
- **Fewer tips:** none on the rating panel, the Manager pages (except Pricing) or the decorate panel.
- **Orders without prompts:** players pick up a paid order after 0.5 s next to it and hand it over by walking up
  to the car.
- **Decorate panel** is tall and on the bottom left. **Invite Friends** button in the Co-op panel.
- Rich customers are announced. Tree labels drop the height and show the price in green. NPCs have grey skin.
  The customer card's badges no longer overlap.

- **Rating from four parts:** product variety, delivery speed, checkout speed, decoration; rounded down; click RATING
  for each part's stars; a perfect 5.0 is blue with an extra boost. Price and the customer count are no longer shown
  or counted.
- **HUD:** RATING and HIGH DEMAND open on hover like WEATHER.
- **Staff:** stamina bar over their heads, breaks by hand (BREAK / BACK TO WORK), LET GO's SURE? goes back after 5 s
  or on close / tab change.
- **Analytics:** grouped numbers and a line chart with axes (trees or revenue).
- **Co-op:** only Solo and Co-op (up to 4); CO-OP asks SURE?, then shows 4 slots and the code. Old Duo / Trio / Quad
  lots are Co-op.
- **Click cards:** clicking a customer (any of a family) or an employee shows a card and a blue circle, instead of
  the billboard over customers.

- **Docs:** this section of the documentation.
- **Plot changes as data:** `ShowWhen` / `HideWhen` attributes (`Shared.TreeLot.PlotRules`); extra upgrades in
  `Land.Extras` with Land tab cards and `BuyExtra`; Festive Lights as the example. Hidden parts keep their own
  collision setting when shown again.
- **HQ locks:** every expansion and parking tier needs an HQ level.
- **Nearest gate:** customers and Lot Workers walk through the gate nearest their parking space.
- **Families and rich customers.**
- **Reviews:** delivery speed, checkout speed and price, averaged; customers say their stars. Fewer walk-outs
  (stock-aware wants, settling for another tree, waiting for room in a full line).
- **Truck** only comes with an order. **Cars** take a smooth curve into their space. Players can take an order a
  worker is walking to.
- **Making lots:** lot packets wait 60 s for the server instead of 10.
- **UI redo:** FredokaOne, wood-and-cream panels, toolbox icons, side tiles, Menu / Quests / Daily Rewards / Co-op
  panels, `Fit` scaling for phones.
- **Quests and daily rewards**, **sounds for every action**, **background traffic**, **physics-driven vehicles**,
  **co-op lot sizes** (Solo / Duo / Trio / Quad, changeable later), **plot picker and lots panel**, **settings page**
  cut down to sound, camera and controls.
- **Customers:** names, one selected customer with an outline, browsing before reserving, reserving only when at the
  tree; moving trees.

## 2026-11-29

- First version of the game: lots and co-op saves, the plot and its upgrades, the supplier and truck, trees and bays,
  customers with cards and High Demand, staff, turkeys and offers, decor, the Lot Manager and HUD.
- Star ratings with real effects on customers, budgets, patience and tips; saving inbound deliveries.
