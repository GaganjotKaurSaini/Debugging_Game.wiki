![Code](C:\Users\Hp\Desktop\b1.png)# BUG 1 – Player cannot reach betting limit.
Limit set to be 0, but game ends with player still with $ 5 remaining. 
## 1. Replication

Test Name	Set Balance Limit 0
Use Case Tested:	Player.java
Test Description:	Game will over when the player balance goes to 0.
Pre-conditions	Player must have some money for play game.
Post-conditions	Player will lose all the money at the end.
Notes:	According to rule while playing the game if player lose all the money and his balance become 0 then game will stop but in this scenario game is over when player remains balance $5.
Result (Pass/Fail/Warning/Incomplete)	
	TEST STEP	EXPECTED TEST RESULTS	P	F
1.		Set bet on ‘ Anchor’	Set bit of $ 5	P	
2.		Dice rolled	Lose the bet	P	
3.		Result	Player balance 0 and Game over.		F
Test Data Table
	1	2	3	4	5
Player  Name	Fred	Fred	Fred	Fred	Fred
Balance	25(after win)	$ 20  (after lose)	$ 20(after win)	$10 (after lose)	$5 (after lose)

## 2. Simplification
 Error in player.java class
Method	Parameters	Mutates	Returns
Constructor	String name, Int age, Int balance	Check the name, age and balance of player should not be null.	Object reference.
Set Limit	Int limit	Limit cannot be 0	Void
blanceExceedsLimit	----	If balance greater than limit then show the balance.	Boolean
blanceExceedsLimitBy	Int amount	Game ends when balance greater than limit.	Boolean
takeBet	Int bet	Cheks the conditions for bet.	int
receiveWinnings	Int winnings	If winnings less than 0 throw exception.	int
tostring			Name, balance, limit

## 3. Tracing
Code with buggy behaviour
Origin of code is in line no 59. Below is the screen shot which shows the code with origin of bug and output where game ends when player balance is $ 5. 

ScreenShot of Code and Output which shows buggy behaviour.

 ![abc](C:\Users\Hp\Desktop\b1.png)

## 4. Resolution

Code and output after eradicated bug.
 

Test Name	Set Balance Limit 0
Use Case Tested:	Player.java
Test Description:	Game will over when the player balance goes to 0.
Pre-conditions	Player must have some money for play game.
Post-conditions	Player will lose all the money at the end.
Notes:	While playing the game if player lose all the money and his balance become 0 then game will stop.
Result (Pass/Fail/Warning/Incomplete)	
	TEST STEP	EXPECTED TEST RESULTS	P	F
4.		Set bet on ‘ Anchor’	Set bit of $ 5	P	
5.		Dice rolled	Lose the bet	P	
6.		Result	Player balance 0 and Game over.	P	
Test Data Table
	1	2	3	4	5
Player  Name	Fred	Fred	Fred	Fred	Fred
Balance	25(after win)	$ 20  (after lose)	$ 20(after win)	$10 (after lose)	$5 (after lose)

