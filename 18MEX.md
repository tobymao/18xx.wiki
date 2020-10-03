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

Here are some highlights of rules in 18AL (with references to the rule book):
* Players may use their Buy action during an SR turn to buy a private company from another players. (§3.2.c.4)
* Trains count towns for revenue but not for distance. (§4.2.3)
* During Phase 2 and 3 corporations can only buy one train per OR from the bank. (§4.2.5 f)
* 4D trains are like a 4 train but count cities/off-board revenue double. (§4.2.3.1)
* The 4 trains are phased out, not rusted, when the 7 train is purchased. (§4.2.5.1)
* If private companies are purchased by corporations during Phase 3 and 4, the price is 50%-150% of face value. (§4.6)
* Besides bankruptcy and bank broken, the game can also end if any corporation's market value reach $200. In case of bank
broken or market value max the game ends in the current OR. (§5)

# <a name="rules-clarifications">Rules Clarifications</a>  
* None

# <a name="implementation-notes">Implementation Notes</a>  
* How do you upgrade the Puebla hex?
    * In the physical game the Mexico City tiles are double hexes. On 18xx.games you upgrade the Mexico City hex and it will automatically update the Puebla hex with the corresponding tile.
* Los Mochos does not have an L label despite there being a special green and brown tile for it?
    * It is upgraded to yellow with a standard yellow city tile. When upgrading to green only the L labeled tile is allowed.
* Guadalajara has a special brown tile. How it it used?
    * Guadalajara uses standard city tiles for yellow and green. But when upgrading to brown it only allows the G labeled
tile.
* What about tile 470? With a CC label?
    * It is the Copper Canyon tile, and is placed using the Kansas City, Mexico, & Orient Railroad private. Once placed it cannot be upgraded.
* How do I place the Copper Canyon?
  * Click on the Kansas City, Mexico, & Orient Railroad ability in the top part, and then lay the tile in the highlighted F5 hex.
* Is "soft rust" or "hard rust" used?
  * The base rules uses obsoleteness for 4 trains, so they get to be used once when the 6½ train is bought. In 18xx.games this is called "phase out". This can be seen via the Info tab of an 18MEX game.  There are optional rules to use "normal" rust instead, but at the moment there are no support for optional rules at 18xx.games.
* What about buying/selling private companies between players?
  * 18xx.games only support doing a buy of private companies during the Stock Round. If you look below the Player charters you should see available Privates to buy. It is expected that you have reached an agreement of the buy, and the price, when you do buy a private. It is your Buy action during your Stock turn. If it turns out you were not in agreement then you have to Undo the buy. Supporting Sell during your SR turn is not planned to be supported, but as Buy is supported it might be good enough. (Note: Buy/Sell of privates between players are a rare action.)
* Where do the specific 18MEX icons come from?
  * It it icons copied from the [18xx-maker](https://github.com/18xx-maker/18xx-maker) project

# <a name="known-problems">Known Problems</a>  
* Selling two 5% shares might not affect the stock price although it probably should.
* It is not possible to exchange an owned 10% NdM versus a 5% NdM in the open market.
* Optional rules are not supported.
* [Open Issues](https://github.com/tobymao/18xx/issues?q=is%3Aissue+is%3Aopen+18MEX)