# Table of Contents

[General Information](#general-information)  
[Rules Highlights](#rules-clarifications)  
[UP Consist Cards](#up-consist-cards)  
[Variants](#variants)  
[Implementation Notes](#implementation-notes)

***

# <a name="general-information">General Information</a>
* Authored by TraXX for MAINLINE Magazine, issue 2 (2023)
* 2-6 Players
* Location: Western United States
* Based on [[1861]] and [[1867]]
* [Rules](https://tonyfryer.github.io/1864-forty-niner-rules/)
* [Map](https://18xx.games/map/1864)
* [Tiles](https://18xx.games/tiles/1864/all)
* [Market](https://18xx.games/market/1864)
* [BoardGameGeek](https://boardgamegeek.com/boardgame/382235/1864-forty-niner)

# <a name="rules-clarifications">Rules Highlights</a>
* 1861's rules apply except where 1864 says otherwise; the train roster and train export follow 1867
* There are no private companies. Each of the 16 minors is dealt a Minor Company Ability card, and the cards are shown in a table on the map until Phase 6
  * Corporate Lobbyists, U.S. Government Subsidy, Track Builder, Local Contract and Angel Investors (two of each), plus Union Station, Central Station, Early Adopter, Civil Engineering Firm, Double Tracks and Pullman Car
  * Cards pass to the major when a minor merges or converts, and are removed when their company is regionalized
  * All ability cards, and any Union/Central Station tokens still in play, are removed at the start of Phase 6
* The Union Pacific (UP) replaces the national railway. "Regionalization" replaces "nationalization"
  * The UP has ten 10% shares, starts at $80, and is run by its President
  * It starts operating in the Operating Round after the first 4-train is bought, in share-price order with the majors
  * It runs the trains on that phase's consist card (one card is dealt for each of Phases 4-8) and always pays a full dividend
  * Its extra yellow tile lay and terrain costs are free
  * With no President it does not operate, and its share price moves one space right
* UP shares can be gained:
  * By the owner of a regionalized minor, who may buy one share
  * By shareholders of a regionalized major, starting with its President and going clockwise, who may buy one share for every two shares held
  * From the Open Market during a Stock Round
  * From the IPO during a Stock Round, from Phase 6 onwards
  * No player may hold more than 60% of the UP, and UP shares cannot be sold until the UP has operated
* The Crédit Mobilier collects every $20 extra yellow tile cost and every terrain cost. When an ability waives a cost, the Bank pays it instead. Its money is split evenly among the players before each Merger Round, and it closes at the start of Phase 4, returning any balance to the Bank
* Majors have no ownership limit until Phase 6. From Phase 6 a player may not buy past 60% (70% in a two-player game), but does not have to sell an existing excess
* The Moffat Tunnel and Lucin Cutoff open at the start of Phase 5
* Bailey Yard's yellow tile may be upgraded to brown from Phase 5 and to gray from Phase 7
* A UP station starts in Omaha. Three tiles show a reserved UP slot as a reminder, and laying one places a UP station there:
  * Cheyenne's green "C" tile
  * the brown "S" tile
  * the gray "M" tile for Denver
* Route bonuses, never doubled by 2+2 or 5+5E trains:
  * +$80 for Great Lakes and Seattle
  * +$80 for New Orleans and Los Angeles
  * +$80 for St. Louis or Chicago and San Francisco
  * +$80 for any N location and any S location
  * +$120 for the Forty-Niner Route: Chicago, Omaha, Cheyenne, Salt Lake City and San Francisco
* Trains exported at the end of each Operating Round in Phases 4-7 are removed from the game

# <a name="up-consist-cards">UP Consist Cards</a>
Each phase's card is drawn at random from that phase's eight cards. Consists are listed from fewest trains to most, then from smallest combined size to largest.

| Phase | Possible consists |
|:-:|---|
| 4 | 3 / 3 / 4 / 3, 3 / 3, 4 / 3, 4 / 3, 4 / 4, 4 |
| 5 | 4 / 5 / 3, 3 / 3, 4 / 3, 5 / 4, 4 / 4, 5 / 3, 3, 4 |
| 6 | 4 / 5 / 6 / 4, 4 / 4, 5 / 4, 6 / 5, 5 / 5, 6 |
| 7 | 6 / 7 / 4, 6 / 4, 6 / 5, 6 / 5, 7 / 6, 6 / 6, 7 |
| 8 | 7 / 8 / 5+5E / 7, 2+2 / 5, 7 / 8, 2+2 / 6, 8 / 7, 8 |

# <a name="variants">Variants</a>
* **Deregulation**: there is no train limit during the final three Operating Rounds
* **Train Trade-in**: in Phase 8, majors may trade in a train for 50% of its face value toward another train
* **No Pre-determined Starting Locations**: minors have no home cities; the player who starts the auction for a minor chooses its home before bidding continues
* **Open UP consists**: all five Union Pacific consist cards are visible from the start of the game

# <a name="implementation-notes">Implementation Notes</a>
* [Open Issues](https://github.com/tobymao/18xx/issues?q=is%3Aissue+is%3Aopen+1864)
* The magazine game uses 1861's Russian corporations. This implementation replaces them with railroads from the region respresented in the game, the western United States
* **Local Contract**: the +$10 marker is placed in one city holding a station of the card's company. Every company stopping at that city gets the bonus, which is doubled by 2+2 and 5+5E trains. On a multi-city hex only the marked city pays
* **Union Station / Central Station**: when a minor holding a placed extra station converts, or finishes choosing minors for a merger, its owner chooses to replace the station with a regular station or keep it as the extra station. A kept station does not count toward the merger station limit and is removed at Phase 6
* **Pullman Car**: the minor is given a "Pullman" train, and the card closes when the minor starts
  * The Pullman never runs and does not count toward the train limit; it can be bought even when the buyer is at its limit
  * Before running routes, its holder chooses which train it is attached to
  * Another company may buy it during its buy-train step for $1 up to its own treasury cash. Loans and President contributions cannot be used, and buying it does not satisfy a required train purchase
  * A company holding only the Pullman counts as trainless. It rusts with the first 6-train
* **Early Adopter**: the 2-train can be bought by another company like any other train once its minor has started. The Angel Investors and Early Adopter cards close once their effect is applied
* A regionalized company's cash goes to the Bank, and its trains and ability cards are removed from the game
* The UP's consist trains are not drawn from the depot and never rust; each phase's card replaces the previous one
* The rulebook's UP token in Boise is treated as a misprint for Omaha
