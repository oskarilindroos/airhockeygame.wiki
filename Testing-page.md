# Testing strategy

Since we are developing a game, we decided to conduct all testing manually, as is common practice in game development.

# Test cases

* Test Case 1
  * Player is able to move the player using a mouse or finger on a touch device.
  * Join a game and try to move the player - Player moves.
* Test Case 2
  * Player should be able to win the game by scoring 5 goals before the opponent or by having more points than the opponent when the 5 minute timer runs out.
  * Play the game until you score 5 points or let the timer run out - Player who scored 5 points first or had more points when timer ran out should win.
* Test Case 3
  * Player is able to join a game through a link.
  * Open game link - You should automatically join the lobby.
* Test Case 4
  * Player is able to create a game by generating a new link.
  * Click create game button - Game link should be generated.
* Test Case 5
  * Game physics need to work properly.
  * Try hitting the puck as a player - The puck should move when hit by player.
* Test Case 6
  * When the game ends the final score and the winner is displayed, then both players are returned to the same game room.
  * Win the game - Winner and "return to lobby" button is displayed to both players'.
* Test Case 7
  * Player is not able to move the paddle over the half line or outside the play area.
  * Try to move the player to the opponents half - Player should stop at the halfway line.
* Test Case 8
  * Description
  * Step to perform - Expected result
* Test Case X
  * Description
  * Step to perform - Expected result
* Test Case X
  * Description
  * Step to perform - Expected result
* Test Run Results


- When both players have pressed the ready button the game starts.
- After both players have pressed the ready button a 3 seconds countdown is shown and the game begins after it.
- When player creates a game link the player is automatically moved to the game room.
