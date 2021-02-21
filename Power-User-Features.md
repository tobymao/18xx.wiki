## <a name="hotkeys">Hotkeys and Shortcuts</a>
At least on Firefox you need to click once to focus the game area for hotkeys to work ([details](https://github.com/tobymao/18xx/pull/3811#issue-572563297)).
### History
- [←] previous action
- [→] next action
- [↑] jump to beginning of round/previous round
- [↓] jump to next round
- [Home / fn+←] jump to beginning of game
- [End / fn+→] jump to current action / end of game
- [Ctrl+z] undo previous action
- [Ctrl+y] redo previously undone action

### Tabs
_Typing the tab's letter when already on the tab brings the interface back to the "Game" tab. This facilitates a "quick look" feature. For example, type "m" two times to see the Map and toggle back to the Game tab._
- [G]ame
- [E]ntities
- [M]ap
- Mar[k]et
- [I]nfo
- [T]iles
- [S]preadsheet
- T[o]ols
- [A]sync

### Chat
- [c] activate chat input
- [esc] exit chat

### Map
- [-] zoom out
- [0] reset zoom
- [+] zoom in

## <a name="search">Search</a>
**[PR is not reviewed yet. Things may change.]**

Searchable columns:
|Column|Examples|Weight|
|---|---|---|
|full title|18Chesapeake, 1849|A|
|short title|Chesapeake, 49|A|
|users|Francis, 1830-Lover|B|
|description|open async game|C|
|round|Stock Round|D|
|turn|5|D|
|optional rules|Short Squeeze, Modern Trains|D|

All queries are _case insensitive_. Available operators are `&` [and], `|` [or] and `!` [not] as well as `()` for grouping and `:*` for trailing wildcards. It’s possible to limit search terms to specific columns/weights by using `term:ABCD` or in combination with wildcard: `term:*ABCD`. Stop words are ignored. [For more details cf. [Text Search Functions and Operators](https://www.postgresql.org/docs/13/functions-textsearch.html) and [Text Search Controls](https://www.postgresql.org/docs/13/textsearch-controls.html).]
Simple search queries without any operators are expanded: `mik han` => `mik:* & han:*`. The input is updated accordingly.
Results are sorted by last update (descending).

Examples:
* `Francis` is expanded to `francis:*` and finds games with `Francis` in the description or a user of that name, but also longer names or descriptions like `FrancisT`.
* `frAncis:b` finds user `FranCis` (`:B` => weight B = users; no * => exact match)
* `francis:BC` finds games with `Francis` in description _or_ users.
* `60 Fran Tom stock 5` is expanded to `60:* & fran:* & tom:* & stock:* & 5:*` and would e.g. match 1860 games with Francis and Tom in Stock Round 5, but also a game of any title with description "ICE 606 Frankfurt Stockholm 5pm tomorrow". 
`60:a & fran:*b & tom:*b & stock:d & 5:d` is more restrictive. This would also find the first game, but not the latter.
* `ches:* & alice & bob & !(carol | eve)` would list 18Chesapeake games with users Alice and Bob without Carol or Eve. The same query would also match games of any title with the same cast of characters, but with a description of "we love Cheshire Cat!" or a third user named ChessMaster.
* `ches:*a & !rails:a` would find 18Chesapeake games and reject 18Chesapeake: Off the Rails games.

There’s no search for Hotseat Games (yet).
If you encounter any bugs please ask on [Slack](https://18xxgames.slack.com/archives/CV3R3HPUZ) or [file an issue](https://github.com/tobymao/18xx/issues).