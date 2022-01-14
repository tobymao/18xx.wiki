# Table of Contents

* [General Information](#general-information)
* [Rules Highlights](#rules-highlights)
* [Rules Clarifications](#rules-clarifications)  
* [Implementation Notes](#implementation-notes) 
* [Open Issues](#open-issues) 

***  

# <a name="general-information">General Information</a>
* Designed by Scott Petersen 
* Published by [All Aboard Games](https://all-aboardgames.com/)  
* [Rules](https://cdn.shopify.com/s/files/1/0252/9371/7588/files/18NewEngland.pdf)  
* [Map](https://18xx.games/map/18NewEngland)  
* [Tiles](https://18xx.games/tiles/18NewEngland/all)
* [Market](https://18xx.games/market/18NewEngland)  
* [BoardGameGeek](https://boardgamegeek.com/boardgame/286205/18newengland)
* [Differences from 1830](https://18xx.hcarver.com/?game_1=1830%20v3&game_2=18NewEngland)  

# <a name="rules-highlights">Rules Highlights</a>
* No auctions
* Minor company draft starts the game. Each drafted company buys a train before its first OR.
* Minor companies merge/convert to major companies
* Players always pay current market value to the bank for shares. IPO shares pay the company its par value. Treasury shares pay the company its current market value.

# <a name="rules-clarifications">Rules Clarifications</a>  

* None

# <a name="implementation-notes">Implementation Notes</a>

* Multiple express trains show up as a single train when running routes. There will be a "(2x)" or "(3x)" note at the end of the route string.
* IPO shares have the current market price listed as their price, but they will fund their company at the par price (shown at the bottom of the corporate card).
* During the first stock round, on the map, minors available for reservation are shown in cyan, reserved minors are shown in light gray, formed minors are shown in dark gray and unavailable minors (those not available until Phase 3) are shown in white.
* To issue IPO and Treasury shares on the same turn, issue Treasury shares first and IPO shares after.  (This is to avoid a bug in which issuing the IPO share would cause the share price to drop before issuing the Treasury shares.)

# <a name="open-issues">Open Issues</a>  
* [Open Issues](https://github.com/tobymao/18xx/issues?q=is%3Aissue+is%3Aopen+18NewEngland)