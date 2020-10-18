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
* Players may use their Buy action during an SR turn to buy a private company from another players. (§3.2.c.4)
* Trains count towns for revenue but not for distance. That means that any legal route including up to a max number of cities/off-board 
 maybe include any number of towns, both before, after and in-between. (§4.2.3)
* During Phase 2 and 3 corporations can only buy one train per OR from the bank. (§4.2.5 f)
* 4D trains are like a 4 train, that is it counts towns for revenue but not for distance. The difference compared to a regular 4 train is that it counts cities/off-board revenue double. **Note! The 18MEX 4D works as the 18AL 4D, and not as the 18MS one.** (§4.2.3.1)
* The 4 trains are phased out, not rusted, when the second 6 train (named 6' in this implementation) is purchased. (§4.2.5.1)
* Major corporations may lay up to 2 yellow tiles, or do an upgrade. (§4.3c)
* A major corporation that starts its OR with at least one train receives mail to its treasury. The mail is the current revenue for their home city for the current phase. The mail is received at the very beginning of the corporation's OR - that is, before the tile lay/upgrade. (§4.3.1)
* If private companies are purchased by corporations during Phase 3 and 4, the price is 50%-150% of face value. (§4.6)
* Besides bankruptcy and bank broken, the game can also end if any corporation's market value reach $200. In case of bank
broken or market value max the game ends in the current OR. (§5)
* Minors (A, B, C) are part of the private company sale during the initial auction. Some special rules:
    * They always have a 2 train and cannot buy any more.
    * In an OR the privates act first (revenue), then minors and finally majors.
    * During an OR a minor acts like a major:
        * It only has one token, its home token
        * It can only lay one yellow tile or an upgrade
        * They cannot buy or sell trains
        * They cannot buy private companies
        * They always pay 50%-50%, with half going to minor's treasury and half going to the president
        * Minors cannot be sold, and have no shares - the private represent the control of the minor
        * Then the fifth 3 train (which is the first 3' in this implementation) is bought the minors are closed, their home tokens removed and their treasury is merged into the corresponding major corporation (A and B -> NdM, C -> UdY). The minor's owner receive a trade-in share in compensation (A and B -> 5% NdM, C -> 10% UdY) while the corresponding private is closed.
See §5.2 for details.
* NdM has some special rules:
    * Shares cannot be bought/sold in the stock market until phase 3½, that is until the minors have closed. (§5.1)
    * Its train limit is one higher than all other major corporations. (Table I)
    * Trains bought from or sold to another corporations must be bought/sold at exactly face value. (§4.3.4d)
    * If NdM has floated, when the first 5 train is bought, there will be an NdM merge event which **might** merge one corporation into NdM. See §5.3 for details.
      * Note! PAC and TEX will never merge into NdM. Also, the corporations controlled by the president of the NdM will never merge into NdM.
* The 5% shares in NdM do not affect stock price when sold. They are also not counted towards the certificate limit. Market price and revenue are of course like a half 10% NdM share.

# <a name="rules-clarifications">Rules Clarifications</a>  
* None

# <a name="implementation-notes">Implementation Notes</a>
* Why can't I sell 5% Ndm at the same time as 10% Ndm?
    * It is an implementation simplification. But as 5% shares does not affect share price it should not be a practical problem as you can sell any number of shares. Just remember to sell them in correct order as selling the 10% share(s) might lower the price you get for selling the 5%.
* How do you upgrade the Puebla hex?
    * In the physical game the Mexico City tiles are double hexes. On 18xx.games you upgrade the Mexico City hex and it will automatically update the Puebla hex with the corresponding tile.
* Los Mochos does not have an L label despite there being special green and brown tiles for it?
    * It is upgraded to yellow with a standard yellow city tile. When upgrading to green only the L labeled tile is allowed.
* Guadalajara has a special brown tile. How it it used?
    * Guadalajara uses standard city tiles for yellow and green. But when upgrading to brown it only allows the G labeled
tile. Note! Guadalajara can be upgraded to gray as other normal brown citites that use the brown "spider" tile.
* What about tile 470? With a CC label?
    * It is the Copper Canyon tile, and is placed using the Kansas City, Mexico, & Orient Railroad private. Once placed it cannot be upgraded.
* How do I place the Copper Canyon?
  * When operating the corporation that own this private, click on the Kansas City, Mexico, & Orient Railroad ability in the top part (not on the corporation charter), and then lay the tile in the highlighted F5 hex in the preferred orientation. Note that it does not have to connect to existing track, and the owning corporation does not have connection to it. If you change your mind you can always click on the ability again to do normal tile lay.
* Is "soft rust" or "hard rust" used?
  * The base rules uses obsoleteness for 4 trains, so they get to be used once when the 6' train is bought. In 18xx.games this is called "phase out". This can be seen via the Info tab of an 18MEX game.  There are optional rules to use "normal" rust instead, but at the moment there are no support for optional rules at 18xx.games.
* What about buying/selling private companies between players?
  * 18xx.games only support doing a **Buy** of private companies during the Stock Round. If you look below the Player charters you should see available Privates to buy. It is expected that you have reached an agreement about the buy, and the price, when you do buy a private. It is your Buy action during your Stock turn. If it turns out you were not in agreement then you have to Undo the buy. Supporting Sell during your SR turn is not planned to be implemented, but as Buy is supported it might be good enough. (Note: Buy/Sell of privates between players are a rare action.)
* Where do the specific 18MEX icons come from?
  * It it icons copied from the [18xx-maker](https://github.com/18xx-maker/18xx-maker) project

# <a name="known-problems">Known Problems</a>  
* It is not possible to exchange an owned 10% NdM versus a 5% NdM in the open market.
* 5% shares might not be apparent if you own both.
* Optional rules are not supported.
* [Open Issues](https://github.com/tobymao/18xx/issues?q=is%3Aissue+is%3Aopen+18MEX)