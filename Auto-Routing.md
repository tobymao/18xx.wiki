## Usage

When initially creating a game, enable <samp>Auto Routing</samp> under <samp>Game Options</samp>. Auto Routing is disabled by default.

While choosing routes, press the <kbd><samp>Auto</samp></kbd> button to run Auto Routing to find the highest-paying routes.<br>
![Screenshot 2021-06-20 1 08 25 PM](https://user-images.githubusercontent.com/1711810/122790110-d95d3f80-d26c-11eb-9ff5-d65e08cf5157.png)<br>
This may cause the page to be unresponsive for a few seconds while routes are calculated. You may have to click <kbd><samp>Wait for site to respond</samp></kbd> if your browser pops up a warning.

If you have already manually chosen routes for a train (e.g. if the route is colored in), those routes **will not** be autorouted.

If you'd like to start from scratch and recalculate all routes, press <kbd><samp>Clear All</samp></kbd> and then <kbd><samp>Auto</samp></kbd>.

## Performance

Auto Routing may not find an optimal set of routes for every situation. It may timeout if processing is taking too long.

Games with large maps and "Lawson" style track are more likely to timeout.

Auto Routing will not always find the optimal routes for games that require the home token to be used for at least one route or that require routes to intersect (such as [[1860]], [[1862]] and [[Harzbahn 1873]]). 

It also does not work with titles like [[18ZOO]] because of powers that bend rules (like wings).

Routes are calculated on your local computer (not the server), so it will likely be faster on computers versus phones.

Choosing at least one train route manually will drastically speed up calculation, as those routes will be "locked" and Auto Routing will attempt to optimize the other routes.

While calculating routes, progress messages are [logged to the browser console output](https://developer.chrome.com/docs/devtools/open/#console).
