# Lab 10 AI Reflection

## Tools

I used ChatGPT to help understand the lab instructions, review the program structure, and work through the testing process. I used OnlineGDB to compile and run my C++ program.

## One Decision

One important decision was using `rand() % 10` to generate the winning digits. I also used three separate loops to generate the winning digits, collect the player's digits, and compare the two arrays. I kept the comparison based on corresponding positions because the assignment requires exact positional matches.

## Specific Check

I tested the program using fixed winning arrays and different player inputs. For example, with winning digits `[7, 4, 9, 1, 3]` and player digits `[4, 2, 9, 7, 3]`, the program returned 2 matches. I also tested repeated digits and verified that the program returned 3 matches for `[1, 1, 2, 2, 3]` compared with `[1, 2, 2, 3, 3]`. Finally, I restored random generation and verified a run that returned 1 match.

## Learning

I can now create integer arrays, use loops to process their elements, generate random numbers, and compare values at corresponding positions. I still need more practice tracing nested conditions and understanding how array indexes work.

