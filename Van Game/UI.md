# UI

A corner shop on wheels. Every kind of information is one real thing from a shop or a road, so players know it without
reading.

| Information | Drawn as |
| --- | --- |
| Money and prices | Yellow price tag |
| The trip, and what to do next | Green highway sign with a yellow sign hanging under it |
| Open or closed | The sign on a shop door |
| Customers' orders | Paper tickets on a rail |
| Speed, gas and the van's health | Dashboard with a round dial |
| A menu | Shop front: red and white awning, a sign on the roof, a red button to close, or a blue one to go back |

Everything has a dark ink outline. Buttons are thick and sink when pressed. Green means go, open or done; yellow is a price
or the main button; red is stop or trouble; blue is the car shop.

## At a glance

| | |
| --- | --- |
| Screens | Built in `StarterGui`. Pieces to copy are in `Templates` and `MenuTemplates` |
| Code | `Client.UI.Kit`, `Client.UI.Hud`, `Client.UI.Menus` |
| Look | `Content.Style` (colors, fonts, text sizes, motion), `Content.Icons` (drawn from shapes, nothing to upload) |
| Fonts | Denk One for signs and buttons, Nunito for sentences, heavy Nunito for numbers |

## The HUD

| Where | What | Module |
| --- | --- | --- |
| Top | Progress along the road, and under it **what to do next** | `TripStrip`, `Guide` |
| Top left | The party's money and what this town pays extra for | `Cash`, `TripStrip` |
| Under the money | Reputation in stars, open or closed, and how good the spot is | `ShopStatus` |
| Under the money, while wanted | The fine, and the key that pays it | `FineTag` |
| Beside the trip bar | Siren while the police are called, coming (with the distance) or here | `PoliceAlert` |
| Middle, for a moment | Wrong way | `WrongWay` |
| Over the road | Near misses and their combo | `NearMiss` |
| Top right | Customers' orders | `Orders` |
| In the world | A green sign on the place the next step is about | `Guide` |
| Middle | What you point at: name, detail and the main action | `Crosshair` |
| Bottom right | Weapon keys, Punch, Free the mouse | `Keys` |
| Bottom left | Driving and seat keys, and what using the held item does, such as Heal | `Keys` |
| Right | The receipt after paying | `Purchases` |
| Bottom | Pockets that hold something. In a seat: speed, van and gas | `Hotbar`, `Dashboard` |

The mark on the gas bar is how much the drive to the next city takes. The dials on the van's own dash show the same numbers.

### Messages

`Notify.Toast(player, text, kind)` on the server. Kind `Alert` is for what nobody may miss: big, at the top, two at most. Every other
kind is small and sits just above the speedometer: two at a time, and one in a seat or on a phone. They take turns, and `Bad` ones don't wait.

### How long words stay

`Content.Reading` decides it for every popup, speech bubble and cutscene line: 3.5 to 10 seconds, longer for longer text. In a cutscene a line stays 2 to 4 seconds
after its last letter. New UI with words uses `Reading.For(text)`.

### Keeping it calm

`Client.UI.Hud.Calm` knows when the screen has to stay quiet. A new card or sign asks it before it shows.

| When | What makes room |
| --- | --- |
| At speed | Shop sign, stars, town card and XP bar. The yellow sign goes after 6 seconds |
| There is a fine to pay | The siren beside the trip bar: the fine says it already |
| A fine or no gas, on a phone | The town card |
| An event, on foot | The yellow sign |
| On foot | The card of a hitchhiker ahead |

In a seat an event is told once in the strip at the top. Its small tag comes after that.

In a low window the key list at the bottom left leaves out the least needed keys, so it never covers the cards above it.

### The menu

The Menu button opens a grid of squares: Party, Daily, Book, Horn, Skills, Class, Recycle, Store and Settings, in the middle of a darkened screen.
During a trip Class is hidden, and Recycle shows only when somebody in the party is a Recycler. A square opens its window, and
the arrow returns to the grid. `Glovebox.Open("Horn")` goes straight to one.

### Voices

People make sounds while their speech bubble writes itself: the gibberish in `Assets.Sounds.Speach`, at a pitch that stays theirs.
There are other recordings for questions, angry and scared people, and aliens. Who uses which is in `Content.Voices`; `Client.Npc.Babble` plays them. Text between `*stars*` is silent.

`Guide.STEPS` is an ordered list; the first step that applies is shown. Add one there when a new system gives the party
something to do.

## How it is told things

UI never requires another client system, and none of them requires the UI. They fire signals in
`Client.Core.ClientSignals`; the UI listens. Trip facts come from `Shared.TripState`, the van's from the attributes on its
model.

## The van in menus

The car shop shows the van itself, not a drawing. `ServerHelpers.VanDisplays` copies every van model, without
scripts and physics, to `ReplicatedStorage.Assets.VanDisplays` when the server starts. Change a van model and the menus follow.

```lua
VanPicture.Show(viewport, { Tier = "Small", Paint = "Cream", Levels = { Turbo = 1 }, Yaw = 215 })
```

- An upgrade you look at is already on the van, and the van turns to show it (`YAWS` in `Menus.CarShop`).
- `Yaw` is where you stand: 0 looks at the back doors, 180 at the nose.
- The loading screen still uses a drawing (`Kit.VanArt`), because the models aren't there yet.

## Rules

- Drawn for an 844 × 390 phone and scaled up from there (`Kit.Scale`). Buttons are 44 px or more on the smallest phone.
- The HUD grows more slowly than the screen, menus grow with it, and a menu on a small phone gives up its margins first.
- `Kit.Scale` also thickens `Path2D` lines. A `UIScale` alone leaves icons thin on a big screen.
- Every button goes through `Kit.Press`, so it dips, clicks and shows a ring on a gamepad.
- Keys are never written as text: `Kit.Glyph` reads the action's bindings and shows the right one for the player's device.
- **Less movement** in the settings, or the device's own option, stops everything from moving (`Kit.Motion`).
- One menu at a time. World prompts are off while one is open.

## Prompts

Any `ProximityPrompt` with `Style = Enum.ProximityPromptStyle.Custom` is drawn as a pill from its `ActionText` and
`ObjectText`. It sits on the thing that is lit, stays on the screen when that thing is only half in view, and never covers
the crosshair. On touch the pill is a button too. With a mouse it is not, so a click near a prompt still
grabs or punches.

**On touch the big hand button presses it as well** when there is nothing to pick up: it says Open, Drive or Pay, and holding it counts
for prompts that need a hold. In the moving van a pill doesn't follow its thing but stays under the crosshair.

## Highlights

`Client.UI.Hud.Highlights` lights up yellow whatever the prompt on screen belongs to. Prompts often sit on something
invisible, so it picks what to light:

| Prompt | Lit |
| --- | --- |
| A seat | The cab door on that side. From the back of the van, the chair |
| Back doors | Both |
| Freezer, curtain, lamp, fuel cap, front bumper | The whole thing |
| A person | Them |
| Car shop desk, doorbells and other markers | The nearest thing you can see |
| Glove box | It has no prompt: it lights up, with its key, when the passenger looks at it |

To choose yourself, put an `ObjectValue` named `Lights` in the prompt and point it at a model or part. Things to pick up
or buy are lit the same way by `Client.Items.ItemViews`. What you already hold has a thin white line. An item you point at shows
all its keys beside it, one you hold only the main one; the rest are at the bottom left.

### Doors of the van

Looking right at a door picks that door, up to `SEAT_REACH` or `DOOR_REACH` studs away (17, in `Content.Vans`), and the
van's other prompts step aside. Not looking at one, the closest counts within `NEAR_REACH` (9).

## The mouse

`Client.Core.Pointer` hides the cursor during a trip. **Control** sets it free for the chat, the player list and buttons:
tap to keep it until the next tap, or hold it for as long as you need. Clicks do nothing in the world meanwhile. Menus
free it by themselves. Roblox's shift lock is off (`StarterPlayer.EnableMouseLockOption`).

## Touch

`Client.UI.Hud.TouchControls` shows one button per action that makes sense right now, around Roblox's own jump button.
A button is a row in its `BUTTONS` table: input context, action, slot, and when to show it.

| When | Left thumb | Right thumb |
|---|---|---|
| On foot | Roblox's thumbstick, Run | Grab, Jump |
| Holding something | the same | Drop, Throw, Turn, Pocket, Stock all, Weld |
| Weapon out | thumbstick, Run | Attack, Aim, Reload, Take out |
| Driving | Left, Right | Gas, Brake (hold to reverse), Drift, Horn, Lights, Get up |
| Riding | look around by swiping | Get up, Glove box, Curtain |

- The big button's word follows what it would do: Grab, Drop, Place, Put back, Heal, Punch, or what the
  prompt on the screen does.
- Place puts one thing on the shelf you look at. Stock all empties the box or your pockets.
- While driving, `Client.Van.TouchDrive` hides the thumbstick and jump button and turns the pedals into the seat's throttle
  and steering.
- Run and Aim switch on and off with a tap, and switch off by themselves when their button goes away.

## Settings

Three groups, one on screen at a time: **Sound**, **Camera**, **Comfort**. A row is a bar to drag (click anywhere on it to jump
there; left and right on a gamepad) or a switch. The pieces are `Slider` and `Toggle` in `MenuTemplates`.

`Kit.Settings.Options` lists them, each with its `Group`. Each is an attribute on the player (`SettingFieldOfView`). `Client.Core.SavedSettings`
and `Systems.Trip.SettingsSave` save them. A new option needs a row in `Options` and its range in `SettingsSave`.

## Limits

- Phones stay on their side (`StarterGui.ScreenOrientation` is `LandscapeSensor`). Upright isn't designed for.
- Tested in Studio's device simulator (iPhone 7, iPhone 16 Pro Max, iPad), not on real devices.
