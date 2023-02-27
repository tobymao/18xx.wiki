# Table of Contents

[General Information](#general-information)  
[Implementation Notes](#implementation-notes)  
[Rules Highlights](#rules-highlights)  
[Designer Game Play Notes](#designer-notes)  
[Random Seeds](#random-seeds)  
[Open Issues](#open-issues)  

***

# <a name="general-information">General Information</a>
* Designed and Implemented by R. Ryan Driskel
* 3-6 players
* Location: Colorado, USA
* [Rules](https://drive.google.com/open?id=0B3lRHMrbLMG_eEp4elBZZ0toYnM)
* [CheatSheet](https://drive.google.com/file/d/1A6l6BgMb7ENu9_TSXskKmPsYfBuzbrU3/view?usp=drive_open)
* [Map](https://18xx.games/map/18CO)  
* [Tiles](https://18xx.games/tiles/18CO/all)
* [Market](https://18xx.games/market/18CO) 
* [BoardGameGeek](https://boardgamegeek.com/boardgame/327295/18co-rock-stock)

# <a name="implementation-notes">Implementation Notes</a>  
* 18CO is in **beta** and is available for play.
* Do not expect a perfect experience. If you encounter a bug, please report at [18xx.games New Issues](https://github.com/tobymao/18xx/issues/new/choose)
* The designer (Ryan) watches the #18xxgames channel at https://18xxgames.slack.com/, and occasionally the chat box on the 18xx.games home page.
* Salt Lake City is intentionally slightly adapted compared to the original printed map to allow for a smaller map size. It has a trivial impact on game play.
* The rules make reference to mine tokens granting a terrain discount. This was removed during playtest. Mines do not grant terrain discounts.

# <a name="rules-highlights">Rules Highlights</a> 
## Initial Auction
* The company auction continues until all players choose to pass (an "everyone is happy" auction). Companies that are not purchased are placed in the open market and may be purchased as a stock action in future stock rounds.
* Players may move previously placed bids to another company if they add at least $5 to the amount of the bid (and the new bid must be the highest bid on the selected company).
* The DSNG president certificate is auctioned with the D&RGRSB company. The DSNG floats with 20% (automatically) and the par value must be set in the green zone at 75. The DSNG has four 20% certificates and two 10% certificates, which may be purchased in any order. The DSNG begins the game with a permanent 2 train. It cannot be purchased by another corporation, but may be acquired via takeover. In all other respects it is a normal 2 train and counts against the train limit.

## Stock Round
* Corporations started in the blue zone at 40, 50, 60, or 75 float with 40% sold. Corporations started in the purple zone at 80, 90, 100, or 110 float with 50% sold. Corporations started in the brown zone at 120, 135, 145, or 160 float with 60% sold.  
* The DSNG must start at 75 (blue). The CM, CS, DPAC, DSL, and KPAC are Class III and may be started in blue, purple, or brown. The ATSF and DRG are Class II and may be started in purple or brown. The CBQ, ROCK, and UP are Class I and may only be started in brown.  
![Stock market](http://gesserit.net/misc/18COMarket.png)  
* Incremental capitalization. Shares are always bought and sold at current market value. Shares in the treasury pay dividends to the corporation; shares in the market do not pay dividends. 
* Only the president of the owning corporation may buy third-party shares from a corporation. (e.g. if corporation A owns shares of corporation B, only the president of corporation A may buy those shares. Any player or corporation may buy shares of corporation A from corporation A.)
* Corporations in the red zone of the stock market are auctioned for takeover by other corporations.

## Operating Round
* At the beginning of its operating turn, a corporation may redeem its own shares from the market, and may buy shares of other corporations from its president or the market. 
* Corporations may buy companies from players for 50-150% beginning in phase 3.
* Corporations must be able to 'see' existing track on a plain track tile in order to connect to it. This prevents corporations from branching into a line that they cannot currently access. Note that corporations may upgrade a tile to create a "bridge" that does not connect to existing track, and may always upgrade cities, towns, and villages.
* Green towns (but not villages) may be upgraded to brown cities. Towns are marked with an "upward arrow in a circle" icon.
* Corporations may lay two yellow tiles OR one yellow tile and one upgrade tile per turn. After the first E train is purchased, each corporation may only lay one tile per turn.
* Corporations gain mine tokens for laying track in mine hexes. Each mine token pays $10 to the treasury of the owning corporation if the corporation ran a train on a route (whether withheld or paid as dividends).
* If dividends are paid, move the stock market token right. If dividends paid equal at least double current market value of the corporation, additionally move the stock market token up (vertically, not further right).
* At the end of its operating turn, a corporation may issue its own shares to the market, and may sell shares of other corporations to the market.

## Trains
* Towns and villages do not count against the length of a route.
* D trains double the value of the cities they run, but may not score towns or villages. E trains have unlimited range and do score towns and villages.
* Routes from an Eastern red city to Salt Lake City gain a 100 bonus, added to revenue (to be withheld or paid as dividends).
* Discarded trains in the market may be purchased at half price. If the permanent 2 train is discarded, it is removed from the game.
* 4D trains are available after the first 5 train is purchased. 5D and E trains are available after the first 6 train is purchased.
* Corporations must own a train at the end of their turn, unless there are no trains left in the bank or market. The cheapest train in the bank or market must be purchased. Emergency money raising is a) corporation issues shares; b) president contributes cash; c) president sells shares. Third party shares may not be sold during emergency money raising. Player bankruptcy ends the game. Note that a corporation that owns the permanent 2 train may never enter emergency money raising.

## Takeovers
* If a corporation becomes president of another corporation (because it has the most shares), a takeover is immediately performed.
* When a corporation takes over another corporation, the treasury of the acquired corporation is distributed to shareholders, along with the bid, if any. The acquiring corporation may replace two of the acquired corporation's tokens, the rest are removed from the game. The acquiring corporation receives all remaining assets and its train limit is increased by 1. The acquired corporation is removed from the game and may not be restarted.

# <a name="designer-notes">Designer Game Play Notes</a> 
* There is a lot of cash flowing in this game, unlike 1830-based games.
* Not all corporations are created equal, intentionally.
* Corporations owning shares open up a lot of game play possibilities that can be missed if you ignore them.
* Players often forget the tile lay rule for upgrading plain track tiles from yellow to green/green to brown. It is easy to build a "wall" of track to prevent other corporations from accessing part of the track network.
* Upgrading towns to cities may or may not be desirable to the corporations running trains on said track.
* Use the unique track lay rules to keep opponents from using important track, such as a route to Salt Lake City.
* Be careful on competing for a route you won't be able to access. Consider investing in corporations likely to complete such routes.

# <a name="random-seeds">Random Seeds</a>  
* Seed: **1** - Denver Pacific Railway and Telegraph Company comes with a 10% share of DPAC
* Seed: **2** - Denver Pacific Railway and Telegraph Company comes with a 10% share of KPAC
* Seed: **5** - Denver Pacific Railway and Telegraph Company comes with a 10% share of CM
* Seed: **14** - Denver Pacific Railway and Telegraph Company comes with a 10% share of CS

# <a name="open-issues">Open Issues</a>  
* [Open Issues](https://github.com/tobymao/18xx/issues?q=is%3Aissue+is%3Aopen+18CO)

