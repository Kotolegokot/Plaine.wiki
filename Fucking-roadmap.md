* Singleplayer mode
    1. Think about the name
    1. Fix controlling
    1. Change viewport size when window is deformed
    1. Make GUI look nice
         1. Make PAUSE_MENU and GAME_OVER transparent
         2. Create beautiful button sprites
    1. Use appropriate numbers for positions, sizes and so on ~(0..10)
    1. Create scoreboard
    1. !! do some items from `Multiplayer mode`

* Other
    * Test the game on different machines
    * Use Doxygen for documentation

* Multiplayer mode
    1. Create server taking all the inputs and giving away objects' orientation, position, angular and linear velocities.
    1. Make client only send inputs and receive objects' parameters.
    1. Make server store scores.
    1. Make ObstacleGenerator use several threads