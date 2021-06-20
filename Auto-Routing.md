## Usage

When initially creating a game, enable `Auto Routing` under "Game Options". It is disabled by default.

Click the new `Auto` button on the route selection step to attempt to find the highest-paying routes. This may cause the page to be unresponsive for a few seconds while routes are calculated. You may have to click "Wait for site to respond" if your browser pops up a warning.

If you have already manually chosen routes for a train, those trains **will not** be autorouted

If you'd like to start from scratch and recalculate all routes, click `Clear All` and then `Auto`.

## Unsupported Games 

Certain games do not currently support auto routing:
* 1860
* 1862

## Performance

Auto routing is calculated on your local computer (not the server), so performance will improve on a desktop versus a laptop, for example.

Games with large maps and "Lawson" style track will take longer to calculate routes.

The Auto Routing algorithm has time and resource limits, so it may not find an optimal set of routes for every situation.

Choosing train routes manually will drastically speed up calculation, as the algorithm holds those routes constant and attempts to optimize routes for the other available trains.

While calculating routes, progress messages are [logged to the browser console output](https://developer.chrome.com/docs/devtools/open/#console)
