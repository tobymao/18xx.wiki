# Table of Contents

[General Information](#general-information)   
[Rules Clarifications](#rules-clarifications)   
[Implementation Notes](#implementation-notes)   
[Known Problems](#known-problems)   

***

**This is still under development and has not yet reached alpha**. It is estimated to become alpha during **Fall 2025**.

# <a name="general-information">General Information</a>
* Designed by Leonhard "Lonny" Orgler and Helmut Ohley 
* [Rules](https://boardgamegeek.com/file/download_redirect/2a2cd29e7f8e625896d42afb51baa9c82e7ff5cadc1a163d/1824_Rules_ENG_web.pdf)  
* [BoardGameGeek](https://boardgamegeek.com/boardgame/277030/1824-austrian-hungarian-railway-second-edition)  
* [Map](https://18xx.games/map/1824) for base version when not using Goods Time variant. For the Cisleithania map see below.
* [Tiles](https://18xx.games/tiles/1824/all) for base version. For the Cisleithania variants some tiles are not used
* [Market](https://18xx.games/market/1824)  
* [Compare 1824 to another 18xx](https://18xx.hcarver.com/?game_1=1824#)

# <a name="rules-clarifications">Rules Clarifications</a>  

* Only g-trains rust g-trains. Clarification about rusting, BGG thread: [Train obselence](https://boardgamegeek.com/thread/2305710/train-obsolescence)
* A route may not contain the same revenue location (including red tiles) more than once. Thus, it is not allowed to travel from Vienna to Vienna or from Budapest to Budapest. BGG thread: [Routes to separate cities on the same tile](https://bgg.cc/thread/2296812/routes-to-separate-cities-on-the-same-tile).
* Even thought maybe not explicit in the rules, when trading in a train to buy a new train from the bank, it can only be exactly the previous version of train for the same type. So e.g. you cannot trade in a 3 train to buy a 5 train, but a 4 train is allowed. And you cannot trade in g-train for a regular train, and vice versa.
* Starting capital for 3 player on Cisleithania map is 700 Gulden. See BGG thread: [3 player cisleithania starting treasury error](https://bgg.cc/thread/2342047/3-player-cisleithania-starting-treasury-error).
* Bukowina bonus applies also for 3 players when using Cisleithania map. See BGG thread: [3p variant in Cislethania: Bukowina bonus?](https://bgg.cc/thread/2379142/3p-variant-cislethania-bukowina-bonus). (Actually, the thread uses Cislethania, instead of Cisleithania.)
* Some clarifications for 2 player (on Cisleithania map) variant. See BGG thread: [Questions about 2 player variant](https://boardgamegeek.com/thread/2929817/questions-about-2-player-variant). I also recommend anyone playing the 2-player variant to check the rules in the rulebook for the variant, as it is a bit different from other player counts.
* When KK1 and KK2 convert, only one token of the kk-Staatsbahn is
allowed in Vienna. (Every company may only have one token on each hex.) The
president has to choose one token to take back for reuse. The kk-Staatsbahn
starts with one token in Vienna and four more tokens to spend.
[Answer 4 by Lonny](https://groups.io/g/18xx/topic/1824_questions/40511959)

# <a name="variants">Variants and Optional Rules</a>  
Variants and optional rules may be selected when creating a game (with references to the rule book, if appropriate).
* Implemented:  
    * Cisleithania variant: 2-3 players. Smaller map and removal of some components. Bonus run available.
    * Goods Time: 3-6 players. Standard game where some plain hexes are replaced with single or double town hexes. Adds some extra tiles to the game. At 18xx.games the suggested start scenario is used as the only choice. Note! If Cisleithania is used Goods Time choice is ignored. Here is a link to how [the map looks like](https://boardgamegeek.com/image/9063561) for the Goods Time variant. 
    * 2 player variant, uses Cisleithania map, but also has some special things, like drafting of stacks, construction railways, bank pool with a possibility to exceed 60%, a bond railway that only pays out, limited bank for a shorter game.
* Not implemented:
    * Goods Time with player selected start hexes.

# <a name="implementation-notes">Implementation Notes</a>

* Implementation is according to v2, 2019, English rulebook. Some corrections has been done - see Rules Clarification above.
* When playing for 2 players this will automatically select Cisleithania variant.
* If one of the primary pre-staatsbahn (i.e. SD1, UG1, KK1) is not bought during the first stock round, the game will refuse to continue. This is a simplification of a corner case. For anyone interested to implement this there is a [BGG thread about this corner case](https://boardgamegeek.com/thread/3546208/what-if-main-preestatsbahn-not-sold-during-startin). In essence the president's share should be unreserved, but cannot be bought. Instead the president's share is given to the first player to have 20% or more, after formation.
* In the 2 player variant, a regional that is connected to the coal mine selected in stack 1, becomes a "bond railway". This term is not used in the rule book, but was introduced by the implementer. The two minors in stack 1 are called construction railways.
  * Construction railways do lay track (for free) and do not run trains.
  * The bond railway only payout current stock value each OR. The 20% certificate in the bond railway works as a double share, so when you buy/sell shares in the bond railway you might have the choice if your buy/sell should include the 20% certificate or not. Bond railway shares are treated as regular share, so the stock price will be affected by payout, by being sold-out, by sell actions. A mountain railway can be used to exchange for a 10% share in the bond railway.

# <a name="known-problems">Known Problems</a> 

* [Open Issues](https://github.com/tobymao/18xx/issues?q=is%3Aissue+is%3Aopen+1824)

# <a name="known-problems">Cisleithania map</a> 

The Cisleithania map:
<img width="1672" height="1100" alt="image" src="https://github.com/user-attachments/assets/0a5710cf-d20e-4a08-ab2e-801244eea903" />