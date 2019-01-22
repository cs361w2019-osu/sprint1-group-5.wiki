# User Story #1

As a player, I want a bot to play against to make the battleship game interesting to play. 
* bot should place their boats in random locations that reside within the bounds of the board and don't overlap
* player should be notified if the bot hits one of the user's ships
* player should be notified if the bot wins

# User Story #2

As a player, I want feedback on my attacks so that I can strategize and play the game.
* Reporting if a ship has been hit
* Reporting if the attack missed
* Reporting if an attack is invalid
* Reporting wins or losses for the user and the bot

# User Story #3

As a player, I want to be able to place ships on the board to be able to play battle.
* A user should be able to place a ship on the board
* The ship should stay in bounds or return false
* Ships should hold a list of occupied squares