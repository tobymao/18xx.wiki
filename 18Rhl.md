# Table of Contents

[General Information](#general-information)   
[Rules Highlights](#rules-highlights)   
[Rules Clarifications](#rules-clarifications)   
[Implementation Notes](#implementation-notes)   
[Known Problems](#known-problems)   

***

**This is still under development and has not yet reached alpha**

# <a name="general-information">General Information</a>
* Designed by Wolfram Janich
* [Rules](https://18xx-marflow-games.de/onewebmedia/18Rhl%20-%20Rules%20%20EN.pdf)
* [Map](https://18xx.games/map/18Rhl)
* [Tiles](https://18xx.games/tiles/18Rhl/all)
* [Market](https://18xx.games/market/18Rhl) 
* [BoardGameGeek](https://boardgamegeek.com/boardgame/29278/18rhl-rhinelande)  

# <a name="rules-highlights">Rules Highlights</a>
[Compare 18Rhl to another 18xx](https://18xx.hcarver.com/?game_1=18Rhl#)

* A short description can be found on [Marflow Games' home page](https://18xx-marflow-games.de/english-new/games/18rhl.html).

* Rhine can be passed in 4 places - the remaining Rhine edges are impassible through the whole game.
  * The edge between C8 and B9 (Wesel) can be passed by laying tiles in each hex. C9 requires a one time upgrade cost of 30M, and the first tile must have an exit that goes towards B9.
  * The three Rhine Metrpolis hexes (D9 Duisburg, F9 Düsseldorf, I10 Köln) start as hexes with 3 city slots, although the 2 on one side of Rhine is the same city (and can therefor not be part of the same route). When upgraded to green this means that a train ferry (Trajekt) makes it possible for routes to pass from one side to the other using the ferry, but for a cost of 10M. When upgraded to brown and gray the hexes becomes a single city and a regular bridge is built across Rhine.

# <a name="rules-clarifications">Rules Clarifications</a>  

* The following red hexes have special handling if tokened:
  * Münster and Minden - if tokened by another corporation these are worth 0.
  * Boxtel - similar to Münster and Minden, worth zero if tokened by another corporation.
  * Roermond - similar to Münster and Minden. Also, the ERh bonus cannot be gained if tokened by another corporation.
* Venlo and Siegerland does give off-board revenue even if tokened by another corporation. And Siegerland can be the Steel mill part of a Montan Bonus.
* The following applies to the three Rhine Metropolis (Duisburg, Düsseldorf, Köln) hexes:
  * When they are a yellow hex the East side of Duisburg and East side of Düsseldorf has two city slots belonging to the same city. For Köln the two West city slots are both Köln. This means that you are not allowed to have a route contain both the north and south city slot of the same city. But running from one of them to the other side is OK (if you managed to pass Rhine in some other hex).
  * When they are a green hex it is now one city with three slots. Any token is regarded as being on both East and West side. If a route enters the hex from one direction and leaves from the other (East to West or reverse) then the ferry (Trajekt) is used which gives 30 in revenue instead of the 40 you get if you stay on one side.
  * When they are a brown or gray hex it is now a normal city with multiple slots. The ferries have been rusted and replaced with a real bridge.
  * More information can be found [on the BGG rule forum](https://boardgamegeek.com/thread/2553217/clarification-river-crossing-rules).
# <a name="variants">Variants and Optional Rules</a>  

* All variants in the rule book are supported.

# <a name="implementation-notes">Implementation Notes</a>

* TBD

# <a name="known-problems">Known Problems</a>
* Corporation that becomes president less after a bankruptcy probably crashes the game; work is ongoing to fix this.
* [Open Issues](https://github.com/tobymao/18xx/issues?q=is%3Aissue+is%3Aopen+18Rhl)