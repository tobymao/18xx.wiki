# Table of Contents

[General Information](#general-information)    
[Rules Clarifications](#rules-clarifications)   
[Implementation Notes](#implementation-notes)   
[Known Problems](#known-problems)   

***

**This is still under test (alpha) so games may be archived if new bugs are found**

# <a name="general-information">General Information</a>
* Designed by Paolo Russo, implemented by Carlo Russo
* [Rules](https://boardgamegeek.com/filepage/219443/complete-rules-layout-standard)  
* [BoardGameGeek page](https://boardgamegeek.com/boardgame/267907/18zoo)
* [Tiles](https://18xx.games/tiles/18ZOO/all)
* [Stock Market](https://boardgamegeek.com/image/6153038/18zoo)  

# <a name="rules-clarifications">Rules Clarifications</a>  

You will find 18ZOO familiar and at the same time revolutionary - it has many different _ideas_ compared to a more typical 18xx game, such as 1846. Please read the rules.    
_It is like a distant grandson of 1860 and 1846, with some relative in the mix from 18CZ, 18AL and 1849._

### MONEY   
The monetary system of 18ZOO is made of quantity of 25$, so when you get/spend/have 1$N it's equivalent to a 25bills of a normal 18xx game. 
Almost everything is quantized in 25$ so you won't notice playing the game. The only thing detailed to the dollar is the run: when you run 100 you are running like other 18xx and then company distribute kind of 4-5$N. _Math is working I assure you._

### INITIAL DRAFT
* There is **not** a **initial bid** but it's a pass or buy private initial round, going anti-clockwise from last player to first player. Then game starts in the first SR, from the player with priority.

### PRIVATES = POWERS
* They have a price between 1$ and 3$; you may sell them for a price from 0$ and their costs.
* There are 20 powers in the game, 4 appears in the initial draft; 4 more in each SR, so a total of 16 powers in the game. **Future powers** are shown in advance (**cannot purchase them yet**), and they are available in the following SR.
* Players or companies may **own maximum 3 POWERS at any time**, so you need to sell them or use them in order to acquire more.

### COMPANIES
* Only the HOME of the three 2 tokens companies (**GIRAFFES, TIGERS and BROWN BEARS**) can be upgraded till **gray**; other HOMEs go up to the brown.
* Share are 20% type of share, so 5 shares per company.
* There is **a reserved share** for each company, the sixth one, that appears only in the **third SR**.

### STOCK MARKET
Each cell of stock market has 3 values
* **share value**
* **threshold** to move forward
* **revenue**

![Stock Board](https://cf.geekdo-images.com/KGlFUsaWc3P_4TQEUPGIWw__imagepage/img/l0dTWH1jFaO7v5IRFyBByoFsNnM=/fit-in/900x600/filters:no_upscale():strip_icc()/pic6153038.png)

i.e. the yellow cell with share value 6, has also a red 1 and a threshold of 100, it means that 
* to buy or sell a **share** it **cost** 6$N; 
* to move one tick **forward** the company needs to collect a run of at least 100N.
* if the company run and **divide** to the shareholder, each shares gets a 1$N; 

**PRESIDENT BONUS**: There is a **row with a blue color area** (the row 10-15 value): when you get revenue in that area there is a bonus for the president. _i.e. if revenue is 3$, each share gets 3$ and president 3$ more as bonus._


### FINANCIAL HIGHLIGHTS
* **Shares** in the **market** give 2$ to the company at the start of each OR.
* Shares from the **market** can be **bought over the 80%** limit; _so it's possible to buy 4 shares the first SR and then sell 1 share, next SR buy 1 share more from IPO and then buy the last share from market and own 100%_.
* When you **launch** a company you put immediately the home track if available; there are only 2 yellow of each type.
* When in **green or brown phase**, you **launch** a company, you may put a green or brown track on the home straight away + 2/4 yellow tracks + treasury gets 5 or 10 $ bonus.
* **ZOOTicket** are a growing value from 4 to 20 as illustrated in the timeline. So if you keep it till end a ZOOTicket values 20 final score.
* Anytime during a company turn you may **exchange a ZOOTicket** for the total amount and give part or entire to the company and keep the change. _i.e. in the 2nd OR of the 2nd SR you may exchange a ZOOTicket for 9$ and give to the company just how much need for that permanent train._

_NEARBY FAMILY RULE is in place only with **2-4 players** - in a **5 players game** you can open any company in any order_
* **<a name="nearby">Nearby Family Rule</a>**: Companies are sorted from H1 to H8 and the first player can launch any company. The second player then can launch only a neighbour one, _i.e. if the first player opens H3 then only H4 or H2 are available._ The following players can only launch the next in line (like aring) company, _i.e. after H3 and H4 the player can only open H5, then H6 and so…_    
![](https://cf.geekdo-images.com/7F-Xu87eDJdfq0L8SXJCMw__imagepage/img/jvrQqIPAQbVYzUhVpurx3OPh-Nk=/fit-in/900x600/filters:no_upscale():strip_icc()/pic6179339.png)

### OPERATIONAL HIGHLIGHTS
* **Villages** (water pond) play a special part in the game
* Water ponds **don't count as a stop** for the trains, so you may run a 2T for 2 stops and all water pond you find in a route (_i.e. run 3 water pond then 2 stations and 5 more water ponds_).
* Each **water pond gives 10 to the run** and 1$ into treasury.
* Water ponds don't count for stops, so you need at least two STATIONs/OFFMAP stops to run a train.
* It is possible to end a run on an O
* Water pond **cannot be upgraded**, unless you use some power with illegal upgrades.

* Y green tracks come in two kind, one station or two stations. So you may token fully a green Y tracks if you go there first.
* A company can put two yellow tracks or a yellow and a upgrade, in any order.

* To move forward on the stock board a company should run at least the threshold. So it is important to have growing revenue, not maximum at all time.
* [**BONUS1**] If a company in a OR buys **at least** one new train, it moves one tick forward.
* [**BONUS2**] If a company in a OR buys a NEW PHASE train (first 3S, 4S, 5S, 4/2J) the company moves one tick forward.
* 5S rust 3S, train rust can be dangerous and fast
* 3S Long and 4S run once more after they are obsolete.

# <a name="variants">Variants and Optional Rules</a>  

**Games with 5 players - rules with changes**
* only 2 ZOOTickets per player
* no NEARBY FAMILY RULE: companies can be launched in any order

**All powers visibile**   
Since the start of the game it is known all powers that will be available on each SR

**BASE 2/3**    
* Base 2: Center map with ”less money”. The 3x3 hexagons (G7 G9 G11, H8 H10 H12, I7 I9 I11) are replaced with 4 mountains/hills
* Base 3: Center map with ”more money”. The 3x3 hexagons (G7 G9 G11, H8 H10 H12, I7 I9 I11) are replaced with water and a Y station

# <a name="implementation-notes">Implementation Notes</a>

**NUMBER OF COMPANIES IN THE GAME**

There are 1-8 companies in the game and it's possible to play with one only, or all eight of them, and change and create the map at will.

The **implementation** on 18xx.games instead has only 6 standard MAPS called 
* A-B-C with 5 families each, and 
* D-E-F with 7 families each.

**POWERS**: some powers are slightly simplified to work on the platform
* HOLE is created as an out of map connection between two points, so sometime to choose the run you must click few times and select according to your will if you want the run to pass through and not to the offmap.
* BANDAGE/PATCH in theory let you run one only station and all water pond before and after (no limit), but for now it works only as a ONE STATION + ONE VILLAGE (water pond).

# <a name="known-problems">Known Problems</a>  
* [Open Issues](https://github.com/tobymao/18xx/issues?q=is%3Aissue+is%3Aopen+18ZOO)
* Some powers have some corners that need adjustment, _working on it_