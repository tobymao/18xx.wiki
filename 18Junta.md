# Table of Contents

[General Information](#general-information)  
[Rules Highlights](#rules-highlights)  
[Private Companies](#private-companies)  
[Optional Rules](#optional-rules)  
[Implementation Notes](#implementation-notes)

***

# <a name="general-information">General Information</a>
* Designed by Leandro Pires (prototype)
* 2-4 Players
* Location: Junta, a fictional country in Central America
* Based on [[1830]]
* [Rules summary: 18Junta Rules for Those Who Know 1830](https://drive.google.com/file/d/1jOIY8pBolF0xH_4p2UAMrJIrXw9O-pbj/view)
* [Map](https://18xx.games/map/18Junta)
* [Tiles](https://18xx.games/tiles/18Junta/all)
* [Market](https://18xx.games/market/18Junta)

# <a name="rules-highlights">Rules Highlights</a>
1830's rules apply except where 18Junta says otherwise. The game adds three mechanics of its own: political alignment, the coup attempt and corruption.

* Setup
  * Bank $5,000 / $7,000 / $7,000, starting cash $580 / $520 / $450 and certificate limit 22 / 16 / 14 for 2 / 3 / 4 players
  * One of the 8 public companies is removed at random (Hijos Muñoz is always out in a 2-player game, which uses the smaller map), and 5 / 6 / 7 of the 14 private companies are drawn at random
  * Two Civilian and two Military alignment tokens go to four random companies
* Private companies are sold in an open auction (bids in multiples of $5, raises of at least $5). If every player passes, one discount round at half face value follows; if everyone passes again, the remaining privates leave the game. Priority then goes to the player with the most cash
* Stock market
  * A company floats at 50% and receives full capitalization. Par prices are $65, $70, $80, $90 and $100
  * There are no yellow, orange or brown zones, and shares are always bought one per turn
  * A high dividend (total payout of at least twice the share price) moves the marker right and up. A move up on the top row goes right instead
  * The $330 and $350 spaces end the game
* Operating Round
  * Track is semi-restrictive. Farms are separate tiles that add revenue (doubled for a D-train), do not count toward train range and cannot start or end a route
  * A company that lays no tile may take a free Upgrade License, valid only in its next Operating Round. An upgrade without a license makes the president draw a corruption token
  * Trains and private companies can only be bought from companies with the same president
  * The Laguna (E11) yellow tile upgrades straight to gray once gray tiles are available
* Political Track (Military 5 to Civilian 5)
  * Starting alignment tokens move the marker when their company floats
  * The first tile in a paramilitary hex lets the president pick a side: the company keeps the token, the marker moves, and the president draws a corruption token (a second one if the first is white)
* Coup
  * Three Political Situation cards (2 Calm, 1 Coup Attempt); each 5-train bought from the bank reveals one
  * The marker decides the regime. Civilian and Military tokens cancel out in each company, private companies close and the Political Track locks
  * Democracy: 8-trains are removed, Civilian companies move right once per token, and the least aligned company's share price drops to about half
  * Dictatorship: D-trains (and gray tiles) are removed, border cities get fixed values, Military companies receive $80 per token, and the least aligned company's president takes 10 black corruption tokens
* Corruption
  * Tokens are held by players. The bag starts with 28 white and 7 black tokens; 3 black tokens are added when the last 2-, 3- and 4-train is bought
  * At game end each black token costs between $12 and $60, depending on the total number of tokens held and on the regime
  * Ties go to the player with fewer black tokens, then fewer white tokens

# <a name="private-companies">Private Companies</a>
| Private | Value / Revenue | Ability |
|---|:-:|---|
| A: Investidores Unidos | $35 / $15 | Once per game, at the start of a Stock Round, fix the par price of a company not yet started |
| B: Empreiteiros Montoya | $40 / $10 | Once per game, the owning company lays the Laguna tile for free, without a route |
| C: Misioneros Campesinos | $45 / $10 | The owning company may discard a paramilitary token without choosing a side |
| D: Ferramenteria Ochoa | $50 / $5 | Once per game, discard a 2- or 3-train and pay only the difference for a train from the bank |
| E: Casa Ruiz de Assistencia | $55 / $10 | From the first 3-train, may be donated to a company its owner presides over, which gets $150 |
| F: Ingeniería Real | $60 / $10 | Once per Operating Round, an extra yellow tile lay for $25 plus terrain |
| G: Expresso Resplandor | $65 / $10 | Towns do not count toward the owning company's train range |
| H: Gutiérrez y Asociados | $70 / $15 | A high dividend adds 10% of it to the owning company's treasury |
| I: Orejuela Abogados | $75 / $20 | At the coup, the owning company may discard one alignment token before the tokens cancel out |
| J: Sanchez Ingeniería | $80 / $20 | $25 discount on mountains and $15 on farms |
| K: Hernandez Abogados | $85 / $5 | Once per Operating Round, a black token drawn because of the owning company is returned and redrawn |
| L: Banco de La Nación | $180 / $40 | Can never be bought by a public company |
| M: Sociedade Caja Negra | $40 / $5 | Once per Stock Round, draw a corruption token and receive $5 times the phase number, without using the turn |
| N: Emisarios de las Sombras | $60 / $15 | Once per game, remove a paramilitary token; the president takes 2 black corruption tokens |

All private companies close at the coup.

# <a name="optional-rules">Optional Rules</a>
* Faster Private Auction: bids must raise the previous bid by at least $10 instead of $5

# <a name="implementation-notes">Implementation Notes</a>
* The implementation follows the rules summary "18Junta Rules for Those Who Know 1830", which describes the digital game
* Hernandez Abogados (K) redraws automatically
* The Veto rule of the physical game is not used
* The political track position, the corruption bag and each player's tokens are shown on the Info page; company cards show their alignment tokens, and player cards show their corruption tokens

[Open Issues](https://github.com/tobymao/18xx/issues?q=is%3Aissue+is%3Aopen+18Junta)
