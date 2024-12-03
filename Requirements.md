## General information

We are building an air hockey browser game using websockets. The game is made for anyone willing play it.

Possible problems during the project:

- Communication
- Using new unknown technologies
- No previous work experience with the project team.

## Technical requirements

- Client
  - TypeScript v5.6.2
  - Vite v4
  - HTML5
  - CSS
  - HTML Canvas
- Server
  - TypeScript v5.6.2
  - Node.js v20.17.0
  - ws (websocket) v8.18.0
  - Express v4.21.0
  - Docker v27.2.0
- Database
  - MySQL
- Hosting
  - Frontend and Backend will be hosted on Oracle Cloud as Docker containers.

## Functional requirements

- Player is able to move the ice hockey puck using a mouse or finger on a touch device.
- Player should be able to win the game by scoring 5 goals before the opponent or by having more points than the opponent when the 5 minute timer runs out.
- Player is able to join a game through a link.
- Player is able to create a game by generating a new link.
- Game physics need to work properly.
- When the game ends the final score and the winner is displayed, then both players are returned to the same game room.
- Player is not able to move the paddle over the half line or outside the play area.
- When both players have pressed the ready button the game starts.
- After both players have pressed the ready button a 3 seconds countdown is shown and the game begins after it.
- When player creates a game link the player is automatically moved to the game room.

## Non-functional requirements

- Game loads fast on browser.
- Smooth framerate.
- Gameplay is smooth.
- Low delay on inputs.
- Game should work across different browsers.
- Game should work on mobile.
- Game should handle large number of simultaneous players.
  Interfaces

The client connects to one backend endpoint to establish a websocket connection.
