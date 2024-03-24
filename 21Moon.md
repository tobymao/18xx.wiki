# Table of Contents

* [General Information](#general-information)
* [Rules Highlights](#rules-highlights)
* [Rules Clarifications](#rules-clarifications)  
* [Implementation Notes](#implementation-notes) 
* [Open Issues](#open-issues) 

***  

# <a name="general-information">General Information</a>
* Designed by Jonas Jones and Scott Petersen
* Published by [All-Aboard Games](https://all-aboardgames.com/)  
* [Play Test Rules](https://docs.google.com/document/d/1MZvnXckp2bGI7sHy8lAdKJ0tJ-tQi9BNpfmfax3pGHw/edit)  
* [Map](https://18xx.games/map/21Moon)  
* [Tiles](https://18xx.games/tiles/21Moon/all)
* [Market](https://18xx.games/market/21Moon)  
* [BoardGameGeek](https://boardgamegeek.com/boardgame/308305/21moon)
* [Differences from 1830](https://18xx.hcarver.com/?game_1=1830%20v3&game_2=21Moon)  

# <a name="rules-highlights">Rules Highlights</a>

**21Moon is currently in the playtest phase. The game mechanics have been recently reworked and need to be tested. Thus games are likely to be deleted often as changes to the game rules are made.**
[Playtest Feedback Thread (BGG)](https://boardgamegeek.com/thread/2813192/21moon-playtesting-18xxgames)

* Fixed round sequence, four sets of 2 ORs, then one final set of 3 ORs.
* 1830-style private company auction.
* Corporate Round (CR) occurs after each SR. During this round, a company can issue shares to get to the 50% needed to float. Unfloated companies do not change stock price on issue/sale.
* Red hexes contain minerals which are randomly distributed when the game starts. Each mineral has a different progression per tile color. The local bases are always worth 30.
* Corporations have two bases and store their transports separately per base (2 per base). The Space Port (SP) base pays earnings to shareholders. The local base withholds earnings. One transport may be moved to the other base before running them.
* E-W bonus adds 40 earnings to each off-board area when a route includes _both_ an East and a West terminal. Additionally, the corporation receives bonus tokens for completing E-W runs that provide a further endgame bonus. Each bonus token adds 50 to the company's stock value at the end of the game. Each company may earn one token from each off-board area (there are only four tokens per area).

# <a name="rules-clarifications">Rules Clarifications</a>  

* None

# <a name="implementation-notes">Implementation Notes</a>

* Transports are referred to as "Trains" in this implementation.
* Local Bases are indicated with a highlighted token (with a shadow).
* Because you can't trade a given share twice in a stock round, there needs to be a way to keep track of which shares have been traded. In the physical game, this can be done by "tapping" a share (turning it sideways). The 18xx.games implementation also keeps track of exactly which shares have been traded. Unfortunately, it would be very intrusive to the interface to allow a player to choose between traded and untraded shares when buying from or selling to the market. Instead, the implementation will always try to sell a player's traded shares first and buy traded shares last (maximizing the player's possibilities). In addition, shares that have been traded are annotated with a "t" or "T". If all shares held have been traded, "T" is displayed and if at least one has been traded, "t" is displayed. 

# <a name="open-issues">Open Issues</a>  
* [Open Issues](https://github.com/tobymao/18xx/issues?q=is%3Aissue+is%3Aopen+21Moon)