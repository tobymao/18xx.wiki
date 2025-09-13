# Table of Contents

[General Information](#general-information)   
[Rules Clarifications](#rules-clarifications)   
[Implementation Notes](#implementation-notes)   
[Known Problems](#known-problems)   

***

**This is still under development and has not yet reached alpha**. It is estimated to become alpha during **Fall 2025**.

# <a name="general-information">General Information</a>
* Designed by Leonhard "Lonny" Orgler and Helmut Ohley 
* [Rules](https://boardgamegeek.com/filepage/188242/1824-english-rules), chapter X (2 player) and XI (3 player) is the rules specific to Cisleithania map.
* [BoardGameGeek](https://boardgamegeek.com/boardgame/277030/1824-austrian-hungarian-railway-second-edition) uses the same BGG page as regular 1824.
* [Map](https://18xx.games/map/1824_cisleithania) Note! When playing 3 player UG1 will have Budapest hex as home.
* [Tiles](https://18xx.games/tiles/1824_cisleithania/all)
* [Market](https://18xx.games/market/1824_cisleithania) Note! UG is not present in 2 player variant.
* [Compare 1824 to another 18xx](https://18xx.hcarver.com/?game_1=1824#)

# Note!

1824 contains an alternate map, Cisleithania. It can be played with 2 or 3 players. It uses base game and then some modifications which is shown in section X (2 player) and XI (3 player).

Refer to [1824 page](https://github.com/tobymao/18xx/wiki/1824) for most information. The page you are reading now contains information particular to Cisleithania variants.

# <a name="rules-clarifications">Rules Clarifications</a>  

* Starting capital for 3 player on Cisleithania map is 700 Gulden. See BGG thread: [3 player cisleithania starting treasury error](https://bgg.cc/thread/2342047/3-player-cisleithania-starting-treasury-error).
* Bukowina bonus applies also for 3 players when using Cisleithania map. See BGG thread: [3p variant in Cislethania: Bukowina bonus?](https://bgg.cc/thread/2379142/3p-variant-cislethania-bukowina-bonus). (Actually, the thread uses Cislethania, instead of Cisleithania.)
* Some clarifications for 2 player (on Cisleithania map) variant. See BGG thread: [Questions about 2 player variant](https://boardgamegeek.com/thread/2929817/questions-about-2-player-variant). I also recommend anyone playing the 2-player variant to check the rules in the rulebook for the variant, as it is a bit different from other player counts.
* Player order during SR 1 for 2 player is given in the rule book for the first 4 turns (reverse in turn 1 and 4, regular in turn 2 and 3). For turn 5 (MR selection) and later the player order is regular.

# <a name="variants">Variants and Optional Rules</a>

No variants exists on the Cisleithania map, except the variants you get with the different rules for 2 and 3 players.

# <a name="implementation-notes">Implementation Notes</a>

* In the 2 player variant, a regional that is connected to the coal mine selected in stack 1, becomes a "bond railway". This term is not used in the rule book, but was introduced by the implementer. The two minors in stack 1 are called construction railways.
  * Construction railways do lay track (for free) and do not run trains.
  * The bond railway only payout current stock value each OR. The 20% certificate in the bond railway works as a double share, so when you buy/sell shares in the bond railway you might have the choice if your buy/sell should include the 20% certificate or not. Bond railway shares are treated as regular share, so the stock price will be affected by payout, by being sold-out, by sell actions. A mountain railway can be used to exchange for a 10% share in the bond railway.

# <a name="known-problems">Known Problems</a> 

* [Open Issues for all 1824 versions](https://github.com/tobymao/18xx/issues?q=is%3Aissue+is%3Aopen+1824)
