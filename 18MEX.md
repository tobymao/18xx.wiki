# Table of Contents

[General Information](#general-information)   
[Rules Highlights](#rules-highlights)   
[Rules Clarifications](#rules-clarifications)   
[Implementation Notes](#implementation-notes)   
[Known Problems](#known-problems)   

***

# <a name="general-information">General Information</a>
* Designed by Mark Derrick 
* [Rules](https://secure.deepthoughtgames.com/games/18MEX/rules.pdf)  
* [BoardGameGeek](https://boardgamegeek.com/boardgame/18485/18mex)  

# <a name="rules-highlights">Rules Highlights</a>
[Compare 18MEX to another 18xx](https://18xx.hcarver.com/?game_1=18MEX#)

If you want an Q&A about the differences of 18MEX to "standard" 18xx, check out Appendix 1 in the rule
book.

Here are some highlights of rules in 18MEX (with references to the rule book):
* Players may use their Buy action during an SR turn to buy a company from another player. (§3.2.c.4)
* Trains count towns for revenue but not for distance. That means that any legal route including up to a max number of cities/off-board 
 may include any number of towns, both before, after, and in-between. (§4.2.3)
* During Phase 2 and 3 corporations can only buy one train per OR from the bank. (§4.2.5 f)
* 4D trains are like a 4 train, that is it counts towns for revenue but not for distance. The difference compared to a regular 4 train is that it counts cities/off-board revenue double. Town revenue is not doubled. **Note! The 18MEX 4D works as the 18AL 4D, and not as the 18MS one.** (§4.2.3.1)
* The 4 trains are phased out, not rusted, when the second 6 train (named 6' in this implementation) is purchased. (§4.2.5.1)
* Major corporations may lay up to two yellow tiles, or do one upgrade. (§4.3c)
* A major corporation that starts its OR with at least one train receives mail revenue to its treasury. The mail revenue is the current value of their home city. Mail revenue is received at the very beginning of the corporation's OR - that is, before the tile lay/upgrade. (§4.3.1)
* Companies may be purchased by corporations for 50%-150% of face value. (§4.6)
* Besides bankruptcy and bank broken, the game can also end if any corporation's market value reach $200. In case of bank
broken or market value max the game ends at the end of the current OR. (§5)
* Minors (A, B, C) are purchased during the initial auction. Some special rules:
    * They always have a 2 train (and thus can run for revenue in the first OR) and cannot buy any more.
    * In an OR the companies act first (revenue), then minors, and finally corporations.
    * During an OR a minor acts like a corporation, with the following exceptions:
        * They only has one token
        * They can only lay one yellow tile or an upgrade
        * They cannot buy or sell trains or companies
        * They always pay 50%-50%, with half going to minor's treasury and half going to the president
        * Minors cannot be sold, and have no shares
        * When the fifth 3 train (which is the first 3' in this implementation) is bought the minors are closed, their home tokens removed and their treasury is given to the corresponding major corporation (A and B -> NdM, C -> UdY). The minor's owner receive a trade-in share in compensation (A and B -> 5% NdM, C -> 10% UdY) while the corresponding company is closed.
See §5.2 for details.
* NdM has some special rules:
    * Players cannot buy or sell shares until phase 3½, that is until after the minors have closed. (§5.1)
    * Its train limit is one higher than all other major corporations. (Table I)
    * It may buy or sell trains only at face value. (§4.3.4d)
    * If it has floated when the first 5 train is bought, there will be an NdM merge event which **might** result in one corporation merging into NdM. See §5.3 for details.
      * Note! PAC and TEX, as US companies, cannot merge into NdM. Also, the president of the NdM may not merge a corporation they control into the NdM.
* The 5% shares in NdM do not affect stock price when sold. They are also not counted towards the certificate limit, even if a single player owns both. Their market value and revenue are equal to half of a 10% NdM share, rounded up to the nearest dollar.

# <a name="rules-clarifications">Rules Clarifications</a>  
* None

# <a name="implementation-notes">Implementation Notes</a>
* Why can't I sell 5% NdM at the same time as 10% NdM?
    * It is an implementation simplification. But as 5% shares does not affect stock price it should not be a practical problem as you can sell any number of shares. Just remember to sell them in correct order as selling the 10% share(s) might lower the price you get for selling the 5%.
* How do you upgrade the Puebla hex?
    * In the physical game the Mexico City tiles are double hexes printed on a single piece of paper. On 18xx.games when you upgrade the Mexico City hex, the Puebla hex will automatically be upgraded with the corresponding tile.
* Los Mochos does not have an L label despite there being special green and brown tiles for it?
    * It is upgraded to yellow with a standard yellow city tile. When upgrading to green only the L labeled tile is allowed.
* Guadalajara has a special brown tile. How it it used?
    * Guadalajara uses standard city tiles for yellow and green. But when upgrading to brown it only allows the G labeled
tile. Note! Guadalajara can be upgraded to gray as other normal brown cities that use the brown "spider" tile, even though this does not increase the value of the city.
* What is tile 470 labeled CC?
    * It is the Copper Canyon tile, and is placed using the Kansas City, Mexico, & Orient Railroad company. Once placed it cannot be upgraded.
* How do I place the Copper Canyon?
  * When operating the corporation that own this company, click on the Kansas City, Mexico, & Orient Railroad ability in the top part of the screen (not on the corporation charter), and then lay the tile in the highlighted F5 hex in the preferred orientation. Note that it does not have to connect to existing track, and the owning corporation does not need to have connection to the tile. If you change your mind you can always click on the ability again to do normal tile lay.
* Is "soft rust" or "hard rust" used?
  * The base rules "soft" rust (phase out) 4 trains, which may be used one more time after the 6' train is bought. Phased out trains may not be purchased by other corporations and do not count against the train limit. The optional rule to "hard" rust has not been implemented on 18xx.games.
* What about buying/selling companies between players?
  * 18xx.games only support doing a **Buy** of  companies during the Stock Round. If you look below the Player charters you should see available companies to buy. It is expected that you have reached an agreement about the buy, and the price, when you do buy a company. This counts as your Buy action during your Stock turn. If this is done without agreement, use the Undo tool to roll back the game. Supporting Sell during your SR turn is not planned to be implemented, but as Buy is supported it might be good enough. (Note: As a practical matter, players almost never sell companies to each other.) Note that minors may not be sold to other players./
* Where do the specific 18MEX icons come from?
  * They are icons copied from the [18xx-maker](https://github.com/18xx-maker/18xx-maker) project.

# <a name="known-problems">Known Problems</a>  
* It is not possible to swap a 10% NdM for a 5% NdM in the open market (i.e. you can't sell half of a 10% share).
* If a player owns both 5% shares, the interface presents this as if they owned a single 10% share. The player may still sell one 5% share, and selling either or both does not change the stock price.
* Optional rules are not supported.
* [Open Issues](https://github.com/tobymao/18xx/issues?q=is%3Aissue+is%3Aopen+18MEX)