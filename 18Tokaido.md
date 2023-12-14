# Table of Contents

- [General Information](#general-information)
- [Rules Highlights](#rules-highlights)
- [Variants](#variants)
- [Design Notes](#design-notes)
- [Implementation Notes](#implementation-notes)
- [Open Issues](#open-issues)

***

# <a name="general-information">General Information</a>  
* Designed by Douglas Triggs  
* Unpublished
* Rules (not available yet, but see notes below)
* [Map](https://18xx.games/map/18tokaido)
* [Tiles](https://18xx.games/tiles/18tokaido/all)
* [Market](https://18xx.games/market/18tokaido)

# <a name="rules-highlights">Rules Highlights</a>
These are the main differences from a "standard" 18xx game:

* No auction, privates are available for purchase by players starting in the first stock round; purchasing a private counts as a buy action.
* There are seven railroad corporations are in the game.  In a two or three player game, one of them is removed at the beginning of the game.  The Yokohama-Shinbashi Line is always in the game.
* Private companies can only be bought into corporations at face value.
* Trains export after every set of ORs up to and including the first D train.
* No bank; game ends either in bankruptcy or 3 ORs after first D train comes out.  If the D train is exported, game ends after next set of ORs.  If the D train is purchased by a corporation, a stock round will happen first, then one last set of ORs.

# <a name="variants">Variants</a>

There are a number of variants on 18xx.games, some to make the game simpler for newbies, some to make it more brutal for experienced players, some just because they were previously part of the game and it was easier just to make them an optional rule instead of rewriting everything.

* Local 普通 [newbie variant]: adds a few extra tiles and removes the yellow zone from the stock market; this was (more or less) the original design before making those and other minor changes to make it possible to print as an 18Chesapeake expansion.
* Limited Express 特急 [off-the-rails style brutal variant]: removes a 6 train, raises the price of the D train to 1100 (and increases the trade-in value to 300 from 200), switches to the 1882-style stock market (and adds the ability to end the game on stock value), floats companies at 50%, and allows buy-sell-buy actions in the stock round.
* Pass Priority: order of next stock round is determined by order of passing in previous stock round (only for three or more players where it would matter).
* No Discard: play with all seven railroad corporations instead of discarding one (for three or fewer players where a corporation would normally be discarded).
* Snake draft: this was originally in the game, now it's an option.  If this option is chosen, the player order reverses after the draft in the first stock round.
* Waterfall Auction: use a standard waterfall auction.  This also lowers the value of the privates, and changes the value that they can be bought into companies to 0.5x - 2x (rounded down).

# <a name="design-notes">Design Notes</a>
I primarily designed 18Tokaido to be used for three-player teaching games on the 18xx.games server during the pandemic.  At the time, online play was the big thing, and as a lot of the friends that I still play with from time to time are spread across the country (and occasionally the world), online play has continued to be how I play as often as not.  For teaching 18xx specifically, I used to use 18Chesapeake before 18Tokaido existed (and still recommend it to new players as the first physical game they should purchase and play on the table), but I found it a little unwieldy for three-player games and wanted something a little bit smaller and faster.  And eventually, when 18xx.games got going and I got around to it, 18Tokaido happened.

Like 18Chesapeake, it’s mostly a straightforward game in the 1830 tree.  In fact, it took a lot of inspiration from 18Chesapeake (as well as a few other places), but it was meant to be even lighter and faster than that.  Given that it was originally intended to be played online (I never really intended to print it, I never even made a one-of personal copy), I never worried about print constraints, so it was a little bit more divergent from 18Chesapeake than the copy of the 18Tokaido you see before you. But in the interest of making it possible to print, there have been some small changes to make it closer in design to 18Chesapeake again.  The essentials of the game have never really changed, though.

The overriding design goals of the game were to be a game that’s (1) straightforward, (2) small, and (3) fast.  “Gentle,” however, was not one of the design goals.  If anything the game might potentially be a bit on the mean side with the right players.  I believe if you’re teaching the game (interactively, anyway), mean games are good since you can demonstrate all of the land mines as players are exposed to them and they can quickly experience how they work.  Regarding some of the specific decisions:
* I took out the auction because while it’s a common mechanic, it’s not universal.  It also has some drawbacks for beginners, in that it’s hard to understand all the ways that privates will affect the game.  Additionally, it’s just a bit simpler and faster to skip the whole thing (originally I used a snake draft to achieve the same goal, but it was pointed out to me that dropping that too is even simpler – thanks, Scott, wish I’d thought of that sometime in the two years before you looked at it).  This did require limiting the purchase of private companies into companies to face value to balance the inherent imbalance of skipping the auction.
* It has fairly straightforward privates with easy-to-grasp implications, and six railroads for a typical ideal two-railroads-per-player at a 3-person player count, so all the players should be exposed to essential train movement shenanigans.
* It uses sell-than-buy only, and uses a forgiving stock market, the same one as 18Chesapeake, though there was a time it used an even simpler one.  For a while I even removed the yellow zone completely, but it probably didn’t make a whole lot of difference in the end.
* Continuing the export to D plus triggering the end game on phase D ensures every game has a complete train rush, an essential part of 18xx games, and moves things along for beginners.  Low train count to ensure that the game goes fairly quickly (but the extra 6 keeps the late-game export from being excessively brutal).
* Relatively small map and low token count, but lots of interesting geographical constraints that make tokening important.  Terrain is relatively cheap, though, and payouts are relatively good in the urban clusters, so money isn’t particularly hard to come by.  And the same urban clusters gets things going quickly in the early game.
* Tiles are limited but not punishingly so.  Might have to replace a tile in the late game to free something up, and timing some of the gray tiles can be key, but otherwise doesn’t generally get in the way of the game.
* Cheaper D trains (as in 18Chesapeake) make the game a little more forgiving for the fast train rush.  Bankruptcy is possible but not particularly likely (the real lesson is the emergency train buy itself).
* No special two-player rules.  Since it’s meant for teaching, I wanted to keep that simple and stick with the same rules so they learn the standard game, even at the possible expense of balance.  Also while the game has an option for four players (and I think it plays fine), it’s really aimed at a three-player teaching experience.
* In the end, despite some big differences, it’s mostly a standard 18xx game but smaller and faster; standard stock movement, full cap at 60% float, mostly standard trains, standard phases, standard train limits, standard 1-tile lay, more or less standard tiles, etc., etc.

As for the theme…  I chose Japan because I like it, and because I used to live there.  I love the trains in Japan and have ridden most of the trains on the map.  I chose the name Tokaido because the map almost perfectly frames the Tokaido Main Line which used to run from Tokyo to Kobe, or it did, today it’s been largely superseded by the Tokaido Shinkansen which only travels as far as Osaka (the line that continues on is the San’yo Shinkansen, same as the name of the company in the game).  However, it remains the busiest and most important train line in Japan (and possibly the world) with deep historical roots.  The famous Tokaido highway followed the same route, and gave its name to the historical region that covers almost exactly the southern half of the map.  The map also doesn’t cover all of Japan, or even all of the largest Japanese island of Honshu, and it’s also bigger than just the Kansai, Chubu, or Kanto regions, so Tokaido it is.

The game is roughly historically accurate, I believe all of the train companies used in the game existed, with the exception of the Yokohama-Shinbashi Line I’ll talk about below, although the Nanao wasn’t very important, and the Aichi Railway Co. is a strange case: the modern Nagoya Railway Co. (“Meitetsu”) came later but it traces its roots back to the Aichi Horsecar Co. during this period (I more or less split the difference).  Also ARC worked better as an abbreviation than having two NRCs.

The Yokohama-Shinbashi Line was not a private company, it represents the first railroad line in Japan.  Also, I used the 京浜 (Keihin) characters for it in the online version of the game because the modern Keihin Line covers the same route.  A lot of the early railroad development in Japan wasn’t private, and most of the companies in the game were created both after 1885 (more than ten years after the government started building railroad lines) and were nationalized by 1907, which is mostly the way it stayed (mostly national with a number of significant smaller private companies) until the much more recent JR privatization into regional companies in the 1980s.  As an interesting side note, many Japanese department stores are also railroads, because what the railroads would do is build large department stores at their termini, and many of the biggest rail stations in Japan are large complexes made up of several of those department stores combined with the rail station itself and other shopping and offices and such.

As for the privates, the Sasago Tunnel was one of the longest early tunnels in Japan (it remained the longest until 1931, I believe), although it’s unfortunate that it shares a name with a highway tunnel that might be better known because of a collapse that resulted in the deadliest roadway accident in Japanese history (I’ve considered changing it at times for that reason).  The Kyoto Railway Co. was minor but was acquired by the Kansai Railway Co. fairly quickly, so I thought it was a good choice for a “blocker” there.  The Fish Market is (of course) inspired by the famous Tsukiji Fish Market in Tokyo.  Overnight trains have always been a fixture in Japan as well.  Finally, Stationmaster Tama may not belong with the rest, but I think games ought to be able to do things just for fun sometimes.  At one point I had Inoue Masaru as a private in the game (it worked like the B&O private in 18Chesapeake but I was thinking Cornelius Vanderbilt), but it just didn’t work and I had to take him out, as important as he was to Japanese railroad history.

As for the map itself, while it isn’t perfectly faithful to geography (some relationships are the way they are for gameplay reasons) it’s not that far off.  Japan is quite mountainous with a lot of geographical choke points, and most of the population is found near the coast.  Given that and the fact that it’s an island, it’s probably not surprising that (like Great Britain) despite the importance of trains, maritime trade was also critically important to Japan as it industrialized.  There were (and are) a plethora of important ports, particularly Kobe and Yokohama, which were opened to foreign trade early when Japan was (involuntarily) opened to the west by American threats of force.  They remain two of the three largest ports in Japan, and have maintained their own identity despite being the immediate neighbors of much, much larger cities.  However, the importance of the northern ports has declined over time, something captured by the lack of gray values for them, which is not unrelated to the same forces that have resulted in the Japanese economic center of mass to have been slowly (or lately, more quickly) shifting from the southwest to the northeast towards Tokyo, a trend that’s continued over hundreds of years as Tokyo has evolved from being a backwater to being the effective political capital of Japan to being the capital of Japan in every way that matters to actively draining most of the rest of the country of population and economic importance as it continues to grow.

Unfortunately, other than the map and entities, there’s not a lot of theme specific to the setting, which is a shame.  Railway development in Japan was pretty interesting and unique and the rules mechanics themselves don’t really capture a lot of that.

# <a name="implementation-notes">Implementation Notes</a>  
Still a prototype, playtesting will almost certainly lead to changes.  Feedback appreciated.

It's not perfectly balanced at 4 players; I've made some adjustments to help with that, but I doubt it ever will be. It's better with 3, and seems to be fine at 2.

# <a name="open-issues">Open Issues</a>  
* [Open Issues](https://github.com/tobymao/18xx/issues?q=is%3Aissue+is%3Aopen+18+Tokaido)

