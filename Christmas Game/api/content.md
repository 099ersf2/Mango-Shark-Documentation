# Content

Data modules in `ReplicatedStorage.Content.TreeLot`. Change numbers here, not in system code.

## Trees

| Member | Meaning |
| --- | --- |
| `Species` | Ordered list: `{ Id, Name, Rarity, Hq, Shape, Wholesale = { Small, Medium, Large }, Supply = { min, max }, Color?, Images? }` |
| `Sizes` | `{ "Small", "Medium", "Large" }` |
| `HEIGHT` | Feet by size: Small 4–5.5, Medium 6–7.5, Large 8–10 |
| `SIZE_PRICE` | Price factor by size: 0.75, 1, 1.4 |
| `TYPICAL_MARKUP` | Fair price = wholesale × 3 |
| `RARITY_WEIGHT` | How often customers want each rarity |
| `Get(id)` | A species or nil |
| `Resolve(id)` | A species id that exists (old ids become the first species) |
| `IsSize(s)` | True for a size name |
| `TypicalPrice(species)` | The fair Medium price |
| `RetailPrice(medium, size)` | A size's price from the Medium price |

Shipped species: **Pine** and **Birch** (Common, HQ 1, wholesale $20 / $28 / $40).

## Areas

`Content.Areas` and one module per area (`TreeLot`, `PumpkinPatch`, `Cafe`, `Mall`). See [Areas](../AREAS.md).

| Name | Meaning |
| --- | --- |
| `List` | Every enabled area, by `Order` |
| `Get(id)` | An area (enabled or not) or nil |
| `State(save, id)` / `Ensure(save, id)` | An area's saved state (read; or made and stored) |
| `Unlocked(save, id)`, `Level(save, id, track)` | Progress, from a save or snapshot |
| `Track(area, id)`, `Extra(area, id)` | One track or extra |
| `AreaOfRole(role)`, `StaffCap(save, id)` | A Staff role's area; that area's staff cap |
| `Default(id)`, `Upgrade(save)` | A fresh state; converts `save.Land` to `save.Areas` |
| Area fields | `Id, Name, Order, Enabled, Folder, Unlock = { Cost, Needs?, Text }, Tracks = { { Id, Name, Start, Levels, Custom? } }, Extras, StaffCap(state)` |

## Land

| Member | Meaning |
| --- | --- |
| `Expansions` | `{ Name, Part, Fence, Cost, Storage, Turkeys, Hq }` in order |
| `Parking` | `{ Model, Cost, Spaces, Hq, Opens?, Post? }` in order; tier 1 is free |
| `Hq` | `{ Name, Cost, Staff, Patience, Market, Customers, Needs = { Expansion, Parking, Rating, Served } }`; `Market` multiplies sale earnings, `Customers` how often cars come |
| `Extras` | Extra upgrades `{ Id, Name, Text, Cost, Hq, Needs?, Appeal? }` ([Plot and upgrades](../PLOT.md#extra-upgrades)) |
| `Extra(id)` | One extra or nil |
| `SLOT_SPACING`, `SLOT_EDGE` | Suggested tree spot grid |
| `TREE_GAP` | Trees keep this share of their combined room apart (0.75) |
| `ROTATE_STEP` | Degrees per rotate (15) |
| `KEEP_CLEAR`, `WALKWAY_WIDTH` | Space kept around the HQ, bays and computer; walkway width |
| `BASE_STORAGE`, `BASE_TURKEYS` | Before any expansion (40, 3) |

## Economy

| Member | Value |
| --- | --- |
| `START_CASH` | $1,500 |
| `DAY_SECONDS` | 480 |
| `SUPPLY_REFRESH` | 300 s |
| `SELL_BACK` | 25% of wholesale |
| `BAYS` | 4 |
| `TRUCK_INTERVAL`, `UNLOAD_SECONDS`, `RETURN_TRUCK` | 60 s, 3 s (no longer used: the truck unloads when it parks), 20 s |
| `REVIEW_WINDOW`, `START_RATING` | 40 customers per time part, 3★ |
| `FAST_LOAD`, `SLOW_LOAD` | 30 s, 90 s |
| `CHECKOUT_FAST`, `CHECKOUT_SLOW` | 15 s, 45 s |
| `VARIETY_FULL`, `DECOR_FULL`, `RATING_EASE` | 8 kinds, 75 appeal, 20 s |
| `RATING_PARTS` | `{ Id, Name, Tip }`: Variety, Delivery, Checkout, Decor |
| `GAVE_UP` | Queue → Checkout 1, Car → Delivery 1 |
| `RATING_EFFECTS`, `BLUE_EFFECT` | By star, and for a perfect 5.0: Customers, Budget, Patience, Tips ([Customers](../CUSTOMERS.md#rating)) |
| `APPEAL_MAX_BONUS`, `APPEAL_KINDS` | 10%, 6 |
| `MODES` | Solo 1, Coop 4 players |
| `MAX_SAVES`, `MAX_LOTS`, `MAX_MEMBERS`, `NAME_MAX` | 3 per mode, 6, 4, 20 |
| `Review(delivery, checkout)` | a customer's stars, `{ Delivery, Checkout }` scores |
| `TimeScore(seconds, fast, slow)`, `AmountScore(amount, full)` | 1–5 |
| `RatingOf(parts)`, `PartStars(value)` | The rating from its parts; a part's shown stars (both rounded down to 0.1) |
| `RatingEffect(rating)` | `{ Customers, Budget, Patience, Tips }` (`BLUE_EFFECT` at 5.0) |
| `Mode(id)`, `ModeOf(save)` | A mode, a save's mode |

## Customers

Spawning (`SPAWN_MIN`/`MAX`, `FIRST_DELAY`), budgets (`BUDGET_MIN`/`MAX`), High Demand (`HIGH_DEMAND_*`), switching and
settling (`POPULAR_SWITCH`, `SETTLE_SIZE`, `SETTLE_ANY`, `IN_STOCK_WEIGHT`, `OUT_OF_STOCK_WEIGHT`), `SIZE_WEIGHT`,
`TIP_SHARE`, patience (`QUEUE_PATIENCE`, `FULL_LINE_WAIT`, `CAR_PATIENCE`), carrying orders without prompts
(`AUTO_PICKUP_RANGE`, `AUTO_PICKUP_DELAY`, `AUTO_LOAD_RANGE`), browsing (`BROWSE_SECONDS`,
`BROWSE_LOOKS`, `SEARCH_SECONDS`, `SEARCH_STEP`), walking and driving (`WALK_SPEED`, `CAR_SPEED`), families
(`FAMILY_CHANCE`, `FAMILIES`, `KID_SCALE`, `FAMILY_WALK_SPEED`), rich customers (`RICH_CHANCE`, `RICH_BUDGET`,
`RICH_PICK_BEST`, `RICH_TIP`, `RICH_TURKEY`, `GOLD`, `GOLD_DARK`), traffic (`TRAFFIC_GAP`, `TRAFFIC_MAX`,
`TRAFFIC_SPEED`), `CAR_COLORS`, `SHIRT_COLORS`, `SKIN_COLORS`, `NAMES`, and `Lines` (everything customers say).

## Marketing

| Member | Meaning |
| --- | --- |
| `PEDESTRIAN_GAP`, `PEDESTRIAN_MAX`, `WALK_SPEED` | People on the sidewalk: seconds apart, at once, walk speed range |
| `WALK_IN_CHANCE`, `WALK_IN_MAX`, `WALK_IN_BUDGET`, `WALK_IN_SIZES` | Walk-ins: chance per passer-by on the lot's side, at once, budget scale, sizes they buy |
| `MAX_AD_SECONDS` | Most ad time that can be left |
| `Signs`, `Ads` | `{ Id, Name, Cost, Hq, Text, Foot, WalkIn, Customers, Bus }`; ads also `Seconds` |
| `Get(id)`, `IsAd(id)`, `AdCost(ad, market)`, `Bonus(save)` | Lookups, an ad's price at an HQ, everything owned and running added up |

## Staff, Turkeys, Decor, Quests, Shop

| Module | Members |
| --- | --- |
| `Staff` | `Roles` (`Cashier`, `LotWorker`: `Name`, `Hire`, `UpgradeBase`, `Stats`), `ROLE_ORDER`, `MAX_LEVEL`, `UPGRADE_GROWTH`, `FIRE_REFUND`, `Looks`, `NAMES`, `StatValue(info, level)`, `UpgradeCost(role, level)` |
| `Turkeys` | `Stages`, `GOLD_CHANCE`, `GOLD_VALUE`, `OFFER_CHANCE`, `OFFER_RANGE`, `OFFER_PATIENCE`, `BIRDS`, `AUTO_ACCEPT` (15–250%), `AUTO_DECLINE` (0–115%, shown as -100% to +15%), `RulesFor(rules, kind)`, `AutoDecision(rules, kind, amount, value)`, `WANDER_RADIUS`, `WANDER_PAUSE`, `WALK_SPEED`, `BuyPrice`, `Stage(age)`, `Value(age, gold)`, `Scale(age)` |
| `Decor` | `Items` (`{ Id, Name, Category, Cost, Appeal, Ability? = { Kind, Amount } }`), `APPEAL_FULL`, `MAX_PLACED`, `ABILITIES` (`Tips`, `Line`, `Car`: `{ Name, Max, Text }`), `ABILITY_ORDER`, `Get(id)`, `Abilities(placed)`, `AbilityText(item)` |
| `Quests` | `COUNT`, `HOUR`, `POOL`, `BONUS_SHARE`, `DAILY`, `Get(kind)` |
| `Shop` | `Items` (`{ Key, Kind, Id, Price, Section, Name, Icon, Cash?, Ribbon?, Text? }`), `BOOST_SECONDS`, `BOOST_MULTIPLIER`, `BOOST_MAX_SECONDS`, `EXPRESS_INTERVAL` (no longer used), `Get(key)`; Scribe fragment: `Template` (`CashBoostEnds`, `ShopCash`), `Products`, `Passes` ([Shop](../SHOP.md)) |

## Style and Icons

`Style` holds the lot's UI colours (`Frame`, `Go`, `Locked`, `Gold`, `GoodText`, `BadText`, `Toast`, `ToastBad`, …).
`Icons` maps icon names to image ids ([UI](../UI.md#the-look)).
