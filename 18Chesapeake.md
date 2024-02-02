# Table of Contents

[General Information](#general-information)  
[Rules Clarifications](#rules-clarifications)  
[Implementation Notes](#implementation-notes)  
[Random Seeds](#random-seeds)

***

# <a name="general-information">General Information</a>
* Designed by Scott Petersen  
* Published by [All-Aboard Games](https://all-aboardgames.com/)  
* [Rules](https://www.dropbox.com/s/x0dsehrxqr1tl6w/18Chesapeake_Rules.pdf)  
* [Map](https://18xx.games/map/18Chesapeake)  
* [Tiles](https://18xx.games/tiles/18Chesapeake/all)
* [Market](https://18xx.games/market/18Chesapeake) 
* [BoardGameGeek](https://boardgamegeek.com/boardgame/253608/18chesapeake)  

# <a name="rules-clarifications">Rules Clarifications</a>  
* See the [BoardGameGeek Rules Forum](https://boardgamegeek.com/boardgame/253608/18chesapeake/forums/66) for more information.
* The game rules separate the "private company auction" from the first stock round. I.e., this auction occurs and is completed before the first stock round commences. The 18xx.games implementation is that stock sales in the first "normal" stock round are allowed if all players passed consecutively at some point during the private company auction.

# <a name="implementation-notes">Implementation Notes</a>  
* Once the Chesapeake and Ohio Canal private is owned by a corporation, Berlin (D2) will be shown as an available track lay during the corporation's track laying step. To also place a token there, click the city during the corporation's token laying step. Despite this tile being greyed out, the token will be placed there. 
* [Open Issues](https://github.com/tobymao/18xx/issues?q=is%3Aissue+is%3Aopen+18Chesapeake)  

# <a name="random-seeds">Random Seeds</a>

Random seeds can be specified during game creation to get a preset selection of companies. Below is a table where an X is used to show which company president' share is come **Cornelius Vanderbilt** with.
<br>

| Seed | C&O | N&W | SRR | LV | PRR | B&O | C&A | PLE |
| ---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
|0| | | | | | | |x|
|1| | | | | | |x| |
|2| | | | | |x| | |
|3| | | | |x| | | |
|4| | | |x| | | | |
|5| | |x| | | | | |
|6| |x| | | | | | |
|7|x| | | | | | | |
