Functional Errors: C# Battleships
Lachlan Westlake (102109556)

Team: 4

Lab: SWE20001 (Tue 12:30-2:30)
Introduction:
These are the functional errors and bugs on the battleship project for VB.

Functional Errors and Bugs
-	Ships place 3 spaces away from where intended

<i>Line 92 in DeploymentController.vb does not account for the space above the grid</i>
-	After swapping the rotational mode you cannot swap back 

<i>On lines 67-70 in DeploymentController.vb, both directional change buttons being clicked result in the orientation of the ship being set to left/right</i>
-	You cannot hit play after placing a ship because when clicking on the button because the ship is placed outside the field unless you are placing the small ship

<i>Fixing the first error with the placing of ships should fix this problem</i>
-	You can hit the play button before placing all the ships even if it goes invisible
-	It says ‘The AI destroyed the enemy’s aircraft carrier’ instead of your carrier
-	The grid coordinates when attacking/destroying a ship are wrong/off by [1,1]
