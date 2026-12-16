# Cow Food

*Author: Siddharth Das*

**Source:** Tesla STEM High School Coding Club (September 2026)

## Problem

Farmer John has $N$ cows, each of which can only eat one of $M$ types of food, due to their delicate gastrointestinal constitution. If a cow eats the wrong type of food, she will get sick and not be able to produce any milk that day! An equal number of cows are able to eat each type of food.

This morning, Farmer John will line up $N$ labelled bowls of food for his cows to eat. Since a cow will eat an adjacent cow's food as well if it can, starving her neighbor, two consecutive bowls cannot have the same type of food in them. Bessie and Elsie, both of whom eat food type 1, are the leaders of the cows and must eat from the first and last bowls of the row, respectively.

However, Farmer Nhoj is looking to sabotage Farmer John! His new invention - the Reflectinator - takes a subarray of the bowls, and reflects it. The labels will not be swapped, meaning that a cow can come up to the wrong bowl of food, eat it, and get sick! However, Farmer Nhoj's invention is not perfect, and it has some limitations. Specifically, the chosen subarray must start with food type 1, end with food type 1, and only contain those two bowls containing food type 1.

Help Farmer John line up his bowls of food so that none of his cows can get sick, no matter how many times Farmer Nhoj reflects them.

## Input

The first line will contain a single integer $T$, the number of test cases.

Each test case will have two integers $N$ and $M$, the number of cows and food types Farmer John owns, respectively.

**Constraints**

- $2 < N \le 5 \cdot 10^5$
- $M \le 5 \cdot 10^5$
- $N \bmod M = 0$
- The sum of $N$ across all test cases will not exceed $5 \cdot 10^5$.

## Output

Output the lexicographically smallest arrangement of food types, or `impossible` if such a construction is not possible.

*Gold variant:* output any valid ordering of the bowls instead.

## Sample

**Input**

```
2
9 3
8 2
```

**Output**

```
1 2 1 3 2 3 2 3 1
impossible
```
