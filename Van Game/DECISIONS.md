# Design decisions

| Decision | Why |
| --- | --- |
| **The road is folded into a spiral** | 115,000 studs in a line puts the van where physics and cameras start to shake. Folded, nothing is further than about 12,000 |
| **The driver's device runs the van** | Driving answers at once. The server checks it instead of simulating it |
| **One force and one torque, not wheels on constraints** | Steady at 115 studs/s, and the same on every device |
| **People standing are fixed to the van while it moves** | Characters slide and fall in fast vehicles. Being held still beats being thrown out |
| **Fuel is measured in studs** | The 5% rule then holds by construction, for every van and engine |
| **A tank lasts to the next station, not the next city** | With a tank per leg, gas was the only thing to pay for and selling felt pointless. The station in the middle of every leg keeps the promise |
| **Things beside the road aren't physical** | The driver's device works out the hits, like with traffic. Hundreds of posts and trees cost nothing |
| **City driving burns nothing** | Looking for the right store shouldn't strand anybody |
| **Losing is always bounded** | A raid takes 10% at most, a party that can't pay for gas on the road is towed back to the last town, a broke party gets a little help. Friends quit when one mistake ends an hour |
| **Knocked out, not dead** | Waiting out a friend's trip isn't fun |
| **Cash ends with the trip; skills, Tix and paint stay** | Every trip starts fair, and there is still a reason to come back |
| **Each player picks a gift against the whole cash** | No arguing over a shared pot at the end |
| **Giving earns the most Tix, keeping earns a trophy and a few** | Both are worth having, so the choice means something |
| **Tix are never sold** | Buying generosity would ruin it |
| **NPCs without Humanoids** | Thirteen people cost almost nothing, so phones cope |
| **Goods are paid at a counter, not when you grab them** | Money leaving at a click was easy to miss. A counter gives a clear moment: price, pay, PAID |
| **Hold to drag, let go to drop** | It is how the games our players know work, and the hand says what the item does |
| **The game always says what to do next** | New players didn't know what the van was for |
| **The party opens the shop** | Customers at any stop took the choice away. Now where and when to sell is a decision |
| **A bad spot is slow, not empty** | Nobody should wait at a van and wonder whether it is broken |
| **Punching costs reputation, not money** | It stays funny, and hurts exactly the ones who do it all the time |
| **Fists only for customers, and only when aimed at** | A bat swung at a robber must not cost the party its good name |
| **Flat pads until there are models** | The game is playable while the buildings are still being made |
| **Server Authority is off** | The van relies on the driver's device owning it |
