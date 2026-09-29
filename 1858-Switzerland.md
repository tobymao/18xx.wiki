# Table of contents

[General information](#general-information)
[Rules highlights](#rules-highlights)
[Rules clarifications](#rules-clarifications)
[Variants](#variants)
[Implementation notes](#implementation-notes)

***

# <a name="general-information">General information</a>
* Designed by Ian D Wilson 
* [Map](https://18xx.games/map/1858Switzerland)
* [Tiles](https://18xx.games/tiles/1858Switzerland/all)
* [Market](https://18xx.games/market/1858Switzerland) 


# <a name="rules-highlights">Rules highlights</a>

## Differences from _1858 The Railways of Iberia_

### 2: The Map
The map shows all of Switzerland, with adjoining countries represented by ‘red off-board areas’.

### 4.1: Private Companies
#### Available at the beginning:
| No | Name                    | Symbol | Min bid | Face value | Income | Home city  |
| -- | ----------------------- | ------ | ------- | ---------- | ------ | ---------- |
| 1  | Nordbahn                | NB     |  55     |  70        | 14/21  | Zurich (W) |
| 2  | Nordostbahn             | NOB    |  95     | 120        | 24/36  | Zurich (E) |
| 3  | Centralbahn             | SCB    |  90     | 115        | 23/35  | Basel      |
| 4  | Vereingtebahn           | VSB    |  85     | 105        | 21/32  | St Gallen  |
| 5  | Lausanne-Fribourg-Berne | LFB    |  90     | 110        | 22/33  | Lausanne   |
| 6  | Ouest Suisse            | OS     |  65     |  80        | 16/24  | Geneve     |
| 7  | Bernische Staatsbahn    | BSB    |  80     | 100        | 20/30  | Bern       |
| 8  | Bodelibahn              | BB     |  50     |  60        | 12/18  | None       |
| 9  | Gotthardbahn            | GB     |  50     |  65        | 13/20  | None       |
| 10 | Bern-Luzern-Bahn        | BLB    |  70     |  90        | 18/27  | Luzern     |
| 11 | Emmentalbahn            | EB     |  45     |  55        | 11/17  | None       |

#### Available from Phase 3:
| No | Name                    | Symbol | Min bid | Face value | Income | Home city  |
| -- | ----------------------- | ------ | ------- | ---------- | ------ | ---------- |
| 12 | Alta Italia             | AFAI   | 135     | 135        | 40     | Lugano     |
| 13 | Jura neuchatelois       | JN     |  85     |  85        | 25     | None       |
| 14 | Visp-Zermatt            | VZ     |  75     |  75        | 22     | None       |

#### Available from Phase 4:
| No | Name                    | Symbol | Min bid | Face value | Income | Home city  |
| -- | ----------------------- | ------ | ------- | ---------- | ------ | ---------- |
| 15 | Simplon                 | S      |  55     |  55        | 22     | None       |
| 16 | Lötschberg              | L      |  65     |  65        | 26     | None       |
| 16 | Chur-Arosa              | ChA    |  60     |  60        | 24     | None       |
| 17 | Furka Oberalpbahn       | FOB    |  70     |  70        | 28     | None       |

### 4.2: Public Companies
There are five Public Companies available. These are:

| Symbol | Name                      |
| -------| ------------------------- |
| AB     | Appenzeller Bahn          |
| BLS    | Bern Lotschberg Simplon   |
| MOB    | Montreux Oberland Bernois |
| RhB    | Rhatische Bahn            |
| STB    | Sensetalbahn              |

### 6: Setting up the Game
The Bank size is SF8,000. Start capital is SF500 for two players, SF335 for three players, and SF250 for four players. Certificate limits are 20/13/10 for two/three/four players respectively.

#### 9.3: Lay Track
There are three Mountain Railway tiles available. They may be placed from Phase 3 onwards. They must be placed on an unbuilt and unreserved hex with a normal cost of SF120; placement cost is SF120. The connection to the tile is dual gauge. The placing Public Company must be connected to the tile as normal; it counts as a normal yellow build. Each Public Company may only place one Mountain Railway. The tile counts as a large city with value 30. These tiles may not be upgraded.

After placing the tile, the Company takes one of the “+40” tokens and places it on its charter. These tokens are permanent. Every time the Company runs at least one train, it adds an extra SF40 to its total earnings.

### 9.5: Run Trains
There are bonuses (printed on the map) for running a train from North to South or East to West i.e. red-to-red.

### 9.8: Purchase Trains
The train roster is:

| Type  | Quantity  | Cost    | Wounded by     | Rusted by      | Tiles available |
| ----- | --------- | ------- | -------------- | -------------- | --------------- |
| 2H    | 4         | 100     | 6H/3M          | 6E/5M          | Yellow          |
| 4H/2M | 3         | 200/100 | 6E/5M          | 2nd grey train | Green           |
| 6H/3M | 3         | 300/200 | 2nd grey train | 4th grey train | Green           |
| 5E/4M | 2         | 500/400 | Permanent      | Permanent      | Brown           |
| 6E/5M | Unlimited | 650/550 | Permanent      | Permanent      | Grey            |
| 5D    | Unlimited | 1100    | Permanent      | Permanent      | Grey            |


### Tile Manifest

Extra tiles are:

- Three shapes of green for Zurich
- Brown for Genève.
- Brown for Zürich.
- Grey for Zürich.
- Grey for Bern.
- Three green/yellow mountain railways.
- Two extra #72 tiles plus one each of #544, #545 and #546.
- No brown upgrades for dots or dual gauge plain track.
- No grey plain track.


# <a name="rules-clarifications">Rules clarifications</a>
TODO

# <a name="variants">Variants</a>
## Robot (two players only)
Start capital is SF335 (as 3-player) and cert limit is 13. There are only four public companies, the RhB is not available. The fifth company is the state railway (SBB).

During stock rounds, the Robot always acts in 3rd position; it will acquire the most expensive private available (resolve ties by lowest number). It has no cash and never buys shares in public companies.

During operating rounds, Robot owned privates must build one of their reserved hexes each round, until all such are built. Starting with the holder of the priority deal, and alternating between them, the players choose which tiles to lay. Once a private has built all its reserved hexes, it closes (merges into the SBB). If the private had a reserved slot in a city, place a SBB token there. SBB has a maximum of five tokens.

The SBB starts operating once a 2H train has been purchased. It operates last in an OR. The player with priority runs it for the first OR of the set, the other player for the second. It must upgrade a city in which it has a token, if possible. In the second OR, it will also acquire the next new train from the bank (resolve phase changes normally). The SBB has no treasury and does not run its trains.


# <a name="implementation-notes">Implementation notes</a>
* [Open Issues](https://github.com/tobymao/18xx/issues?q=is%3Aissue+is%3Aopen+label%3A1858Switzerland)