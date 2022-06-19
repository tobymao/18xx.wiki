# Table of Contents

* [General Information](#general-information)
* [Rules Highlights](#rules-highlights)
* [Implementation Notes](#implementation-notes)
* [Open Issues](#open-issues)

***  

# <a name="general-information">General Information</a>

* Designed by Love Brandefelt
* [Rules](https://boardgamegeek.com/filepage/236903/official-rules)  
* [Map](https://18xx.games/map/1877-stockholm-tramways)  
* [Tiles](https://18xx.games/tiles/1877-stockholm-tramways/all)
* [Market](https://18xx.games/market/1877-stockholm-tramways)  
* [BoardGameGeek](https://boardgamegeek.com/boardgame/358601/1877-stockholm-tramways)

# <a name="rules-highlights">Rules Highlights</a>

1877: Stockholm Tramways borrows many rules from 1862 and 18Ireland.

From 1862 it borrows:
* There are no private companies.
* Players can not go bankrupt.
* Not all companies are available at the start of the game.
* Companies are started via auction.
* A share may not be sold in the same stock round as it was purchased.
* Each revenue location may only be counted once.
* Mergers, including how the new share price is calculated and how shares are traded.
* Game ends via reaching the maximum stock price or at the end of the OR set after the purchase of the first 10H train.
* In the final OR set companies can only run trains and pay dividends.

From 18Ireland it borrows hostile takeovers.

It also has:
* Hex trains
* Buying shares of a newly merged company for half their price.
* An extra train purchase round when the game end is triggered.


# <a name="implementation-notes">Implementation Notes</a>

The color of a company's home station location indicates in which phase it becomes available.

| Color of home station location | Phase available |
|--------------------------------|-----------------|
| Yellow                         | 2               |
| Green                          | 3               |
| Brown                          | 6               |

# <a name="open-issues">Open Issues</a>

* [Open Issues](https://github.com/tobymao/18xx/issues?q=is%3Aissue+is%3Aopen+1877-stockholm-tramways)
