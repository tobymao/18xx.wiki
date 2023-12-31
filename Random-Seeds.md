# What is the random seed?

When creating a new game, you can enter a number into the "Optional random seed" field, and it will determine player order and the outcome of random events within the game--for example, which corporation's presidency comes with the Cornelius Vanderbilt private company in 18Chesapeake, or the order of the private companies up for auction in 1822.

# Reusing a game’s seed

To get the seed for an existing game, open the game, go to the Tools tab, and click the "Copy Random Seed" button under "Game Data". When creating a new game, this seed can be pasted into the "Optional random seed" field, or you can paste it into a text file to save for later use.

# Generating a seed for a specific outcome

In an IRB console, paste in the `find_seed()` function below. You can pass it a block that tests for the setup you want. `find_seed` iterates on the seed number until the given block returns true, and then it returns the seed. The `example()` function shows how to find a seed that will let you set up an 1822 game with the private companies P1, P3, and P12 being the first three companies available to auction.

```
# frozen_string_literal: true

require 'engine'

# find a useful seed by creating games with increasing seed values until the
# given block returns true
#
# title - string
# player_names - passed as `names` arg to game class
# log_every - log the number of tried seeds seed periodically; pass 0 to never log
# kwargs - passed to game class; if an id is given it will be used instead of 0
#          for the first game
# block - takes a Game instance, returns true if the desired conditions are met
def find_seed(title, player_names, log_every: 50, **kwargs)
  game_class = Engine.game_by_title(title)
  attempted = 0
  seed = kwargs.delete(:seed) || 0
  loop do
    puts "Checked #{attempted} seeds..." if !log_every.zero? && (seed % log_every).zero? && !seed.zero?
    game = game_class.new(player_names, seed: seed, **kwargs)
    break if yield(game)

    attempted += 1
    seed += 1
  end
  seed
end

def example
  companies = %w[P1 P3 P12].sort

  find_seed('1822', %w[a b c d]) do |game|
    game.bank_companies('P').slice(0, 3).map(&:id).sort == companies
  end
end
```

# Broken hotseat games

Before [#10070](https://github.com/tobymao/18xx/pull/10070), the seed only determined player order. Consequently, hotseat games created before that time have a `seed` in their `settings` which is incompatible with the latest code. Those hotseat games can be fixed by opening the browser console, copying in the code from [migrate_seed_hotseat.js](https://raw.githubusercontent.com/michaeljb/18xx.games/93848b9a7ed1e65457890e3ad7e6aedca71fe971/scripts/migrate_seed_hotseat.js) and hitting enter, then entering either `migrate_all()` or `migrate_by_id()` with the hotseat game ID to migrate, e.g., `migrate_by_id('hs_onvmiaqn_146701')`. Hotseat games on devices where the browser console cannot be opened are not able to be migrated. **NOTE:** always be cautious when pasting code into your browser console. If you don't understand the code you are executing, or any of the steps involved, it is safest to simply delete your old hotseat games.