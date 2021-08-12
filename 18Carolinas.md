# Table of Contents

[General Information](#general-information)   
[Rules Highlights](#rules-highlights)   
[Rules Clarifications](#rules-clarifications)   
[Variants and Optional Rules](#variants)  
[Implementation Notes](#implementation-notes)   
[Known Problems](#known-problems)   

***

# <a name="general-information">General Information</a>
* Designed by Scott Petersen
* 2-6 Players
* Location: North and South Carolina, USA
* [Rules](https://docs.google.com/document/d/1PTgNpwbjqFkKiQXS8rwF0hmuwDyAesnklOubL3QpSKw) 
* [Map](https://18xx.games/map/18Carolinas)  
* [Tiles](https://18xx.games/tiles/18Carolinas/all)
* [Market](https://18xx.games/market/18Carolinas)

# <a name="rules-highlights">Rules Highlights</a>
* Many rules are similar to 1825 (and 1860)
* Private companies are randomly assigned to players. They can't be bought by share companies, but can be sold to the bank for face value minus $30. Any private companies in the bank can be bought by players.
* Companies are available in "tranches". Only when all shares of a company in one tranche have been bought will the next tranche become available.
* Can sell president's share to market. Companies without a president are in receivership.
* Yellow and Green tiles are double-sided. One side is standard gauge, the other side has the equivalent narrow gauge, or "Southern" gauge track.
* There are special tiles for the "C" hexes, some of which have both gauges.
* South Carolina hexes require "Southern" gauge track North Carolina hexes require "Standard" gauge track until Phase 6.
* Routes cannot mix standard with Southern gauge.
* When entering Phase 6, the number of Standard track-only tiles is compared to the number of Southern track-only tiles. Whichever has most becomes the dominant track type for the rest of the game. The "C" hexes are automatically upgraded to the brown "C" tiles of the corresponding dominant track type.
* After Phase 6, upgrades to the non-dominant track type are no longer possible, although laying yellow track of either type is now allowed in both North and South Carolina. Non-dominant track tiles may be upgraded with dominant track tiles. In addition, an entire route between two cities can be converted to the dominant track type (by "flipping" the tiles).
* Trains and phases are completely different in 18Carolinas. Instead of buying specific trains, companies buy "train power" which can be allocated freely between trains for the purpose of running routes. For each phase, there is a "minimum" train size and a cost for each unit of train power purchased. Please see the rules for details.

# <a name="rules-clarifications">Rules Clarifications</a>

# <a name="variants">Variants and Optional Rules</a>

# <a name="implementation-notes">Implementation Notes</a>
* In the "run routes" step there are buttons to increase (+Train) and decrease (-Train) the number of trains and buttons to increase (+Size) and decrease (-Size) the currently selected train size. Beware that when adding a train, the newly added train is not selected. The game will not allow increasing the size of a train if the current train power has been allocated (or over-allocated).
* Note that depending on the current phase and the amount of train power a company has, it may not be possible to run more than one train.
* After Phase 6, a new option is available in the "lay track" step: track conversion. Pressing the button switches the interface to track conversion mode to allow the player to select a route between two cities. Accepting the route will cause all track between the cities to be flipped to the "standard" track side, if possible. To revert to the normal lay track mode, use the "Undo" button.

# <a name="known-problems">Known Problems</a>
* https://github.com/tobymao/18xx/issues?q=is%3Aissue+is%3Aopen+18Carolinas