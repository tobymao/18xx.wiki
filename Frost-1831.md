# Table of Contents

[General Information](#general-information)  
[Overview](#overview)  
[Opening Auction](#opening-auction)  
[Corporations and Factions](#corporations-and-factions)  
[Influence and the Influence Arena](#influence)  
[Stock Rounds](#stock-rounds)  
[New London's Parliament](#parliament)  
[Voting Rounds and Market Regulation](#voting)  
[Operating Rounds](#operating-rounds)  
[Favors](#favors)  
[Turmoil](#turmoil)  
[Intervention](#intervention)  
[Blizzard](#blizzard)  
[Game End and Final Resolution](#game-end)  
[Variants](#variants)  
[Implementation Notes](#implementation-notes)

***

# <a name="general-information">General Information</a>
* Designed by Alexandre Madu
* 2-5 Players
* Location: New London, a frozen land where railroads compete for the favour of four political Factions
* [Rules (v0.969)](https://boardgamegeek.com/filepage/331178/rulebook-v0933)
* [Map](https://18xx.games/map/Frost%201831)
* [Tiles](https://18xx.games/tiles/Frost%201831/all)
* [Market](https://18xx.games/market/Frost%201831)
* Status: **alpha**. Games may be archived without notice when the implementation changes.

# <a name="overview">Overview</a>
Frost 1831 keeps the familiar 18xx framework (stock rounds, operating rounds, share-based Corporations, an escalating train rush) and adds a political layer on top of it. Four Factions compete for power in New London's Parliament:

| Faction | Path | Opposition |
|---|---|---|
| **Technicians** (TEC) | Reason | Guardians |
| **Lords** (LOR) | Tradition | Expansionists |
| **Guardians** (GUA) | Faith | Technicians |
| **Expansionists** (EXP) | Progress | Lords |

Every Corporation supports two Factions. Corporations earn **Influence** and allocate it to the Factions they support, which moves the **Government marker** in the Influence Arena. The Faction whose quadrant holds the marker governs; its opposite is the Opposition. When Turmoil strikes, the Government's main supporter is rewarded and the Opposition's main supporter is punished.

From the first 3-train, Factions also become investable entities. Players buy Faction certificates in Parliament, Factions vote on the Market Regulation, lay track and place bases on the map, and pay dividends to their certificate holders.

The round sequence is **Stock Round → Voting Round → Operating Rounds**. The Voting Round only happens once at least one Faction has been founded.

# <a name="opening-auction">Opening Auction</a>
Players bid for the **right to buy** the next item of the opening packet. Bids start at £5 and rise in £5 steps, and passing drops a player out of that auction. The winner pays the bid and then either:
* buys one of the six Private Companies at face value, or
* buys the President's certificate of a Corporation and sets its par price.

If everyone passes, the first player buys at no extra cost. The auction ends when the opening packet is sold.

| Private | Value / Rev. | Ability |
|---|:-:|---|
| **Diggers** | £20 / £5 | Blocks I4 while owned by a player. When a Corporation buys it, it must immediately lay an extra yellow tile on I4 at no cost |
| **Explorers** | £40 / £10 | Blocks I10, J7 and K10 while owned by a player. When a Corporation buys it, it must immediately lay an extra yellow tile on one of those hexes at no cost |
| **Convoy** | £60 / £15 | The owner gains 1 Influence and may allocate it at any time to a Corporation or Faction they preside over, without moving the Government marker |
| **Affiliate** | £80 / £20 | During a Stock Round, may be exchanged for a Faction certificate of the owner's choice |
| **Old Guard** | £90 / £20 | Comes with 1 certificate of Old England Corp. Blocks C6 and E6 while owned by a player |
| **Grand Junction** | £0 / £10 | Comes with the President's certificate of New Grand Junction, whose par price is set and paid immediately. Cannot be bought by a Corporation |

Private Companies close with the first 5-train.

<img width="850" alt="Opening auction" src="https://github.com/user-attachments/assets/5c601722-6da4-40bb-9b96-a54e146c605c" />


# <a name="corporations-and-factions">Corporations and Factions</a>
Eight Corporations: Southern Coal Mine (CM), Dead Lake Venture (DL), East County Railroad (EC), New Grand Junction (GJ), Hunting & Farming Company (HF), Old England Corp (OE), Snow Pilgrims' Railway (SP) and Twin Villages Guild (TV).

* Initial offering prices are £60 to £100 (pink column on the market). Capitalization is full.
* When a Corporation floats, its President chooses the **two Factions it supports**, one at a time. Each choice moves the Government marker one step toward that Faction. With the *Parliamentary Intervention* variant, a player's second Corporation must support at least one Faction that their first Corporation does not support.
* Factions are Corporation-like entities with 20% certificates. They start in Parliament (the gray row at the bottom of the market) at £70, have a Treasury, and use bases instead of stations.

# <a name="influence">Influence and the Influence Arena</a>
**Influence** (the blue cubes) is the currency of politics. A Corporation gains 1 Influence when it:
* is the **first** to reach a blue space on the market (300, 240, 200, 160, 120, 80, 60),
* enters the **Influence Zone** (the purple top row); its share price then returns to the space it came from,
* completes a **New London Route** hex (laying track that connects the dashed route marked on the map), or
* buys a **D-train** from the depot.

Each Influence goes to one of the Corporation's two Factions. The game asks for the choice when there is one. Allocating Influence to a Faction moves the Government marker one step toward it in the Influence Arena. Influence per Faction is capped:

| Phase | 2 | 3 | 4 | 5 | 6 | D |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Corporation, per Faction | 3 | 4 | 4 | 5 | 5 | 5 |
| Faction in Parliament | 6 | 6 | 6 | 8 | 8 | 10 |

Players can also hold Influence (from Convoy). A player may use it at any time, and is offered the chance right before each Turmoil.

<img width="850" alt="A Corporation allocates the Influence earned on a New London Route" src="https://github.com/user-attachments/assets/792b55e3-c043-4a8f-a020-553fafde5686" />


*Operating Round: DL completed a New London Route hex and chooses which supported Faction gets the Influence. The Influence Arena shows the Government marker and each Faction's Influence.*

# <a name="stock-rounds">Stock Rounds</a>
* Sell-then-buy, as in 1830. Sold shares move the price down one row per share, and a Corporation that is sold out at the end of the Stock Round moves up.
* The **ownership limit** per Corporation is set by Market Regulation R3 (70% / 60% / 50%). Shares in the yellow column do not count toward the certificate limit.
* The certificate limit depends on the number of players **and** on how many Corporations are still in the game. It drops as Corporations are removed by Interventions.
* A player may not buy back a Faction certificate they sold in the same Stock Round.

<img width="850" alt="Choosing the Factions a Corporation supports" src="https://github.com/user-attachments/assets/2dab6265-3b5a-4133-b398-e076cb6420c2" />

*Stock Round: DL has just floated and its President chooses the Factions it will support.*

<img width="850" alt="Faction certificates in a Stock Round" src="https://github.com/user-attachments/assets/54f12b71-396b-4c55-ae94-c22694504e26" />

*From Phase 3, Faction certificates are sold by Parliament alongside Corporation shares.*

# <a name="parliament">New London's Parliament</a>
The first 3-train opens **New London's Parliament**. From the next Stock Round, players may buy Faction certificates from Parliament at the Faction's current value.
* Faction certificates are 20%; the first one bought is the President's. Each certificate bought gives the Faction 1 Influence and moves the Government marker toward it.
* A player may hold at most 60% of a Faction and may not buy a Faction opposite to one they already hold.
* A Faction is **founded** once 40% has been sold. Its President then places its first base on a reserved city (F3, G8, K14 or M8).
* A Faction's value in Parliament moves right whenever it gains a base or grants a Favor.
* The **Parliament** tab shows the Influence Arena, the current Market Regulation and the Turmoil consequences table.

<img width="700" alt="Parliament Tab" src="https://github.com/user-attachments/assets/2f0bb9f5-c46f-4667-ab87-9a5e8ca2ec4c" />

<img width="850" alt="A Faction places its first base" src="https://github.com/user-attachments/assets/8ff5c65e-4d61-4304-b90c-342ca2a5e5a6" />

*A newly founded Faction places its first base on its reserved city.*

# <a name="voting">Voting Rounds and Market Regulation</a>
After each Stock Round, the founded Factions vote on the **Market Regulation**, starting with the Government Faction and following the Influence Arena order:
1. **Proposal.** The Faction's President picks a criterion and moves it one space for free, or passes.
2. **Vote.** The Factions take turns moving the proposed criterion one space at a time, paying 1 Influence per move, or passing.
3. When every Faction passes in succession, the criterion is **locked** for the rest of the Voting Round, and the next Faction makes a proposal.

| Criterion | Loose | Normal | Tight |
|---|---|---|---|
| **R1. Track Laying** (first + second yellow tile) | £0 + £0 | £0 + £20 | £20 + £20 |
| **R2. Track Upgrade** | £0 any | £20 plain / £0 city | £20 any |
| **R3. Corporation Limit** | 70% | 60% | 50% |
| **R4. Favor** (share price drop with / without Influence) | -2 / -3 | -2 / -4 | -3 / -4 |

All criteria start at Normal (Tight with the *Tight Regulation* variant).

<img width="850" alt="Voting Round: choosing a criterion" src="https://github.com/user-attachments/assets/a5ff7318-1349-4b6d-aae2-d2c41b2f576d" />

<img width="850" alt="Voting Round: voting" src="https://github.com/user-attachments/assets/60fac640-3f96-4c07-8579-f5ec8ebc77ee" />

*Voting Round: a Faction proposes a criterion, then the Factions vote. The highlighted cells show each criterion's current setting.*

<img width="850" alt="Choosing the first Faction" src="https://github.com/user-attachments/assets/e23dce65-809a-4a5c-bba8-388bd3a86c0e" />

*When the Government is neutral, the priority deal holder chooses which Faction goes first.*

# <a name="operating-rounds">Operating Rounds</a>
**Corporations** operate in share-price order as usual: lay track (up to two yellow tiles, or one upgrade; costs follow R1/R2), place a station, run trains, pay or withhold, and buy trains. They may buy Private Companies in Phases 3 and 4.

* **Routes.** A route may not stop at two cities of the same hex: each OO hex and New London (NL) count as a single location. A route through North, New London and South earns **+£50**; a route through New London and an East location earns **+£70** for each East location.
* **Supporter Bypass.** During the train-buying step, the President may move 1 Influence from the Corporation onto a train, marking it with ◆ (e.g. `2 3◆`). That train may run through a full city blocked by a base of a Faction the Corporation supports. The Influence stays on the train if another Corporation buys it and leaves the game with the train.

**Factions** operate before the Corporations, starting with the Government Faction and following the Influence Arena order. When the Government is neutral, the priority deal holder chooses the first Faction. A Faction lays one tile and may place bases. It pays for track and bases with **Influence** from Parliament instead of money:

| Action | Influence |
|---|:-:|
| Yellow tile | 1 (+1 on a £50 mountain, +2 on an £80 mountain) |
| Upgrade to green / brown / gray | 2 / 3 / 4 |
| Place a base | 5 |

A Faction then earns revenue and pays it all to its certificate holders. The revenue is a phase base income (£20 in Phases 3-4, £30 in 5-6, £40 in D), plus the city value of its bases, plus £10 per Intervention certificate and £10 per Influence it holds.

<img width="850" alt="A Faction operates" src="https://github.com/user-attachments/assets/b41573c5-90d5-4869-9fc5-bdca43cbf46d" />

*A Faction's turn: the Influence cost table replaces the usual track costs.*

## Trains

| Train | Price | Count | Rusts on | Event |
|---|:-:|:-:|:-:|---|
| 2 (Hope) | £80 | 8 | 4 | |
| 3 (Long John) | £180 | 5 | 6 | Parliament opens |
| 4 (Ice Breaker) | £300 | 4 | D | Turmoil |
| 5 (The Queen) | £530 | 3 | | Blizzard, Private Companies close |
| 6 (Nightmare) | £630 | 2 | | Turmoil |
| D (Silver Bullet) | £1100 | unlimited | | Turmoil; £300 trade-in for a 4, 5 or 6; the buyer gains 1 Influence |

The train limit is 4 in Phases 2-3, 3 in Phase 4 and 2 from Phase 5.

# <a name="favors">Favors</a>
From Phase 2, a Corporation may ask a Faction for a **Favor**, once per Operating Round and at most 5 times per game. The Faction must have at least £100 and a token left in Parliament.
* The Faction pays **£100** from its Treasury to the Corporation, and its value in Parliament moves right.
* The Corporation either gives the Faction 1 of its Influence or none. Its share price then moves left by the number of spaces set by Market Regulation R4: fewer with Influence, more without.
* A Corporation that must buy a train and cannot afford one may always ask for a Favor, even past these limits. If it cannot get one either, it suffers **Faction Exhaustion** and undergoes an Intervention.

<img width="850" alt="Favor" src="https://github.com/user-attachments/assets/3667bdc8-15a9-45c4-a0d2-d2c41f54102f" />

# <a name="turmoil">Turmoil</a>
The first 4-, 6- and D-trains each trigger a **Turmoil**. Players holding Influence may allocate it first. The Government is the Faction whose quadrant holds the Government marker, and the Opposition is its opposite. The distance of the marker from the centre sets the level (1-3). The **main supporter** of each side is the Corporation with the most Influence for that Faction; ties go to the earlier one in operating order.

| Level | Government | Opposition |
|:-:|---|---|
| 1 | Main supporter's share price moves right | Main supporter's share price moves left |
| 2 | + the Faction and its main supporter gain 1 Influence | + the Faction and its main supporter lose 1 Influence |
| 3 | + the main supporter receives a Favor (£100) without a share price drop | + the main supporter (if it has two or more stations) loses one, replaced by a base of the Government Faction |

With the marker on a neutral line there are no consequences.

<img width="850" alt="Turmoil: choosing the station to lose" src="https://github.com/user-attachments/assets/8e00d89b-54cd-477c-8994-0150ac058c3a" />

*Level 3 Turmoil: Old England Corp, main supporter of the Opposition, chooses which station the Lords take over.*

<img width="500" alt="Faction base after Turmoil" src="https://github.com/user-attachments/assets/62172b84-9931-402d-a48b-3d1c0ecd8888" />

*The Lords' base now occupies OE's former station in D3.*

# <a name="intervention">Intervention</a>
A Corporation whose share price reaches the orange **Intervention Zone** (£0) undergoes an **Intervention** and leaves the game:
1. The Factions **opposite** to the ones it supported each receive one of its certificates (an Intervention certificate, worth £10 of revenue per Operating Round).
2. Its other shareholders are compensated at the par price, first from the Corporation's Treasury and then by the President.
3. Its stations are replaced by bases of those Factions; the President chooses which station goes to which Faction.
4. The President receives Intervention Cards (2 in 2-3 player games, 1 in 4-5 player games). Each counts as a certificate and cannot be sold.
5. The Corporation is removed, the certificate limit drops and a train is removed from the depot.

<img width="850" alt="Intervention" src="https://github.com/user-attachments/assets/cf1173eb-1f13-4695-b260-3aeb5b7180ef" />

*Twin Villages Guild is being intervened: its President chooses which station goes to the Lords.*

# <a name="blizzard">Blizzard</a>
When the first 5-train is bought, a **Blizzard** strikes on every hex marked with a snowflake. Yellow tiles there are removed, together with the stations and bases on them; green, brown and gray tiles survive. A Corporation left without stations is removed from the game.

| Before | After |
|:-:|:-:|
| <img width="400" alt="Before the Blizzard" src="https://github.com/user-attachments/assets/1dc28eac-1f7b-401f-bac4-043c9b98ed6a" /> | <img width="400" alt="After the Blizzard" src="https://github.com/user-attachments/assets/31c5458b-29d3-4aa5-9d11-ee9561b45da4" /> |

# <a name="game-end">Game End and Final Resolution</a>
The game ends when the Bank breaks. If it breaks during a Stock Round, that Stock Round is completed, a Voting Round is held and a full set of Operating Rounds is played; if it breaks during an Operating Round, the current set of Operating Rounds is finished.

Before the final scoring there is a **Final Resolution**:
1. An Endgame Turmoil is resolved.
2. Every Corporation's Influence moves to its Factions.
3. Each Faction converts every 4 Influence into removing one token from Parliament, which raises its value.

Players score cash plus the value of their Corporation shares and Faction certificates.

<img width="850" alt="Map late in the game" src="https://github.com/user-attachments/assets/64403425-4a17-4f41-a957-5d1c4a6e84ce" />

*A late-game map: the colored round tokens are Faction bases.*

<img width="850" alt="Stock market and Parliament" src="https://github.com/user-attachments/assets/5eeade95-b304-401d-b3be-ceeb4149bc09" />

*The market: Influence Zone (purple), first-to-reach spaces (blue), Intervention Zone (orange), initial offering (pink) and the Parliament row with the Factions' values (gray).*

# <a name="variants">Variants</a>
* **Parliamentary Intervention**: a player's second Corporation must support at least one Faction not supported by their first.
* **Tight Regulation**: all four Market Regulation criteria begin at Tight.

# <a name="implementation-notes">Implementation Notes</a>
* The implementation follows rulebook v0.969.
* Favors may be requested from Phase 2, before Parliament opens. Factions are placed on the Parliament track at £70 during setup, and the first 3-train only makes their certificates available.
* A Faction can never have two bases in the same hex. When a Turmoil or an Intervention would place a second one, a different station is chosen.
* [Open Issues](https://github.com/tobymao/18xx/issues?q=is%3Aissue+is%3Aopen+frost1831)
