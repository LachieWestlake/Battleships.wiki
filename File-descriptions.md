o	DeploymentController.vb – Controls the player actions during the deployment phase. 
o	DiscoveryController.vb – Handles the battle phase and accepts user input when attacking during the game.
o	EndingGameController.vb – Manages the interactions at the start of the game.
o	GameController.vb – Controls the game, manages user input and displays the current state of the game
o	GameLogic.vb – The main game loop that opens the window, loads resources, loops through the game and stops music and frees resources when the game ends. 
o	GameResources.vb – Holds all of the resources that are loaded in.
o	GameState.vb – controls the state of the Battleships game play and which screen the player is currently viewing. 
o	HighScoreController.vb – controls the displayingand collecting of high score data.
o	MenuController.vb - The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.
o	UtilityFunctions.vb - This includes a number of utility methods for drawing and interacting with the Mouse.
o	AIHardPlayer.vb – The most advanced level of AI in this game
o	AIMediumPlayer.vb – A less advanced level of AI
o	AIOption.vb – An enumeration holding the ai difficulty levels
o	AIPlayer.vb – The parent class of AI medium player and AI hard player that deploys ships and shoots at tiles
o	SeaGrid.vb - The SeaGrid is the grid upon which the ships are deployed.
o	TileView.vb – An enumeration holds the values visible for each tile
o	ShipName.vb – The names of all the ships in the game
o	ResultOfAttack.vb – An enumeration holding the result of each attack
o	AttackResult.vb – Gives the result after a shot has been made
o	Tile.vb – Each tile knows its location, whether it has a ship or not and whether it has been hit before
o	Ship.vb – Each ship knows its name, size, hits taken, location and direction. 
o	SeaGridAdpter.vb - The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.
o	Player.vb – the parent class of AIPlayer. Can see it’s player grid and enemy grid and check if all ships are deployed and if all ships are destroyed
o	Direction.vb – An enumeration holding the directions that a ship can be orientated in. 
o	ISeaGrid.vb – Read only interface of the grid. Allows each player to see and attack their opponents grid
o	BattleShipsGame.vb – Adds the 2 players to the game, only starts the game when all player ships are deployed, allows players to shoot and swap turns, checks if players are destroyed

