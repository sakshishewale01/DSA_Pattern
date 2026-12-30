# 322. Coin Change

**LeetCode:** [Coin Change](https://leetcode.com/problems/coin-change/)

**Pattern:** Dynamic Programming – Unbounded Knapsack

**Difficulty:** Medium

## Problem

Given an array `coins` representing different coin denominations and an integer `amount`, return the minimum number of coins required to make that amount.

- We have an unlimited supply of each coin.
- If the amount cannot be formed, return `-1`.
- If the amount is zero, return `0`.

## Example

**Input:**
```cpp
coins = [1, 2, 5]
amount = 11
```

**Output:**
```cpp
3
```

**Explanation:**

11 = 5 + 5 + 1

We need only 3 coins to make the amount 11.

## Approach: Dynamic Programming

We use Dynamic Programming because we need to find the minimum number of coins among different possible combinations.

### Step 1: DP Definition

`dp[i]` = Minimum number of coins required to make amount `i`.

### Step 2: Initialize DP Array

```cpp
vector<int> dp(amount + 1, amount + 1);

dp[0] = 0;
```

- Initialize every position with `amount + 1`, representing an impossible value.
- `dp[0] = 0` because zero coins are needed to make amount zero.

### Step 3: DP Transition

For every amount, check all available coin denominations.

```cpp
dp[i] = min(dp[i], dp[i - coin] + 1);
```

Two choices:

1. `dp[i]` – Previously calculated minimum number of coins.
2. `dp[i - coin] + 1` – Use the current coin and add one to the minimum coins required for the remaining amount.

Choose the minimum of both possibilities.

Only consider a coin when:

```cpp
if(i >= coin)
```

### Step 4: Check the Final Result

```cpp
if(dp[amount] == amount + 1)
    return -1;

return dp[amount];
```

If the target amount still has its initial impossible value, return `-1`. Otherwise, return the minimum number of coins.

## C++ Solution

```cpp
class Solution {
public:
    int coinChange(vector<int>& coins, int amount) {

        vector<int> dp(amount + 1, amount + 1);

        dp[0] = 0;

        for(int i = 1; i <= amount; i++)
        {
            for(int coin : coins)
            {
                if(i >= coin)
                {
                    dp[i] = min(dp[i], dp[i - coin] + 1);
                }
            }
        }

        if(dp[amount] == amount + 1)
            return -1;

        return dp[amount];
    }
};
```

## Dry Run

**Input:**
```cpp
coins = [1, 2, 5]
amount = 5
```

Initial DP:

```cpp
dp = [0, 6, 6, 6, 6, 6]
```

Final DP array:

```cpp
dp = [0, 1, 1, 2, 2, 1]
```

| Amount | Minimum coins | Combination |
|---|---:|---|
| 0 | 0 | No coins |
| 1 | 1 | 1 |
| 2 | 1 | 2 |
| 3 | 2 | 2 + 1 |
| 4 | 2 | 2 + 2 |
| 5 | 1 | 5 |

**Output: 1**

## Complexity Analysis

- **Time Complexity:** `O(amount × n)` – For every amount, we check all available coin denominations.
- **Space Complexity:** `O(amount)` – We maintain a DP array of size `amount + 1`.

Here, `n` represents the number of coin denominations.

## Key Learnings

1. Coin Change follows the Dynamic Programming and Unbounded Knapsack pattern.
2. We can use the same coin multiple times because the supply is unlimited.
3. `dp[i]` stores the minimum coins required to make amount `i`.
4. We use `min()` because we want the fewest number of coins.
5. We use `dp[i - coin] + 1` to calculate the answer after selecting a coin.
6. Initializing with `amount + 1` helps identify impossible amounts.

## Remember This Formula

```cpp
dp[i] = min(dp[i], dp[i - coin] + 1);
```

**Core Idea:** For every amount, try every available coin, calculate the minimum coins required, and store the smallest possible answer.