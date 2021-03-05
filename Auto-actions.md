## <a name="auto">Auto actions</a>


# Stock rounds:

On the Buy and Passes there is shenanigan protection built in.
This will try to operate in a fail-safe way as possible. This means that can be over-cautiously disable itself, it is intentional to ensure that the behaviour is as safe as possible.


Reasons why it'll disable itself:
* An action other than Buy, Sell, Shorts or PAR was performed. These may be improved in future (1822 bid passes)
* Someone PARs a new corporation (and shares can be sold)
* Someone sells any shares
* Someone shorts a share
* Someone buys in an corporation where the presidency is unsecure (i.e. doesn't have 50%/60%)
* Someone is buying in the corporation you're buying in and there there is one share they could buy that would make them the president.
(Please note this does not know the game specific rules to buy these shares such as 1849)

WARNING: The code ignores 1822 bid passes at present, don't activate it.