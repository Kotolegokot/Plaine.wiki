* Singleplayer mode
    1. Think about the name
    1. Fix controlling
    1. Change viewport size when window is deformed
    1. `GUI`
    1. Use appropriate numbers for positions, sizes and so on ~(0..10)
    1. !! do some items from `Multiplayer`
    1. `Other`

* GUI
    * Make PAUSE_MENU and GAME_OVER transparent (or semitransparent)
    * Create beautiful button sprites
    * Create beautiful labels
    * Use something different than Irrlicht's GUI :3
    * Create scoreboard
    * Let player enter his nick somewhere

* Other
    * Test the game on different machines
    * Use Doxygen for documentation

* Multiplayer
    1. Create server taking all the inputs and giving away objects' orientation, position, angular and linear velocities.
    1. Make client only send inputs and receive objects' parameters.
    1. Make server store scores.
    1. Make ObstacleGenerator use several threads
    1. Now that client is separated from server, implement client using Ogre3D instead of Irrlicht