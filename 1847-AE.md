# WIP

***

# Table of Contents

[General Information](#general-information)   
[Implementation Notes](#implementation-notes)

***

# <a name="general-information">General Information</a>

* Designed by Wolfram Janich  
* Published by [Marflow Games](https://18xx-marflow-games.de/)  
* [Rules](https://18xx-marflow-games.de/onewebmedia/1847%20AE%20-%20Rules%20EN%20-%20Final.pdf)
* [Map](https://18xx.games/map/1847ae)  
* [Tiles](https://18xx.games/tiles/1847ae/all)
* [Market](https://18xx.games/market/1847ae)  
* [BoardGameGeek](https://boardgamegeek.com/boardgame/23818/1847-pfalz)


# <a name="general-information">Implementation Notes</a>

* Nationalization - price is rounded up (i.e. stock price of 255 results in 383).
* Quarry private companies may be sold between players only once per Stock Round - this condition is not enforced.
* Presidency change - normally the new president decides the split - not implemented; they always give up two 10% shares (and keep a 20% share) if possible.
* Mandatory investor exchange - if the associated corporation has not floated, the player receives the investor certificate anyway, but may not sold it until the company floats.

