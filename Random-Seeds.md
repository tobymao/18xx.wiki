## What is the random seed?

When creating a new game, you can enter a number into the <q><samp>Optional random seed</samp></q> field, and it will determine player order and the outcome of random events within the game – for example, which corporation's presidency comes with the _Cornelius Vanderbilt_ private company in [[18Chesapeake]], or the order of the private companies up for auction in [[1822]].

## Reusing a game’s seed

To get the seed for an existing game, open the game, go to the <kbd><samp>Tools</samp></kbd> tab, and click the <kbd><samp>Copy Random Seed</samp></kbd> button under <samp>Game Data</samp>. When creating a new game, this seed can be pasted into the <q><samp>Optional random seed</samp></q> field, or you can paste it into a text file to save for later use.

## Generating a seed for a specific outcome

In an IRB console, run <kbd>require_relative 'scripts/find_seed'</kbd>. Then you can run the function <kbd>find_seed</kbd>, passing in a game title, array of player names, and a block that returns true when the given game has the setup you want. `find_seed` iterates on the seed number until the given block returns true, and then it returns the seed. For example, this block shows how to find a seed that will let you set up an 1822 game with the private companies P1, P3, and P12 being the first three companies available to auction:

```ruby
companies = %w[P1 P3 P12].sort

find_seed('1822', %w[a b c d]) do |game|
  game.bank_companies('P').slice(0, 3).map(&:id).sort == companies
end
```

## Broken hotseat games

Before [#10070](https://github.com/tobymao/18xx/pull/10070), the seed only determined player order. Consequently, hotseat games created before that time have a `seed` in their `settings` which is incompatible with the latest code. Those hotseat games can be fixed by opening the browser console, copying in the code from [migrate_seed_hotseat.js](https://raw.githubusercontent.com/michaeljb/18xx.games/93848b9a7ed1e65457890e3ad7e6aedca71fe971/scripts/migrate_seed_hotseat.js) and hitting <kbd>Enter</kbd>, then entering either `migrate_all()` or `migrate_by_id()` with the hotseat game ID to migrate, e.g., <kbd>migrate_by_id('hs_onvmiaqn_146701')</kbd>. Hotseat games on devices where the browser console cannot be opened are not able to be migrated.
<br>**NOTE:** always be cautious when pasting code into your browser console. If you don't understand the code you are executing, or any of the steps involved, it is safest to simply delete your old hotseat games.