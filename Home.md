# Table of Contents

Welcome to the 18xx.games wiki!

[Resources](#resources)     
[Games](#games)   
[Developers](#developers)    
[Caveats](#caveats)     

# <a name="resources">Resources</a>
* [[FAQ]]
* [[Power User Features]]
* [[Auto actions]]
* [[18xx Online Communities, Media, and Resources]]
* [[Common Rule Interpretations]]


# <a name="games">Games</a>
* [[1817]]
* [[1817NA]]
* [[1817WO]]
* [[1822]] (alpha)
* [[1824]] (pre-alpha)
* [[1828.Games]] (beta)
* [[1830]] (beta)
* [[1836Jr-30]]
* [[1846]]
* [[1849]] (beta)
* [[1860]]
* [[1861]]
* [[1867]]
* [[1877]] (alpha)
* [[1882]]
* [[1889]]
* [[1893]] (pre-alpha)
* [[18AL]]
* [[18Chesapeake]]
* [18Chesapeake: Off the Rails](https://github.com/tobymao/18xx/wiki/18Chesapeake:-Off-the-Rails) (beta)
* [18CO: Rock & Stock](https://github.com/tobymao/18xx/wiki/18CO:-Rock-&-Stock)
* [[18CZ]] (alpha)
* [[18GA]]
* [[18LosAngeles]]
* [[18Mag]] (beta)
* [[18MEX]]
* [[18MS]]
* [[18SJ]] (alpha, prototype)
* [[18TN]]
* [Harzbahn 1873](https://github.com/tobymao/18xx/wiki/Harzbahn-1873)

***

# <a name="devlopers">Developers</a>

* [[Developing for 18xx.games]]
* [[Developing FAQ]]

# <a name="caveats">Caveats</a>
In come cases it may be possible to play in ways that violate the rules. Players should be aware of these cases and check their actions to confirm that they are legal. A few examples:
* Track loops may not be recognized as traversing the same track twice, so that it may be possible to illegally place a tile by extending the loop with track that is unreachable. 

  In [the example](https://github.com/tobymao/18xx/issues/4287) below from 18Chesapeake, the loop running J4 > I3 > H2 > G1 > F2 > G3 > H4  > H2 > I3 (gray arrows) makes it possible for the C&A to extend from I3 into I5 (e.g., with tile 4, rotation 0) even though that hex is not reachable.

  <img src="https://user-images.githubusercontent.com/757327/111218198-cde2e400-85ac-11eb-8538-8cf6dceabdb1.png" width=400>