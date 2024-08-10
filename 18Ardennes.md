# Table of contents

[General information](#general-information)
[Rules highlights](#rules-highlights)
[Rules clarifications](#rules-clarifications)
[Variants](#variants)
[Implementation notes](#implementation-notes)

***

# <a name="general-information">General information</a>
* Designed by David G D Hecht.
* Published by [Deep Thought Games](https://www.deepthoughtgames.com) and [Golden Spike Games](https://goldenspikegames.com/).
* [Rules](https://drive.google.com/file/d/1ac2WuCiXRSr9lHpTkkR1yWK0l5cbBu2o/view).
* [Map](https://18xx.games/map/18Ardennes).
* [Tiles](https://18xx.games/tiles/18Ardennes/all).
* [Market](https://18xx.games/market/18Ardennes).
* [BoardGameGeek](https://boardgamegeek.com/boardgame/43845/18ardennes).
* [Differences from 1830](https://18xx.hcarver.com/?game_1=1830%20v3&game_2=18Ardennes).


# <a name="rules-highlights">Rules highlights</a>
TODO.

# <a name="rules-clarifications">Rules clarifications</a>
* In section 3.1 of the rules you are told to distribute Fr2,100 between the players, but then shows the starting cash for four players at Fr575 each, which is a total of Fr2,300. The game components show the four-player starting cash as Fr525 which is correct.
* Public companies cannot start until phase 3. This is stated in section 1.4.2 of the rules, but sections 2.1 and 5.2 suggest that they can start in phase 2. This has been clarified on [Boardgamegeek](https://boardgamegeek.com/thread/2324604/article/33510767#33510767).
* Some of the rules around bankruptcy are unclear. These are the interpretations that have been implemented (but are unlikely to matter, as it is almost impossible to go bankrupt unless you are trying to do it):
  - Presidencies of minor companies get sold to the pool what a player bankrupts.
  - Minor companies in receivership can be bought from the market for twice the share price.
  - Minor companies in receivership that are in the grey stock market zone cannot be bought from the market.
  - Minor companies cannot be exchanged for treasury shares of public companies in receivership.
  - Minor companies can be exchanged for market shares of public companies in receivership.
  - Certificate limit does not change when a player bankrupts.


# <a name="variants">Variants</a>
None.


# <a name="implementation-notes">Implementation notes</a>
* [Open issues](https://github.com/tobymao/18xx/issues?q=is%3Aissue+is%3Aopen+label%3A18Ardennes)
* To get a port bonus for a route you must make sure that the route selected includes the grey hex to the west or north-west of the port city.

## Minor companies starting public companies

When the first set of public companies form, there are restrictions on which minor companies can be used to start each public company, based on the cities that have their tokens. Coloured tokens and icons are used to give guidance on which locations for tokens are eligible for each public company.

![image](https://github.com/tobymao/18xx/assets/11144854/cd0422cc-df92-4366-b804-8616b94749e4)

This screenshot of a game in progress, shows which minor tokens and available token locations can be used for starting public companies:

- Minor 2 can be used to start either the NL public company (the yellow company) as it has a token in Amsterdam, or the P (dark blue) as it has a token in the Ruhr.
- Minor 3 has a token in Aachen which makes it eligible for starting any of the NL (yellow), P (dark blue) or BE (green).
- The two cities in Paris give rights to start different companies. The western city lets you start N (brown), the eastern city lets you start E (orange).
- The neutral tokens in the three port cities show which major companies could be started if a minor company placed a token there: N in Dunkerque, BE in Brugge, NL in Vlissingen.
- Open slots have an icon showing which public companies could be started if a minor company places a token there. For example Arnhem-Nijmegen has a yellow icon as it can be used to start NL, and Frankfurt-am-Main has a dual colour light blue/dark blue as it can be used to start either BY or P.
- Basel cannot be used to start any public companies, so does not have any icons.

Once the first public companies have been started there are no restrictions on which minor companies can be used to start any remaining public companies, and so these coloured tokens and icons are removed.