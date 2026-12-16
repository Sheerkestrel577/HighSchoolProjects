# Complex Escape

*Author: Siddharth Das*

**Source:** Tesla STEM High School Competitive Coding Club (November 2026)

## Problem

Bessie is running from the law! During her escape, she has managed to get herself stuck in the complex plane.

Bessie sits at the number $0$ in the complex plane. In only a few moments, the police will also enter the plane at the number $0$. Bessie wants to get as far from the police as possible. To do this, she has $N$ possible moves she could make. Each move adds the complex number $a + bi$ to Bessie's position. She can perform each move a maximum of 1 time, and can choose to not perform a move. Help Bessie determine how far away from the police she can get.

## Input

The first line contains a single integer $N$, the number of possible moves.

The next $N$ lines contain two integers $a_i$ and $b_i$, corresponding to the move $a_i + b_i i$.

**Constraints**

- $1 \le N \le 10^5$
- $-1000 \le a_i, b_i \le 1000$

## Output

Output the maximum distance Bessie can run. Since this number may not be an integer, output the maximum distance squared. It can be shown that this is always an integer.
