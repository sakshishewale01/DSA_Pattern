# LeetCode 121 – Best Time to Buy and Sell Stock

**Problem:** [LeetCode Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)

## Problem
Given an array `prices`, find the maximum profit by buying a stock on one day and selling it on a different future day.

If no profit is possible, return `0`.

## Approach: Greedy + Single Pass

1. Initialize `minPrice` with the first day's stock price.
2. Initialize `maxProfit = 0`.
3. Traverse the array from index `1`.
4. Calculate the current profit: `prices[i] - minPrice`.
5. Update the maximum profit.
6. Update the minimum buying price.
7. Return `maxProfit`.

## C++ Code

```cpp
class Solution {
public:
    int maxProfit(vector<int>& prices) {

        int minPrice = prices[0];
        int maxProfit = 0;

        for(int i = 1; i < prices.size(); i++) {

            int profit = prices[i] - minPrice;

            maxProfit = max(maxProfit, profit);

            minPrice = min(minPrice, prices[i]);
        }

        return maxProfit;
    }
};
```

## Example

**Input:**
```cpp
prices = {7, 1, 5, 3, 6, 4};
```

**Output:**
```cpp
5
```

**Explanation:** Buy at price `1` and sell at price `6`.

Maximum Profit = `6 - 1 = 5`.

## Complexity Analysis

- **Time Complexity:** O(n) – Single traversal of the array.
- **Auxiliary Space Complexity:** O(1) – Uses only a constant number of variables.

## Key Learnings

- Understanding the Greedy approach.
- Finding minimum and maximum values in a single traversal.
- Updating the maximum profit efficiently.
- Maintaining the correct buying-before-selling order.
- Avoiding unnecessary nested loops.

## Pattern Recognition

**Greedy + Single Pass**

Useful for problems involving optimal decisions based on the minimum or maximum value encountered so far.