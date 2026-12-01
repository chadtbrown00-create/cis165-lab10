# CIS-165 Lab 10: Lottery Simulation

**Course Section:** CIS-165-W198

## Initial Plan

I will create two integer arrays named `winningDigits` and `player`, each containing five elements. I will use a loop and the `rand() % 10` expression to generate five random winning digits between 0 and 9. I will use another loop to ask the user for five digits and store them in the player array.

After collecting the digits, I will use a third loop to compare the corresponding positions in both arrays. Each time the digits in the same position match, I will increase a match counter. Finally, I will display the winning digits, the player's digits, and the total number of matches.
