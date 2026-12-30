# Security

What the server checks. A new feature needs a line here if a client can ask for it.

| Request | Checks |
| --- | --- |
| Driving | Speed against the van's top speed, jumps, and falling through the ground. Three bad samples put the van back |
| Walking in the back | The place a device sends is moved inside the `CargoZone` before anybody else sees it |
| Turbo, glove box | In the right seat, upgrade owned, recharged. One find per city |
| Grab, stock, pocket | Type, rate, reach from the head, who holds it, room, and that it is paid for |
| Take goods in a store | Type, rate, reach, stock left. The price is written by the server |
| Pay | At the register, cash for everything on the counter. The server decides what lies on it |
| Held item | Dropped past 14 studs from its holder, and its speed is capped |
| Attack | Weapon really in hand, pace, where the shot starts, distance, angle, walls. Peaceful people only when aimed at, within 24°. Families, children and grandparents never |
| Bumping a car, near miss | Really the driver, car near the van, speed, once per car, rate |
| Pay the fine | Wanted, rate, cash. The server knows the price |
| Open or close the shop | Distance, rate, van parked, on a trip |
| Serve a customer | Distance, not knocked out, the goods are really taken |
| Shop and upgrades | At the desk, van parked on the lift, city, cash; prices come from the server |
| Refuel | Nozzle really in hand, its distance to the cap and to its pump, van parked, cash. Charged by what went in, rounded up |
| Ending | Phase, one choice each, the party can afford it |
| Party codes | Format and rate. An invite's launch data can be faked, so it is only ever tried as a code |
| Settings | Known names only, finite numbers, held inside a range |

Cash, stock and fuel live on the server. Clients see them as attributes, and changing one locally changes only their own
screen.
