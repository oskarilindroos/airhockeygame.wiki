General information
        Description
        We are building an air hockey browser game using websockets. The game is made for anyone willing play it.
        User Needs - explain the user needs for this software.
        
Assumptions and Dependencies - what assumptions are you making that could cause an error in your approach? Is the project reliant on any other factors that could affect the development of the software?
        Possible problems during the project:
             Communication
             Using new unknown technologies
             No previous work experience with the project team.

Technical requirements (Detailed technical stack description, languages, versions, etc.) (can be own page)
        Frontend
            TypeScript v5.6
            HTML latest
            CSS latest
            HTML Canvas latest
        Backend
            TypeScript v5.6
            Node.js v20.17.0
            Websocket v1.0.35
            Docker v27.2.0
        Database
            Database will be implemented if there is time.
        Hosting
            Frontend and Backend is hosted on Render.
Functional requirements
        Player is able to move the ice hockey puck using a mouse or finger on a touch device.
        Player should be able to win the game by scoring 5 goals before the opponent or by having more points than the opponent when the 5 minute timer runs out.
        Player is able to join a game through a link.
        Player is able to create a game by generating a new link.
        Game physics need to work properly.
        When the game ends the final score and the winner is displayed, then the player is given an option to rematch the same opponent or return to main menu.
        
Non-functional requirements
        Game loads fast on browser.
        Smooth framerate.
        Gameplay is smooth.
        Low delay on inputs.
        Game should work across different browsers.
        Game should work on mobile.
        Game should handle large number of simultaneous players.
Interfaces
        The client connects to one backend endpoint to establish a websocket connection.
