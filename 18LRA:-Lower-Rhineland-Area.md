# Table of Contents

[General Information](#general-information)   
[Rules Highlights](#rules-highlights)   
[Rules Clarifications](#rules-clarifications)   
[Implementation Notes](#implementation-notes)   
[Known Problems](#known-problems)   

***

**This game is in pre-alpha**

**This is the 2024 version of 18Rhineland.** For the older version see [18Rhl](https://github.com/tobymao/18xx/wiki/18Rhl%3A-Rhineland).

# <a name="general-information">General Information</a>
* Designed by Wolfram Janich
* [Rules](https://boardgamegeek.com/file/download_redirect/qA9xPkLo8a1m91qcTomfgHRJVWRGbU9tZmhuUFpXV0JXMGVNaERzdDBmb3R4d3g3RTZteEE4eDl1d2c9/18Rhl-LRA+-+Rules+BGG+version.pdf)
* [Map](https://18xx.games/map/18Rhineland)
* [Tiles](https://18xx.games/tiles/18Rhineland/all)
* [Market](https://18xx.games/market/18Rhineland) 
* [BoardGameGeek](https://boardgamegeek.com/boardgame/29278/18rhl-rhineland)  

# <a name="rules-highlights">Rules Highlights</a>

# <a name="variants">Variants and Optional Rules</a>

Implemented variants:
1. Optional 2-train
1. Lower Total Starting Capital

Not implemented variants:
1. Optional Game End
1. RhE owner choses par
1. 2-player variant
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
