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
-	You cannot hit play after placing a ship because when clicking on the button because the ship is placed outside the field unless you are placing the small ship
-	You can hit the play button before placing all the ships even if it goes invisible
-	It says ‘The AI destroyed the enemy’s aircraft carrier’ instead of your carrier
-	The grid coordinates when attacking/destroying a ship a wrong/off by [1,1]
-       The field for inputting your highscore is too small for 3 letters