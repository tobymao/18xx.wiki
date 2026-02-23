# Table of Contents

[General Information](#general-information)   
[Rules Highlights](#rules-highlights)   
[Rules Clarifications](#rules-clarifications)   
[Implementation Notes](#implementation-notes)   
[Known Problems](#known-problems)   

***

**This game is in pre-alpha**

**This is the Lower Rhineland Area variant of the 2024 version of 18Rhineland.** For the older version see [18Rhl](https://github.com/tobymao/18xx/wiki/18Rhl%3A-Rhineland).

# <a name="general-information">General Information</a>
* Designed by Wolfram Janich
* [Rules](https://boardgamegeek.com/file/download_redirect/qA9xPkLo8a1m91qcTomfgHRJVWRGbU9tZmhuUFpXV0JXMGVNaERzdDBmb3R4d3g3RTZteEE4eDl1d2c9/18Rhl-LRA+-+Rules+BGG+version.pdf)
* [Map](https://18xx.games/map/18Lra)
* [Tiles](https://18xx.games/tiles/18Lra/all)
* [Market](https://18xx.games/market/18Lra) 
* [BoardGameGeek](https://boardgamegeek.com/boardgame/29278/18rhl-rhineland)  

# <a name="rules-highlights">Rules Highlights</a>
Some major differences between 18Rhl/18Rhineland and 18Lra:
1. Harbour tokens. Many corporations do have a special harbour tokens which can be placed in harbours.
1. Harbour bonus does replace Industrial bonus (bonus for Steel and Coal tokens)

TO BE CONTINUED

# <a name="variants">Variants and Optional Rules</a>

Implemented variants:
1. Optional 2-train
1. Lower Total Starting Capital

Not implemented variants:
1. Optional Game End
1. 2-player variant
1. 2-player variant: Investor Card Variant
1. Short game

# <a name="implementation-notes">Implementation Notes</a>

Some implementation changes have been done compared to the official game, based on the information in [this BGG posting](https://boardgamegeek.com/thread/3434828/confusing-hexeslocations-on-18lra-map)
1. I9 has revenue 10
1. K1 (Harzogenrath) should affect income and range, so we treat it as a town with variable income depending on phase
1. The Coal icon in the lower left corner is only for the Aachen hex
1. Jülich is one off-board area, Aachen another. Otherwise all red hexes in the south are separate off board hexes.

Some implementation choices maybe not matching the actual game.
1. On the actual boards two hexes have green border, to show they cannot be upgraded to yellow before green phase. On 18xx.games we signal that with a green hex icon instead. This works just the same - when green phase start these blockers are removed.
1. In Uerdingen (label UE) there is an extra stub. This is just for technical reasons to ensure tile upgrade there match the river. This makes the upgrades work as it does when playing the physical game.
1. Stubs across Rhine does not have blue sides so there looks like it is a break in the river. It is just a visual thing.
1. The rivers does not flow as nice on the board, or on the tiles, as they do in the physical game. Oh well, good enough.

# <a name="known-problems">Known Problems</a>

# <a name="clarifications-needed">Clarifications needed</a>

Here are some things that need to get clarifications on:
1. [Blank tokens in 18LRA](https://boardgamegeek.com/thread/3552465/lra-3-player-blank-token)
1. [Price of 2-trains](https://boardgamegeek.com/thread/3531421/price-for-the-2t-trains-80-or-100)
1. [Errata](https://boardgamegeek.com/thread/3487657/errata)
1. [Sell/Buy? Share price change at float/end-of-SR](https://boardgamegeek.com/thread/3472786/18rhl-sell-then-buy)
1. [Counting towns as terminus, non-terminus](https://boardgamegeek.com/thread/3458939/towns-and-train-capacity)
1. Harzongenrath - see above. Should this be a "neutral city" (non-tokenable) instead?
1. [RhE trains](https://boardgamegeek.com/thread/3448927/three-questions-tile-2-8rhe-train-route-and-rhine)
1. [ADR tokens](https://boardgamegeek.com/thread/3439931/station-tokens-for-adr-aachen-duesseldorf-ruhrorte)
1. [Withhold during 2-player game](https://boardgamegeek.com/thread/3408075/does-investor-company-in-2-player-have-funds-or-no)
1. [6.2.3.1](https://boardgamegeek.com/thread/3407008/18rhl-6231-crossing-the-rhine)
1. [6.2.3](https://boardgamegeek.com/thread/3407000/18rhl-623-operating-trains)
1. [REG should be RGE](https://boardgamegeek.com/thread/3406994/18rhl-alternative-starting-package)
1. Starting capital, cert limit - is it the same for 2 players as for 3 players?