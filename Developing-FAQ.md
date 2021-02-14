### Running specific tests
```
docker-compose exec rack rspec spec/lib/x_spec.rb -e 'desc'
docker-compose exec rack rspec spec/lib/x_spec.rb:5:10
docker-compose exec rack rspec spec/lib/x_spec.rb:134
```
### Testing a game
Add a game json to `spec/fixtures` and tests will run through it with the server-side engine code (https://github.com/tobymao/18xx/blob/master/spec/lib/engine/games/game_spec.rb#L12-L30).
You can also set up tests for the fixture at specific actions to verify game state. This is a useful way to debug by setting up breakpoints in a test right before the broken action and then step through the ruby code: https://github.com/tobymao/18xx/blob/master/spec/game_state_spec.rb
