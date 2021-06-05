Auto routing is now implemented and working for most games (not 1860 or 1862). It is very expensive and is slow for games with Lawson track or a big open map.

Auto routing is enabled per game and is default off. You click the Auto button when selected routes. It will use any prepopulated routes and fill in empty trains. This can drastically reduce computation.

The algorithm has a couple timeouts and limits so it shouldn't run for more than 20 seconds, meaning it won't always find the optimal route. In the future, we may add the ability for you toggle these settings.

You can look at the progress of the auto router in the console.