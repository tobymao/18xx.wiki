# Table of Contents

* [General Information](#general-information)
* [Rules Highlights](#rules-highlights)
* [Rules Clarifications](#rules-clarifications)  
* [Implementation Notes](#implementation-notes) 
* [Open Issues](#open-issues) 

***  

# <a name="general-information">General Information</a>
* Base Game Designed by Scott Petersen
* Published by [All-Aboard Games](https://all-aboardgames.com/)  
* [Rules](https://docs.google.com/document/d/105S_1JeopE9Kc-oJhfe3dYt3Y8-5SKRCBW_8vPznBxs/mobilebasic)  
* [Map](https://18xx.games/map/System18)  
* [Tiles](https://18xx.games/tiles/System18/all)
* [Market](https://18xx.games/market/System18)  
* [BoardGameGeek](https://boardgamegeek.com/thread/3238633/system18-18xx-microgame-format)
* [Differences from 1830](https://18xx.hcarver.com/?game_1=1830%20v3&game_2=System18)  

# <a name="rules-highlights">Rules Highlights</a>

**System18 is a format for 18xx microgames.**
[Playtest Feedback Thread (BGG)](https://boardgamegeek.com/thread/3238633/system18-18xx-microgame-format)

* It is up to the map designer to provide rule differences from the base System18 rules.
* System18 is expected to be published with two rulesets: Full Capitalization Rules and Incremental Capitalization Rules. These are currently unpublished, but the implementations are generally close to 18Chesapeake and 18Texas. A list of rules differences will be provided later.
* Game End: Bankruptcy (full capitalization rules), one player remains (incremental capitalization rules), Complete one full set of operating rounds after the final phase has begun (full and incremental capitalization rules)
* 1846 rules for dealing with bankrupt players' companies if it does not end the game

# <a name="map-special-rules">Map Special Rules</a>  

Northeast US (Scott Petersen)
* Full capitalization rules
* Add tiles 54, 62, X1-X2
* Remove tiles 5-6, 12-13, 205-206, 619

France (Scott Petersen)
* Incremental capitalization rules
* Add tiles X1, X3-X4

UK Limited (Scott Petersen)
* Full capitalization rules
* Remove tiles 12-13, 205-206
* Only trains of the current phase can be purchased from the bank (the “limited” aspect of this map)
* If no train is available from the bank or bank pool, the corporation is relieved of its need to own a train at the end of its turn.
* At the end of each OR (and as the last step of completing an OR), remove from the game all the unpurchased new trains of the current phase on offer from the bank (except don’t do this for the unlimited D-trains). The phase changes to the next phase as if a train of that next phase was already purchased.
* Game end: Bankruptcy or complete two full OR sets after Phase D is activated

Twisting Tracks (Scott Petersen)
* Full capitalization rules
* Use new 5-train and 6-train (revised rusting)
* Add new D trains in phases Pink, Purple, Orange, Navy
* Add tiles X1-X6, 2× 59
* Remove tiles 1-2, 7-9, 12-13, 23-29, 39-47, 53, 55-56, 61, 69, 205-206
* [NEW RULE TO IMPLEMENT] Each corporation has three extra "ticket counters." When a company's home hex is upgraded to a 14/15/619 tile, the company that upgrades it must immediately place a ticket counter in that hex as their station marker placement. Ticket counters may be placed in the same hex as a company’s own station marker (maximum one ticket counter and one station marker per company per hex). Ticket counters may also be placed following the rules for placing station markers for $25. Ticket Counters function like tokens (including blocking other companies and operating trains), but each route can only pass through ONE of the company's own ticket counters. Ticket counters can be bypassed if there is an open slot in the city or if the city contains the company's own token.

China Rapid Development (Scott Petersen)
* Incremental capitalization rules
* Add tiles X1-X9
* Remove tiles 12-13, 53, 61, 205-206
* Corporation value increases one space for each town or city tile company lays/upgrades (may lay 2 yellows or upgrade 1)
* Corporation must pay half their current market value for each build that contains a town or city (rounded up, move price after each build)
* If the corporation does not build, its value goes down one space
* There is no stock price movement for revenue

# <a name="rules-clarifications">Rules Clarifications</a>  

* None

# <a name="implementation-notes">Implementation Notes</a>

* None

# <a name="open-issues">Open Issues</a>  
* [Open Issues](https://github.com/tobymao/18xx/issues?q=is%3Aissue+is%3Aopen+System18)