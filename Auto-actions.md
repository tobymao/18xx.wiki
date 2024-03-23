Auto Actions are available on the Auto tab in each game.

# Stock rounds

Auto Buy and Auto Pass have shenanigan protection built in.

They will try to operate in a fail-safe way as possible. This means that they can over-cautiously disable themselves; this is intentional to ensure that the behaviour is as safe as possible.

Auto actions will disable themselves if:
* An action other than Buy or Par is performed. These may be improved in future (e.g., 1822 bid passes)
* Someone pars a new corporation (and it is currently legal for shares in that corporation to be sold by players)
* Someone sells any shares
* Someone shorts a share
* Someone buys a share in an corporation where the presidency is not secure (i.e., the president doesn't have 50%/60%)
* Someone buys a share in the same corporation you're buying shares in and they could become the president with one more buy action
* 18Mex, et.al: Non-standard share sizes such as 5% are available 
* 1849: The 20% last share of any corporation is purchasable
* 1822: Someone outbids you
* It is the end of the round in which they are turned on. 

Note that auto actions are canceled if a triggering event occurred since your last action. Thus, for example:

* Sally buys a share of stock.
* George sells a share and buys another.
* Sally sets auto-pass.

When Sally's next turn comes up, the auto-pass is canceled due to George's stock sale - even though Sally set the auto-pass after George's action.

# Auction rounds

Currently available in 18EU (modified dutch) and 18MT (waterfall) only. It will be expanded to other games after use and feedback.

## 18EU's Modified Dutch Auction

Only one minor can be selected for auto bidding at a time. If a player chooses a minor that is different from the one you've selected, your auto bid will be disabled. You can then fill in an auto bid for the current minor.

**Checking only "Maximum Bid"**
* If nobody has bid, will place the first $100 bid
* If not winning the auction, will increase the current bid by $5
* If the current price for the auction is the specific maximum bid or higher, will return control to the player(1)

**Checking only "Buy Price"**
* Buys the current minor if the minor price matches the buy price setting, otherwise passes
* Disables if someone else bought the minor before reaching the buy price
* If someone has bid (starting the auction), will return control to the player(1)

**Checking both "Maximum" and "Buy Price"**
* Buys the current minor if the minor price matches the buy price setting, otherwise passes
* Disables if someone else bought the minor before reaching the buy price
* If someone has bid (starting the auction), will follow the steps for checking "Maximum Bid"

**Checking "Pass After"**
(1) In both cases, instead of returning control to the player, passes, leaving the auction

# Merger and Acquisition Rounds

_need text here_