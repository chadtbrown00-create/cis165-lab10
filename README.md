# CIS-165 Lab 10: Lottery Simulation

**Course Section:** CIS-165-W198

## Initial Plan

I will create two integer arrays named `winningDigits` and `player`, each containing five elements. I will use a loop and the `rand() % 10` expression to generate five random winning digits between 0 and 9. I will use another loop to ask the user for five digits and store them in the player array.

After collecting the digits, I will use a third loop to compare the corresponding positions in both arrays. Each time the digits in the same position match, I will increase a match counter. Finally, I will display the winning digits, the player's digits, and the total number of matches.

## Compile and Run Instructions

The program was written in C++17.

Compile using:

`g++ -std=c++17 -Wall -Wextra lottery.cpp -o lottery`

Run using:

`./lottery`

The program can also be run using OnlineGDB with the C++17 standard selected.

## Testing Records

### Test 1: Two Matches

- Winning digits: `[7, 4, 9, 1, 3]`
- Player digits: `[4, 2, 9, 7, 3]`
- Expected result: 2 matches.
- Actual result: 2 matches.
- Status: Passed.

### Test 2: Five Matches

- Winning digits: `[7, 4, 9, 1, 3]`
- Player digits: `[7, 4, 9, 1, 3]`
- Expected result: 5 matches.
- Actual result: 5 matches.
- Status: Passed.

### Test 3: Zero Matches

- Winning digits: `[7, 4, 9, 1, 3]`
- Player digits: `[0, 0, 0, 0, 0]`
- Expected result: 0 matches.
- Actual result: 0 matches.
- Status: Passed.

### Test 4: Repeated Digits

- Winning digits: `[1, 1, 2, 2, 3]`
- Player digits: `[1, 2, 2, 3, 3]`
- Expected result: 3 matches.
- Actual result: 3 matches.
- Status: Passed.

### Test 5: Additional Fixed-Array Test

- Winning digits: `[5, 5, 0, 8, 2]`
- Player digits: `[5, 1, 0, 2, 2]`
- Expected result: 3 matches.
- Actual result: 3 matches.
- Status: Passed.

The initial expected count was incorrectly calculated as 2. After checking each position, I corrected the expected count to 3. The program did not require a code correction.

### Test 6: Final Random-Generation Run

- Winning digits: `[1, 9, 0, 8, 6]`
- Player digits: `[1, 2, 3, 4, 5]`
- Expected result: 1 match.
- Actual result: 1 match.
- Status: Passed.

I checked that every winning digit was between 0 and 9 and manually counted the matching positions. Only the first position matched.

## Explanation Questions

### 1. How does the random expression keep every digit between 0 and 9?

The expression `rand() % 10` uses the remainder after dividing a random integer by 10. The possible remainders are 0 through 9.

### 2. Why does a matching digit in another position not count?

The program compares the same index in both arrays. A digit must be in the exact same position to count as a match.

### 3. Trace the count through the example arrays.

Winning digits: `[7, 4, 9, 1, 3]`

Player digits: `[4, 2, 9, 7, 3]`

The first two positions do not match. The third position matches, the fourth does not, and the fifth matches. The final count is 2.

### 4. Why do array loops stop before SIZE, and what did your fixed tests establish?

Array indexes begin at 0, so a five-element array uses indexes 0 through 4. The loop stops when `i` reaches SIZE because accessing index 5 would be outside the array. The fixed tests established that the program correctly counts matching positions, including repeated digits, and handles zero through five matches.

## Final Program Status

The temporary fixed winning arrays were restored to random generation using `rand() % 10`. The temporary test code was removed from the final source.

The final random-generation run was completed and manually checked.

**Run method:** OnlineGDB, C++17.
