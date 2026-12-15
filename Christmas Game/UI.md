# UI

Every screen of the tree lot, how they look, and how they fit phones.

!!! info "Status"

    Current. Rebuilt 2026-12-01 ("Evergreen"); Figma art added 2026-12-04, checked in a playtest on a test lot:
    HUD, Shop, Upgrades, Quests, Daily, Co-op, Settings, Marketing, the Tree Lot window and toasts. Earlier note: Last verified: 2026-12-01 in Studio's phone emulation (750 × 382,
    Fit scale 0.75): plot picker and Your Lots in a playtest, with every visible label at 4.5:1 or better; every other
    screen as an edit-time preview at the same scale. **Not verified:** a real phone, and the in-lot screens filled in
    by their code in a playtest (there was no test lot to open).

## At a glance

| Concern | Details |
| --- | --- |
| ScreenGui | `ReplicatedFirst.UILoader.Lot` (moved to `PlayerGui.Lot`), built in Studio; the template's `Main` (Settings, Notice, Tooltip, settings button) |
| Templates | `ReplicatedStorage.Assets.TreeLot.Templates`: `SaveCard`, `NameTag` (staff name and cold meter), `Analytics`, `QuestCard`, `DailyDay`, `CoopMember`, `OrderChip`, `OfferCard`, `Toast`, `LandCard`, … |
| Client modules | `State`, `Hud`, `Saves`, `Panels`, `Manager`, `Carry`, `Decorate`, `CustomerTags`, `Views`, `Fit`, `Contrast`, `Art`, `ActionButtons`, `Shop`, `LotName`, `Sfx` |
| Data | `Content.TreeLot.Style` (colors, fonts, sizes), `Content.Icons` (the cartoony full-color icons), `Content.Theme` (the template's screens, same palette) |
| Edit-time | `ServerStorage.TreeLotUIRestyle` rebuilds every screen on the style; `ServerStorage.UIBackup_2026_12_01` is the UI before the redo |

## The look

`Content.TreeLot.Style` ("Evergreen") is the one style for every screen. It was picked from common conventions for
Roblox and mobile UI:

- **Panels:** deep pine green (`Style.Frame`) with a thin lighter edge (`FrameLine`), 18px corners; content on a cream
  card (`Card`) or as rows on the panel. Every dialog shares one frame: icon and title top left, info, close (X) top
  right, body under it.
- **Font:** Fredoka One (`Style.Heading`, `Style.Title`) for window titles, page titles and shop prices; Roblox's
  Builder Sans for the rest: ExtraBold for numbers, Bold for buttons, Medium for sentences.
  Nothing smaller than `TEXT.Small` (16 design px, 12px on a phone).
- **Buttons:** green (`Action`, since 2026-12-03) for the one main action on a screen and for other yes buttons
  (`Go`); red (`Danger`) only for decline, cancel, fire, leave and close, and for alerts and ribbons; blue
  (`Info`) for neutral ones, orange (`Warn`) for a second "SURE?", dark (`Tab`) for the rest. Buttons are at least
  44 design px tall. The open tab is green (`TabSelected`) with white text, like every other tab's text.
  A price button the player can't afford yet (disabled, with a `$` in its text) is red (`c8303b`) instead of
  grey, in the Lot Manager, the order cart and Marketing; locked buttons stay grey.
- **Shadows:** like Figma, windows and panels cast a soft `UIShadow` (named `Shadow`, color `06140d`): windows blur
  18 with an 8 px drop at 0.5, side tiles and plot picker pieces 10 / 4 / 0.6, cards 8 / 3 / 0.75.
- **Money:** gold (`Gold`) on dark fills, dark gold (`GoldInk`) on light fills.
- **Icons (2026-12-13):** a full-color set in the game's soft glossy art style (`Content.Icons`): each part is
  edged in a darker shade of its own color (no black outline), strong gradients, a white shine and a deep-green soft
  shadow. Arrows, the white controls (close, check, plus, minus, up/down/left/right, back, menu) and settings keep
  the bold dark outline. Drawn by `icons.py` (shapes) and `engine.py` (`STYLE["soft"]`, resvg + PIL) in
  `Run a Christmas Empire\Icons`, rendered by `render_all.py` and packed by `build_sheets.py` on two 1024 px sheets
  of 128 px cells (A `rbxassetid://108299380408665`, B `rbxassetid://100822427965750`); `compare.py` renders the old
  and new styles side by side. Every name has its own picture (the old sheet shared one cell between gem,
  sparkles and party, for example). Close, check, plus and minus are white so they read on red and green buttons.
  Icons are never tinted: `Client.TreeLot.IconColors` watches PlayerGui and puts any icon a script tints back to its
  own colors, except a grey tint (off, locked, not picked), which becomes a light dim. Scripts that tint icons need
  no change. To add or redraw an icon: edit `icons.py`, run `render_all.py` and `build_sheets.py`, upload the
  changed sheet, and swap its id in `Content.Icons`, `IconColors` and the placed images.
- **Cash icon:** the game's own glossy green bills (`rbxassetid://127646814257056`) are the one cash icon:
  `cash`, `coin`, `banknote` and `dollar` all show it as a whole image.
- **Pass and product icons:** every Robux item shows its real Roblox icon (the 3D shop icons): `cashBoost`,
  `cashSmall`, `cashMedium`, `cashLarge`, `candyCanePass`, `expressDelivery`, `mazeSkip`. `Icons.Apply` shows them
  as whole images with rounded corners (`IconCorner`). They are the Shop card badges (`Badge.ProductIcon`, the old
  bill piles and bolt hidden), the boost tray's 2x CASH and Instant Delivery badges, and `Shop.Items[].Icon`. An icon inside a button or label is an `ImageLabel` named `Icon` with
  the `TintWithText` attribute. The old picture icons (`Content.TreeLot.Icons`) are no longer used.

### Contrast

Text must reach **4.5:1** (WCAG AA) against what is behind it, measured with Roblox's Color3 contrast methods
(`GetContrastRatio`, `GetContrastingColor`, November 2026):

- `TreeLotUIRestyle` checks every label on a solid fill when it builds the screens and moves any that fall short.
- `Client.TreeLot.Contrast` checks again at runtime, every time code changes a text color or a fill, in
  `PlayerGui` and the lot's world labels. A color under `Style.MIN_CONTRAST` is moved, keeping its hue, toward
  white or `Style.Ink`, whichever contrasts more. Text over the 3D world gets a thin outline in the contrasting
  color. `ContrastSkip` on a label turns this off; colors inside rich text are never changed, so pick them from
  `Style` (`GoodOnFrame`, `BadOnFrame` on dark fills, `GoodText`, `BadText` on light ones).

**Button edges** are a shade of the button's own fill: 30% darker on a light or bright fill, 22% lighter on a dark
one (`Contrast.Edge`). A button's `UIStroke` with `EdgeFromFill` follows its fill at runtime, so a button whose
color changes (SOLO / CO-OP tabs, PLAY, LEAVE) keeps a matching edge. `TreeLotUIRestyle.edges` tags them; it
replaced one brown edge (60,40,20 or 28,22,16) the old UI gave every button whatever its color.

### Figma art

Since 2026-12-04 the buttons, tiles, pills, chips, toasts and cards wear static art from the Figma file
"Sell Trees For $ — UI Redesign". Every piece was exported at 1.5x with its text hidden (opacity 0, so auto-layout
keeps its size), cut into an icon-free 9-slice **shell** (bevel, inner and drop shadow, stroke) and uploaded. Text,
icons, bars, counts and badges stay live and are drawn by the code on top, so nothing about how a screen works
changed. The full export (1,342 PNGs, `<layer>__<node-id>.png`) is kept outside the place.

`Client.TreeLot.Art` puts a shell under each matching `Frame` or `GuiButton` in `PlayerGui`, as an `ImageLabel`
named `FigmaArt` at ZIndex -100. It is pushed out by the shell's shadow and by the object's `UIPadding`, and its
slice scale follows the object's corner radius. The object keeps its own fill, so `Contrast` still reads the right
color, and the shell follows when code recolors it (HIRE / NEED $X, CLAIM, tabs, SOLO / CO-OP).
It is redrawn when the object's fill, see-through, size or parent changes, and when its `UIPadding` changes (or one is
added). Before 2026-12-13 a padding change alone didn't redraw it: a carry-bar button whose key badge showed or hid
changed its padding but not always its width, and its art hung off one side (a dark block left of ROTATE).

| Shell | Figma node | Put under |
| --- | --- | --- |
| `BtnRed`, `BtnGreen`, `BtnBlue`, `BtnDark`, `BtnPlain`, `BtnDisabled` | 6:109, 6:121, 6:131, 6:141, 6:151, 6:161 | Buttons and icon tiles, by fill (`c8303b`, `22834e`, `2f6fd0`, `1d4630`, `e9dfca`, `8b918c`) |
| `SideTile` | 7:61 | Side menu tiles (SHOP, UPGRADES, …) |
| `ActionTile` | 7:52 | DECORATE, MARKETING, TREE LOT |
| `StatPill` | 7:42 | The delivery circle |
| `CashChip` | 7:73 | (forced with `ArtKind`) |
| `TabOn`, `TabOff` | 6:180, 6:173 | Buttons in a `Tabs` frame (green open, dark closed); the open button of a `Switch` bar (LAND / PERKS) |
| `ChipOn`, `ChipOff` | 6:194, 6:196 | Round (pill) buttons, green or plain |
| `ToastGood`, `ToastBad`, `ToastInfo` | 6:212, 6:217, 6:224 | Toasts, by edge color; the art fades with the toast |
| `Card`, `CardLocked` | 7:81, 7:107 | Cream cards with the beige line (hire, staff, land, save, upgrade cards); the locked surface ones |

Rules worth knowing:

- **Skipped:** anything more than 5% see-through (except toasts), `ScrollingFrame`s, other round buttons (title
  badges, close circles), and anything with the `ArtSkip` attribute. `ArtKind = "<shell>"` forces a shell.
- **Text on buttons:** a child always draws over its parent's text, so a `TextButton` with art gets an `ArtText`
  label on top that copies its text, font, size, color and alignment as they change. The button's own text stays
  at `TextTransparency` 1; what code asked for is kept in the `ArtAsked` attribute, which `Content.Icons` and
  `Contrast` read so a button's icon still shows. A button cloned from one that had art drops the stale `ArtText`.
- **Auto-sized frames:** an `AutomaticSize` frame grows to fit the art's shadow, so such frames get a fixed size
  from their own code (`Hud.Toast` measures its text with `TextService:GetTextBoundsAsync`).
- **Adding a screen:** use the palette fills above and a `UICorner`, and the art comes for free. Use `ArtSkip` for a
  fill that should stay flat.

### Action buttons and key hints

On-screen buttons that do the same thing as a key use Roblox's **Input Action System** instead of their own click
handlers. `Client.TreeLot.ActionButtons` does it from one attribute:

1. A button names its action: `InputAction = "Context.Action"`, an `InputAction` under `ReplicatedStorage.Inputs`
   (for example `"TreeLotCarry.Size"`). On start the module adds an `InputBinding` named `Button_<name>` to that
   action with `UIButton` set to the button, so tapping or clicking it fires the action's `Pressed` like its keys.
   Code listens only to `InputAction.Pressed`, and the action's `InputContext.Enabled` turns the button's input on
   and off together with its keys.
2. The button shows the action's key with Roblox's **InputActionLabel**, inside Roblox's keycap (a copy of
   `Templates.KeyHint`). The label draws the action's `PreferredBinding` for the player's `PreferredInput` and redraws
   itself when the device or binding changes:

| Device | Shows |
| --- | --- |
| Gamepad | `GetImageForKeyCode`'s picture of the controller button (Xbox or PlayStation) |
| Keyboard and mouse | The key's name in white with a dark outline on the keycap (`KeyText`, from `GetStringForKeyCode`, so it follows the keyboard layout; ENTER, arrows, SHIFT, ESC, SPACE are shortened). InputActionLabel's own `ResolvedText` stayed empty for keyboard keys in testing, so `ActionButtons` writes the name itself. Mouse-only actions show nothing |
| Touch | Nothing: `PreferredBinding` is the button itself |

A worded button (the carry bar and Decorate bar buttons) is laid out by `ActionButtons` from its own words, in design
px: 12 · icon · 6 · words · 8 · key · 10 (no key slot when the key is hidden, as on touch). The words are measured with
`TextService:GetTextBoundsAsync` at the button's design `TextSize`, **never with `TextBounds`**: those are drawn
through the bar's Fit `UIScale` (0.5 on a small window, 1.6 on a big screen), so the old width code made buttons too
narrow on small screens (PUT BACK cut off, the key sitting on the next button) and too wide on big ones (2026-12-13).
It sets the padding, the icon's and key's positions and the width, and redoes it when the text, the icon or the key
changes. No `AutomaticSize`: the `FigmaArt` is sized to the button and made it grow off screen.

A bar panel with the `FitToButtons` attribute (its least width, design px) is sized to what it shows: its shown
buttons with their gaps, or its widest shown words (`Title`, `Hints`), plus 20 px of air, whichever is widest. The
carry bar (`Lot.Carry`, least 420) uses it, so moving a tree (ROTATE, PLACE, PUT BACK) gives a short bar and planting
(five buttons) a long one. It was a fixed 734 px and ran over the boost timers at the bottom left of smaller windows.
When a carry or Decorate bar still reaches under the boost timers, `Client.TreeLot.Boosts` lifts the tray to sit 8 px
above the bar (its `Lift` attribute, design px), and `Hud` keeps the orders column clear of the lifted tray.

Keys live only in `ReplicatedStorage.Inputs`; no script names a key. To add a button for an action, set its
`InputAction` attribute. `KeyHintPlace = "Below"` or `"Right"` moves the key from the top-right corner (a `"Right"`
button keeps its right padding free for it). In the top-right corner the key is 22 × 24 and sits 2 px in from the
button's own corner, with the button's padding taken back out, so it stays clear of the icon and the words.
`HintKey` (a `KeyCode` name) picks which of the action's own keyboard keys the keycap shows, and the label always
uses `KeyText` for it. The plot picker uses it: Prev shows A, Next shows D and Select shows ENTER, not the arrow
keys or Roblox's "Enter" (which ran off the keycap). Names over 4 letters drop to 9 pt so they fit.

| Button | Action |
| --- | --- |
| Carry bar SIZE, FILL, DONE, ROTATE, PLACE | `TreeLotCarry.Size`, `.Fill`, `.Done`, `.Rotate`, `.Place` |
| Decorate ROTATE, PICK UP | `TreeLotDecorate.Rotate`, `.PickUp` |
| DECORATE tile, Decorate DONE | `TreeLot.Decorate` (toggles) |
| Plot picker arrows, SELECT | `TreeLotPlotPicker.Prev`, `.Next`, `.Select` |

`PLACE` also has the mouse binding, so its handler uses `Aim.OverButton(placeButton)`: a click on other UI is not a
placement, a click on PLACE is.

### Button icons

A button whose `Icon` child should sit right before its centered words gets the `CenterIcon` tag (CollectionService).
`Content.Icons` watches the tag on the client: it sets the button's `UIPadding` left to the icon's width plus 6 px
and anchors the icon at the middle, half the text's width to the left, so icon and words are centered together.
The gap is 8 px, 11 for the full-color cash icon. If the words and icon don't fit, the text shrinks (down to 10)
until they do, so long labels like BACK TO WORK stay inside the button.
It redoes this when the text, the button's size or the icon's `Visible` changes; a hidden icon gets no room. The
tag is on the action buttons of the plot picker, lots panel, popups, Lot Manager cards, quests, daily rewards and
co-op. Code only sets the text and picks the icon (`Icons.Apply`); it never positions the icon itself.

### Phone layout

- The design area is **1000 × 430**: a phone in landscape inside Roblox's top bar. No panel is bigger.
- **Small on phones:** touch screens without a keyboard get the fitted scale times 0.78 (`Fit`'s `TOUCH`), so the UI
  sits small like other phone games and more of the lot shows. A phone in landscape lands around 0.6 to 0.7.
- The HUD is top right, the side menu a small grid in the top left corner, Decorate and the carry bar bottom centre, so
  the bottom corners stay free for the thumbstick and the jump button. Turkey offers and orders sit right of the side
  menu, the click card bottom centre above Decorate.
- **Keeping the main screen clear (phones first):** the side menu is a 2-wide grid of 58 × 54 tiles: the burger
  (HIDE / SHOW) and SETTINGS, then SHOP and REWARDS, then CO-OP. The burger folds the tiles away; then the offers
  and orders move left beside it. On a phone with a notch, Roblox's safe area leaves a strip down the left side, so
  `Hud` moves the side menu into it, 10 screen px from the real edge (`Fit.LeftInset` measures the strip). `Lot` has
  `ClipToDeviceSafeArea` off (set by `Fit` and the builder) so the strip isn't cut away. The offers
  and orders column starts at the top, right of the side menu (x 142; folded x 78). The delivery bar and the toasts sit in
  the gap between that column and the HUD (`Hud` centres them there for any screen width). The column only uses the
  room down to the thumbstick on touch screens (`TOUCH_RESERVE`, 120 screen px from the bottom) or to the boost tray
  elsewhere. At most 1 toast shows on
  touch screens and 2 elsewhere (2026-12-14, was 2 and 3); more wait in a queue and the oldest one showing is cut to
  1.5 s so the line moves. A message already showing counts up ("x2") instead of adding another box, and one already
  waiting isn't queued twice. The
  server no longer sends toasts that repeat what a card already shows (a new order, a turkey offer).
- The settings button is top right before play and hides on a lot (SETTINGS is a side tile there).
- Settings is an overlay menu (`Menus.SetOverlay("Settings")`): it hides the menu under it (the plot picker, Your
  tree lots, a lot window) and opens that menu again when it closes. Other menus still close each other.
- **Big windows:** the Lot Manager and Marketing have a `FillScreen` attribute (0.94 and 0.9): `Fit` scales them to
  fill that share of the screen's width or height, whichever runs out first, instead of the usual scale. On a
  computer (no touch screen) that is times 0.8 (`PC_FILL`) and never more than the window's design size, so the menus
  don't swamp a big monitor.
- **Lists and their scrollbar:** every Lot Manager list has right padding of its scrollbar plus 8 px, so cards and the
  Analytics chart's TREES / REVENUE buttons aren't cut off under it.

## Screens

### HUD

Top right (`Lot.Hud`): CASH, RATING (stars; blue at a perfect 5.0), LOT STATUS (click to open or close), CO-OP
(opens the Co-op panel), DAY with its progress bar, WEATHER, and HIGH DEMAND. RATING, WEATHER and HIGH DEMAND are
one row each and open on hover (a tap on touch): the rating's boosts, the weather's effects, today's High Demand
trees, one row each (picture, species name, size in gold, so nothing is cut off). Numbers, money, percents, order
numbers and times in toasts and the weather's effects are drawn bold in gold (`Hud.highlight`). Clicking RATING opens `Lot.RatingInfo`: each rating part's stars out of 5. Bottom right:
`Lot.Inspect`, the click card for a customer or employee ([Customers](CUSTOMERS.md#customer-cards)). Left, right of
the side menu (or under its burger when folded): TURKEY OFFERS first (they run out), soonest to run out on top, as many cards as fit (at least one) and
a "+N more offers waiting" line; then ORDERS TO LOAD (order chips, up to 5) with whatever room is left and a "+N more"
line. When there's no room for a chip (a phone with offers up), the orders fold to just their title with the count.
SHOW / HIDE on the right of the title opens or folds them by hand. The boost badges (`Lot.Boosts`: 2x CASH with its
timer, INSTANT DELIVERY; [Shop](SHOP.md); and one per running ad, Phone, Online or TV, with its time left,
paused while the lot is closed; clicking an ad badge opens Marketing) are bottom left, or on touch screens just under the HUD, lined up with the
HUD's real left edge (clear of the jump button). On touch the offers column also stops above the tray, and the tray
draws under the windows (`ZIndex` 0), so it never covers a frame. Top, between the offers/orders column and the HUD: DELIVERY ARRIVING countdown and
toasts. Bottom: DECORATE and MANAGE (the picture of the area you're in, labelled MANAGE), which opens the
[Manage window](#manage-window) on that area. The old MARKETING tile is hidden (`Actions.Marketing`, kept because
the MANAGE tile is cloned from it); Marketing is a tab of the Manage window's WHOLE LOT chip.

### Side tiles and panels

`Lot.SideMenu` (top left, while playing, two columns of 76 px tiles, 160 wide; `Hud.SIDE_WIDE`): HIDE and SETTINGS
on the first row (the burger shows three lines over HIDE, or SHOW when folded; SETTINGS opens the Settings window), then a gold SHOP tile and
EVENTS (tree icon: the [Treesmas](TREESMAS.md) view at the plaza Christmas tree), then REWARDS and CO-OP. REWARDS is the old QUESTS tile (`SideMenu.Quests`, gift icon); the DAILY tile is hidden. It
opens Daily when today's reward is waiting, else Quests, and its "!" shows when either has something to claim.
Quests and Daily each have a QUESTS / DAILY switch in the header (`Header.RewardsSwitch`, a red dot on the side
with something to claim). There is no UPGRADES tile (upgrades are in the Manage window). There is no MENU
tile any more: Your Lots opens from the plot picker (there is no MY LOTS button), and the lot name is renamed from the pencil there. A red "!" marks something to claim. The burger folds the tiles away and back
(`Client.TreeLot.Panels` sets the `Folded` attribute, which `Hud` follows); while folded it shows a red dot if a
tile has its "!". Built by `TreeLotUIRestyle.sideColumn`.

The burger animates: open, its three lines cross into an X over HIDE; folding turns them back into lines while the
tiles shrink and spin away one after another (last first), and SHOW pops them back in order with a little overshoot
(the tiles' own `Feel` UIScale, put back to 1 after).

### Cash chips

The cash in a window's header (Quests, Daily, Co-op, Shop, the Lot Manager) and the HUD's CASH roll to each new
amount with `Utilities.NumberSpinner` (`Client.TreeLot.Chrome.SetCash`). The digits sit in an inner `Amount` label,
spaced like plain text. A header chip keeps its Studio width, so a million and up is shortened there ($1.67M,
$2.05B); the HUD shows the whole number.

### Opening animations

`Client.TreeLot.Motion` pops every Lot window open (Quests, Daily, Co-op, Shop, the Manager, the Advent calendar,
popups) and the Settings window from 82% of their size with a small overshoot, and grows the HUD pieces in (from 90%)
when they appear. Opening the Treesmas view pops its bar, card, buttons and list in one after another, and switching
its tab grows the new page in. It drives each piece's `Fit` UIScale and ends exactly at Fit's value. A piece with the
`NoMotion` attribute is left alone.

Closing animates too, without making the menus wait: the window is hidden at once, and a copy of it (with its
buttons, input actions and sounds taken out) shrinks to 86% and fades out over 0.16 s in a CanvasGroup, then is
removed. The copies go in their own ScreenGui just under the window's screen (`LotClosing`, `MainClosing`,
`TreesmasClosing`), so a window opening at the same time draws on top. Closing the Treesmas view fades all its
pieces the same way.

| Panel | Opens from | Shows |
| --- | --- | --- |
| `MenuGrid` | nothing (the MENU tile was removed) | Shop, Daily Rewards, Quests, Co-op, My Lots, Settings, Lot Name. Kept because `Shop` and `LotName` still wire its tiles |
| `Settings` | SETTINGS tile | The game's Settings window (`Menus.Toggle("Settings")`) |
| `Marketing` | the Manage window's WHOLE LOT › Marketing tab, an ad badge | Ads and signs with what each adds, and the lot's total, as a page of the Manage window ([Marketing](MARKETING.md#the-marketing-page)) |
| `LotName` | the pencil or name in the Lot Manager's header | Rename the lot ([Lots and saves](LOTS_AND_SAVES.md#renaming-while-playing)) |
| `Shop` | SHOP tile, a boost badge | [Shop](SHOP.md#screens) |
| `Treesmas` (own ScreenGui) | EVENTS tile, the TREESMAS BUFFS badge, the tree's view circle | Ornaments, buffs and Mission Treesmas at the plaza tree ([Treesmas](TREESMAS.md)) |
| `Quests` | REWARDS, or QUESTS in Daily's header | [Quests and daily rewards](QUESTS.md#ui) |
| `Daily` | REWARDS when today's reward waits, or DAILY in Quests' header | the 7-day streak |
| `Coop` | CO-OP tile or HUD pill | Solo lot: its player and CO-OP (asks SURE?). Co-op lot: 4 slots (players with avatars and online dots, then open slots: dark rows with cream text and an empty + ring, so they read on the dark panel) and the code. Teammates who aren't on the lot get an airplane button (`Send`, Lucide `send`) that invites them back. INVITE FRIENDS opens the `Invites` window, which also opens when the lot is full if a teammate is away |
| `Invites` | INVITE FRIENDS in `Coop` | Online friends (avatar, name, where they are) with INVITE / SENT / ON YOUR LOT / LOT FULL (away teammates can always be invited); MORE FRIENDS for Roblox's invite window ([Inviting friends](LOTS_AND_SAVES.md#inviting-friends)) |
| `InvitePopup` | an invite arrives | Top centre, gold edge: who invited you to which lot (or "YOUR TEAM NEEDS YOU" for a teammate nudge), ACCEPT and NO THANKS |

Every panel is a `Client.Core.Menus` menu, so one is open at a time. A side tile (and the HUD's CO-OP pill) toggles: clicking it again closes its panel.

### Where you are

`Client.TreeLot.AreaTracker` checks every 0.3 seconds which area ([Areas](AREAS.md)) the player stands in: the
bounds of the area's `Zone` folder on their plot (the Tree Lot's is `Lot1.TreeLot`), or an `AreaZone` part in it.
The world streams in, so it measures again every 3 seconds. Walking into a *different* area pops up `Lot.AreaPopup`
just under the toasts (so a toast never covers it); stepping off every area and back into the same one doesn't. It
shows the area's picture on a tile in its `Color` with a dark edge, and its name in big outlined letters, for 2.4
seconds. The bottom bar's area tile (`Actions.Area`, a copy of MARKETING) shows the same picture and name and opens
that area's menu. Off every area it keeps the last one. The picture is the area's `Icon`, flat and still: an icon
from the icon set (the Tree Lot's `tree`), an image (the Pumpkin Patch's white outline pumpkin), or a still model.

### Manage window

*2026-12-14:* while Manage is open, the bottom bar (DECORATE / MANAGE) and the order, offer and delivery cards hide
behind it (`Client.TreeLot.Decorate` and `Hud` watch `Lot.Manager.Visible`) and come back when it closes.

`Lot.Manager` (`Client.TreeLot.Manager`), titled **Manage** with the lot's name and day under it. Everything about
running the business is here, so there is one place to look (owner, 2026-12-04). Opened by MANAGE (on the area
you're in) or the tree lot's `PurchaseComputer` (Tree Lot › Order).

**Area chips** (`Manager.Chips`, a row of pills under the header, built from `ChipTemplate`): one per area in
`Content.Areas.List` (Tree Lot, Pumpkin Patch...) and **WHOLE LOT**. The open chip is gold with dark text; the others
are outlined in gold. A new area gets its chip by itself.

- **An open area** shows its tabs in the rail on the left: its `Menu` (Order, Employees, Upgrades, Birds,
  Analytics for the Tree Lot). **Order** is Tree Supplier and Catalog (the SUPPLIER / CATALOG switch on the page)
  with the cart; each area's Order lists only its own products (the Pumpkin Patch's is PUMPKIN SUPPLIER, pumpkins
  only, with no Catalog switch); supply cards are two to a row and decor cards three.
- **A locked area** (grey outline and a lock) shows no tabs. Its card (`Content.Locked.Card`) has the area's
  picture on its color, LOCKED AREA, the name, its `Unlock.Text`, then REQUIREMENTS: one row per check in
  `Unlock.Needs` and one for the price against your cash, each with a green tick or a red cross ("HQ 4 (now 1)",
  "$35,000 cash (you have $1,750)"). The button says OPEN PUMPKIN PATCH · $35,000 (green) when everything is met,
  else LOCKED · $35,000 (grey); it sends `UnlockArea`.
- **WHOLE LOT** shows two tabs: **Perks** ("Perks for your plot": perks for the whole plot, such as Walk Speed) and
  **Marketing** (a normal page of this window, [Marketing](MARKETING.md#the-marketing-page)). There are no OPEN cards
  here any more: a locked chip is where an area is opened.

In an area's menu, Employees shows only that area's roles and staff and counts its own cap, and Upgrades shows only
its own cards: LAND / PERKS for the Tree Lot (PERKS is Tree Quality, Order Reach and Patient Lines), UPGRADES for
another area, without PERKS when it has none. One-off buys are listed under IMPROVEMENTS (the `Extras` content), and
perk cards read "PERK · 1 OF 3". Perks were called player upgrades until 2026-12-04.

Designed 1060 × 500 and scaled to fill 94% of the screen (`FillScreen`). The header shows
the lot's name with a pencil to rename it. A rail of icon tabs on the left, each 54 tall and 8 apart from the top
(they don't stretch, so two or three tabs stay button-sized): Tree
Supplier, Catalog, Employees, Upgrades, Birds, Analytics. Upgrades has a LAND / PERKS bar at the top (the `Land`
and `PlayerUpgrades` pages); Birds shows two cards side by side (the `Turkeys` page): **Your flock** (`FlockCard`: an `n / cap BIRDS` pill, one 56 px row per bird, gold birds first on a gold-edged cream row, a gold tile for a Gold Turkey, a blue tile for a Goose, an age chip, a bar to the next age, the value and a red SELL; BUY TURKEY and BUY GOOSE at the bottom) and **Offer settings** (`SettingsCard`: a TURKEYS / GEESE picker top right, OFFERS FOR age chips, and the auto-accept and auto-decline boxes, each with a value box and a slider: auto-accept from $1,000 to $10,000, decline from -$5,000 to +$5,000 of the bird's value, OFF at $0, red left of it and green right,
[Turkeys](TURKEYS.md#offer-settings)). Players don't set tree prices, so there is no Pricing tab. Employees has two screens, like Figma. **Your team** (an `n / cap STAFF` pill and HIRE STAFF top right; "Nobody works
here yet" when empty) shows a card per employee; **Hire staff** (HIRE STAFF opens it, the back arrow returns; opening
the window or another tab goes back to Your team) shows a card per role to hire (`HireRow`: name, what they handle, a
full-width HIRE button with its icon beside the words). Both are cards three to a row (a wrapping `UIListLayout`, so
rows can differ in height). The employee cards
(`StaffCard`: name box, role, status, cold meter, BREAK and FIRE side by side (no LOOK button), and UPGRADES). UPGRADES drops the
card down to show each stat (`StatRow`: name, value, the level squares and its own upgrade button), making that card
longer than the rest; HIDE UPGRADES folds it back (`STAFF_TOP` 246, `STAT_ROW` 100 per stat). Hire buttons say STAFF
FULL or REGISTERS FULL; the page title says to upgrade the HQ when staff is full. Pages have a title and no tip line. The order cart (YOUR ORDER) is a card inside the page, 8 px in
from its top, right and bottom, beside Tree Supplier and Catalog; it has no recent-orders list. Analytics is a board (Figma): "How today went" with TODAY / DAY n / ALL TIME pills, four tiles (EARNED, TREES SOLD,
CUSTOMERS, AVG. PRICE, each with its change from the day before), an "Earnings by hour" bar chart (12 bars, one per
in-game hour, from `Stats.Hours` in `LotService`; the best bar is gold, each bar has a tooltip; ALL TIME shows
earnings by day) and "Best sellers" by species, then **Your lot now** (rating, trees on display, lot appeal, appeal price boost, decor tip chance, line patience, car wait patience, and customers served · walked out all time). Marketing is WHOLE LOT's Marketing tab ([Marketing](MARKETING.md#the-marketing-page)). The Land page shows expansion, parking, HQ (with requirements, sales bonus and cars) and a card per extra upgrade, each with its
lock. Upgrade cards (Land, PLAYER, an area's cards and LOT UPGRADES) are tiles three to a row like Marketing's
(`UIGridLayout`, cells a third wide and 220 tall; the `LandCard` template is laid out as a tile: name, three lines,
a full-width buy button along the bottom). A locked card is grayed with a small lock in its top right corner,
so its text stays readable, and lists what it still needs one line each, ticked when met: "HQ 4 (now 1)",
"Lot Expansions 5 (now 2)", "Pumpkin Patch open".

### Decorate

`Lot.Decorate` is a 700 × 184 strip at the bottom middle (12 px up, over the bottom tiles), styled like the Carry
bar: a gold DECORATE caption and a status line top right ("Pick an item", "Placing Wreath", "No decor yet"), the
items in storage as one row that scrolls sideways (96 px tiles; with none, a hint says to buy lights and signs in the
Shop), and ROTATE, PICK UP and DONE as a centered row of 44 px pill buttons with the icon left of the words and the
key badge top right (R, X and B still work). Trees can't be picked up while decorating.

### World labels

Tree labels show the species, then the size and the price in green (no height). Customers and employees have the
grey skin of a new Roblox avatar (`Customers.SKIN_COLORS`).

### Before play

The plot picker, the lots panel and the popup: [Lots, saves and co-op](LOTS_AND_SAVES.md#the-menus-before-play).

### Popups

- **Popup** (`Lot.Popup`): a 420 wide dark card with a snow cap, a round badge (icon and color by kind: JOIN and
  CODE blue, NAME gold, errors and LEAVE red, otherwise a green tree), a Fredoka title, the body, an optional cream
  input and CANCEL / OK.
- **Invite** (`Lot.InvitePopup`): the same card with a red gift badge, "Duo Invite" (2 players), "Co-op Invite" or
  "Your team needs you", and NO THANKS / ACCEPT (`Client.TreeLot.Invites`).
- **Now entering** (`Client.TreeLot.AreaTracker`): a dark pill with a gold edge and a snow cap, the area's round tile,
  a gold NOW ENTERING caption and the area's name; 72 tall, it grows with the name. It has the `OwnScale` attribute:
  a frame uses only one UIScale and its pop animation is one, so `Fit` only scales its position and the pop scale
  goes up to `Fit.Scale()`. It is the top of the **top stack**.
- **Top stack** (`Client.TreeLot.Hud.stackTop`): the Now entering banner, the delivery timer and the toasts are one
  column, centered over the bottom buttons (`Lot.Actions`: MARKETING, DECORATE; it follows their on-screen centre), 8 px from the top and 8 px apart (spaced by their on-screen height), in that order
  (banner first, then delivery, then toasts). A piece that isn't showing gives up its spot and the ones under it slide
  up; they slide back down when it returns.
- **Toasts** (`Client.TreeLot.Hud`): 34 px tall pills with 14 px text and a 22 px badge; a gold edge on every toast (the badge keeps the kind's color); "+n more" has a
  dashed gold border drawn from strips, so it needs no image.
- **YOUR RATING** (`Lot.RatingInfo`, opened from the HUD's rating row): one row per rating part with its stars. It
  opens just left of the HUD panel, level with its top, so it never covers the HUD.
- **Delivery arriving** (`Lot.Delivery`): a plain dark pill with a gold edge (`ArtSkip`, no Figma art behind it).
- **Staff and customer card** (`Lot.Inspect`, `Client.TreeLot.CustomerTags`): a round portrait, the name, a gold caps
  line (the role and level, "CASHIER · LV 3", the same total as the Employees badge, from the `Level` attribute; or
  what the customer wants), a status line with a check (or the budget with a coin). Staff also
  get the cold meter and a full-width WARM UP (red) or BACK TO WORK (green); customers get the tree they want and
  their badges.

### Over the world

Customer cards and the selected customer's outline ([Customers](CUSTOMERS.md#customer-cards)), tree labels, bay
labels, staff name tags, the `#101 HERE` tag on a waiting car, offer tags on turkeys. All world billboards are sized
in studs (scale), so they stay the same size in the world.

### Settings

`Main.Settings` (the template's screen, restyled): one page with SOUND (four volume sliders), CAMERA (field of view,
applied to the camera) and CONTROLS (Interact and the Settings key; hidden on touch). The list has 2 px of padding
so the rows' edges aren't cut off; the tabs are 15 px.

## Phones and small screens

`Client.TreeLot.Fit` gives every top-level piece of `PlayerGui.Lot` (and the Settings window) a `UIScale` named
`Fit`:

`scale = clamp(min(width / 1000, height / 430) × (touch ? 0.78 : 1), 0.5, 1.25)`

A phone in landscape gets about 0.6 to 0.7, a 1366 × 768 desktop 1.25. A smaller scale gives a phone more design px to
lay out in (about 1250 × 550), so pieces placed from the screen size (the HUD's column, the toasts) spread out. Full-screen frames (the plot picker) scale their
children instead. Build new screens at most 1000 × 430 with offsets and they scale with everything else. A GUI
object uses only one `UIScale`, so a fitted panel must not have another (the Settings window's pop-in `Feel` scale
was removed for this).

`Fit` also scales the pixel part of each piece's `Position` (a `UIScale` makes a frame bigger but doesn't move it), so
pieces laid out side by side in design pixels stay apart at every scale: before this the side menu, Decorate and the
orders list, and the HUD and the rating card, ran into each other on a desktop (scale 1.25). The design position is
kept in the `DesignPosition` attribute; code that moves a top-level piece sets `Position` in design pixels and `Fit`
rescales it.

Buttons that pop (a `Feel` `UIScale`, `Client.Core.UIFeel`) are anchored at their centre, so they grow from the
middle: `TreeLotUIRestyle.centerFeel` re-anchors every such button not placed by a layout (or by code, like the popup's).

## Example: a new panel

1. Build a frame in `ReplicatedFirst.UILoader.Lot`, hidden, with a `Header` (with `Close`) and a `Body`, then run
   `require(ServerStorage.TreeLotUIRestyle).dialog(frame, width, height, iconName)` from the command bar (clone the
   module first: the command bar keeps old copies) to give it the shared frame.
2. In a client module:

```lua
local Menus = require(game.ReplicatedStorage.Modules.Client.Core.Menus)
local gui = game.Players.LocalPlayer.PlayerGui:WaitForChild("Lot")
local panel = gui:WaitForChild("MyPanel")

Menus.Register("LotMyPanel", panel)
panel.Header.Close.Activated:Connect(function()
	Menus.Close("LotMyPanel")
end)
-- open it from a button
Menus.Open("LotMyPanel")
```

Buttons click automatically (`Sfx`); give one the attribute `Sound = "Reward"` for another sound or `Silent = true`
for none.

## Tooltips

*Added 2026-12-01.* `Client.TreeLot.Tooltip`. An icon with no words beside it gets a tooltip: a small dark box with
a gold edge, a gold title and a line or two saying what the icon means. Anything in `PlayerGui.Lot` with a `Tooltip`
attribute (and optionally `TooltipTitle`) has one, or code calls `Tooltip.Set(object, text, title)`.

- **Mouse:** shows while the pointer is over the icon, beside the pointer, and stays on screen.
- **Touch:** a tap shows it above the icon for 3 seconds; tapping anywhere else hides it.
- **Size:** scaled like the rest of the UI (the same rule as `Fit`). The text's width is measured
  (`TextService:GetTextSize`, Builder Sans) and set, up to 260 wide, then it wraps. It isn't left to
  `AutomaticSize`: an automatic width shrinks to the room left before the screen's edge, which squeezed the
  ad badges' tooltips on phones to one letter per line.
- **Numbers stand out** (*2026-12-03*): numbers in the text are bold and colored. Money (`$1,200`) is green, a
  minus (`-20%`) red, any other number (`+15%`, `2x`, `×1.5`, `30`) gold. A sign counts only at the start of a
  word, a trailing `x` only when it ends the word, and digits inside a word (`R2`) stay plain. Widths are measured
  piece by piece, numbers in bold.
- **Rule:** no tooltip where a label already explains the thing (the HUD rows, buttons with words).
- **The rest of the game** (`PlayerGui.Main`, such as the settings button) keeps `Client.Core.Tooltip`, mouse
  only. It skips `PlayerGui.Lot`, so the two boxes never show together.

| Where | Icon | Tooltip |
| --- | --- | --- |
| Boost badges | 2x CASH, INSTANT DELIVERY | What the boost does, who started it |
| Customer card | gold gem, orange flame, people with a number | Rich customer, High Demand, family size ([Customers](CUSTOMERS.md#customer-cards)) |
| Catalog size rows | the flame on the tree picture | High Demand: customers want it today and pay more |
| Co-op rows | the airplane | Invite back |
| Catalog decor tiles | the tile | Its appeal and its ability ([Decor](DECOR.md#abilities)) |


## Boost popup

When a boost starts or gets more time while you're on the lot (2x CASH bought, the Instant Delivery pass bought or
given, an ad bought or extended), `Client.TreeLot.Boosts` shows it before it joins the tray: the badge's icon in a
big ringed circle mid-screen with "<NAME> ON!" and the time left (FOREVER for the pass), shaking for a second with
the timer ticking. The name and timer then fade, and the circle flies in an arc down to the boost's badge, shrinking
to the badge's size. A new badge stays hidden until it lands, then bumps. When time is added to a boost that's
already running (another ad bought, more 2x Cash), the badge stays where it is and the popup ("+ MORE <NAME>!", with the time added, such as
"+3:00", instead of the new total; rounded to 5 s) merges into it: the badge swells and its ring flashes white as the popup lands. Boosts already running when you join or load a
lot don't pop up: for 6 s after the lot changes (`SETTLE_SECONDS`), boosts that show up are taken as already running. It uses its own ScreenGui (`BoostPopup`, DisplayOrder 55) with the Lot screen's inset setting, so the
badge positions line up.

## Loading screen

`ReplicatedFirst.LoadingScreen` replaces Roblox's loading screen: the game icon, RUN A CHRISTMAS EMPIRE, "Loading...",
a gold progress bar, a random tip and falling snow on dark green. It fades out once the game, the character and the
lot screen are loaded (the lot screen's images get up to 3 s), never before 1.2 s and never after 8 s. Teleported in
to a co-op lot it says "Joining your co-op lot..." and stays until the player is on the lot (up to 40 s). A copy is
the teleport screen for those teleports. Colours and fonts are copied from `Content.TreeLot.Style`, because it runs
before ReplicatedStorage arrives.

## Cash popups

Every time a player earns money by doing something, the cash pile flies into their cash counter
(`Client.TreeLot.CashPopups`, `Utilities.Confetti.Cash`). The server sends `Packets.Lot.Cash { Amount, Reason }` from
`LotService.Earn` to the lot's actor: every `LotService.Action`, and `LotService.As(lot, player, fn)` around the
prompts and claims that aren't actions (ringing up a customer at the register, handing a tree to a car, accepting a
turkey offer, selling a turkey, serving a café drink, the daily reward, the Advent calendar, finishing the corn maze).

- **Claimed rewards** (quests, daily, Advent, corn maze): the full pile with confetti.
- **Everyday earnings** (sales and tips, deliveries, drinks, turkeys, selling back): a small pile of 5 bills, lower
  on the screen, quicker, no confetti or sound (the game's own sounds play). Earnings within 0.2 s add up into one
  amount (a sale and its tip), and piles take turns (at most 3 waiting; more are added to the last).
- Only the player who did it sees it, and only for money from that action itself (`lot.ActorThread`): staff,
  customers and co-op partners never set off a popup on your screen.
- Shop purchases and the maze raccoon keep their own popups (`NO_POP` in LotService). Money the lot makes on its own
  (staff, admission) doesn't pop up. The "+$X for delivering a tree" toast was replaced by the pile.
