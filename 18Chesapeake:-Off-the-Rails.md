18Chesapeake: Off the Rails is in beta on 18xx.games.

# Table of Contents

[General Information](#general-information)  
[Rules Clarifications](#rules-clarifications)  
[Implementation Notes](#implementation-notes)

***

# <a name="general-information">General Information</a>
* Designed by Scott Petersen  
* Published by [All-Aboard Games](https://all-aboardgames.com/)  
* [Base Rules](https://www.dropbox.com/s/x0dsehrxqr1tl6w/18Chesapeake_Rules.pdf) and 
  [OTR Rules](https://www.dropbox.com/s/ivm4jsopnzabhru/18ChesOTR_Rules.png)
* [Map](https://18xx.games/map/18Chesapeake)  
* [Tiles](https://18xx.games/tiles/18Chesapeake/all)
* [Market](https://18xx.games/market/18ChesapeakeOTR) 
* [BoardGameGeek](https://boardgamegeek.com/boardgame/328829/18chesapeake-rails)  

# <a name="rules-clarifications">Rules Clarifications</a>  

### Bank
* $12,000 bank.

### Stock Market
* New 1882-style stock market.
* 6 possible par values: 67, 71, 76, 82, 90, 100.
* Companies in yellow don't count against the owner's cert limit.
* Companies in orange are like yellow, and the president can own more than 60%.
* Companies in brown are like orange, and the president can purchase multiple shares from the IPO and/or bank pool in a single buy action.

### Stock Round.
* Player actions are now sell-buy-sell, instead of sell-buy.
* Companies float at 50%, not 60%.

### Trains
* 2 fewer of 2-trains, 3-trains, 4-trains, and 1 fewer 5-train.
* The D-train now costs $1100, with a $300 discount for trade-ins.
* Do not export trains.

### Game End
* In addition to the normal gane-end conditions, when any company reaches the "300 Game End" space, end the game at the end of that round. If it happens to an "all sold" company at the end of the stock round, the game ends immediately.

# <a name="implementation-notes">Implementation Notes</a>  
* [Open Issues](https://github.com/tobymao/18xx/issues?q=is%3Aissue+is%3Aopen+18Chesapeake) 