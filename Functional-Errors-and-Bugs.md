Functional Errors: C# Battleships
Lachlan Westlake (102109556)

Team: 4

Lab: SWE20001 (Tue 12:30-2:30)
Introduction:
These are the functional errors and bugs on the battleship project for VB.

Functional Errors and Bugs
-	Ships place 3 spaces away from where intended

<i>In DeploymentController.cs, where the row value is calculated, it does not account for the space above the grid</i>
-	After swapping the rotational mode you cannot swap back 

<i>In DeploymentController.cs, both directional change buttons being clicked result in the orientation of the ship being set to left/right</i>
-	You cannot hit play after placing a ship because when clicking on the button because the ship is placed outside the field unless you are placing the small ship

<i>Fixing the first error with the placing of ships should fix this problem</i>
-	You can hit the play button before placing all the ships even if it goes invisible

<i>When pressing the play button (the position where the play button would be as it is not visible until all ships are deployed) with an undeployed ship equipped, the game attempts to place the ship 3 rows below the top of the board in line with the mouse position (due to the first error) and if there are no ships present at that spot the ship is deployed there and the game starts.</i>
-	It says ‘The AI destroyed the enemy’s aircraft <i>ShipName</i>’ instead of 'The enemy destroyed your <i>ShipName</i>' when the AI destroys one of the human player's battleships

<i>In SeaGrid.cs, there should be a variable for who the ship belonged to instead of having it hard coded as the enemy's ship.</i>
-	The grid coordinates when attacking/destroying a ship are wrong/off by [1,1]

<i>The grid starts with [0,0] in the top-left corner. Though this may not have been an bug, it would be better for the grid to start at [1,1]</i>
