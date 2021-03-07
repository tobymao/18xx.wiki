## <a name="auto">Auto actions</a>


# Stock rounds:

Auto Buy and Auto Pass have shenanigan protection built in.
They will try to operate in a fail-safe way as possible. This means that they can over-cautiously disable themselves; this is intentional to ensure that the behaviour is as safe as possible.

Auto actions will disable themselves if:
* An action other than Buy, Sell, Short or Par is performed. These may be improved in future (e.g., 1822 bid passes)
* Someone pars a new corporation (and shares can be sold)
* Someone sells any shares
* Someone shorts a share
* Someone buys in an corporation where the presidency is not secure (i.e., doesn't have 50%/60%)
* Someone is buying in the corporation you're buying in and they could become the president with one more buy action.
(Please note this does not know the game specific rules to buy these shares such as 1849)

WARNING: The code ignores 1822 bid passes at present; don't activate it.