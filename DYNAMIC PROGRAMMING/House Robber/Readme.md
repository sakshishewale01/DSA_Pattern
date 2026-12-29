# 198. House Robber

**LeetCode:** [House Robber](https://leetcode.com/problems/house-robber/)

**Pattern:** Dynamic Programming (1D DP – Take or Skip)


## Problem

Given an array `nums`, where `nums[i]` represents the money available in the ith house, find the maximum amount of money that can be robbed.

**Condition:** We cannot rob two adjacent houses because doing so will trigger the security system.

## Example

**Input:**
```cpp
nums = [2, 7, 9, 3, 1]
```

**Output:**
```cpp
12
```

**Explanation:**

Rob:
- House 1 = 2
- House 3 = 9
- House 5 = 1

Total = 2 + 9 + 1 = **12**

## Approach: Dynamic Programming

At every house, we have two choices:

1. **Rob the current house (Take):**
   - Collect the money from the current house.
   - Skip the previous house because adjacent houses cannot be robbed.
   - Add the maximum money collected up to two houses before.

2. **Skip the current house (Not Take):**
   - Do not collect money from the current house.
   - Keep the maximum money collected up to the previous house.

Choose whichever option gives the maximum money.

### DP Definition

`dp[i]` = Maximum money that can be robbed from house 0 to house i.

### Base Cases

```cpp
dp[0] = nums[0];

dp[1] = max(nums[0], nums[1]);
```

- `dp[0]`: Only one house is available, so rob it.
- `dp[1]`: Choose the house containing more money because both cannot be robbed.

### DP Transition Formula

```cpp
dp[i] = max(nums[i] + dp[i - 2], dp[i - 1]);
```

Where:

- `nums[i] + dp[i - 2]` → Rob the current house.
- `dp[i - 1]` → Skip the current house.
- `max()` → Choose the better option.

## C++ Solution

```cpp
class Solution {
public:
    int rob(vector<int>& nums) {

        int n = nums.size();

        if(n == 1)
            return nums[0];

        vector<int> dp(n, 0);

        dp[0] = nums[0];

        dp[1] = max(nums[0], nums[1]);

        for(int i = 2; i < n; i++)
        {
            int rob = nums[i] + dp[i - 2];

            int skip = dp[i - 1];

            dp[i] = max(rob, skip);
        }

        return dp[n - 1];
    }
};
```

## Dry Run

**Input:**
```cpp
nums = [2, 7, 9, 3, 1]
```

| Index (i) | nums[i] | Rob | Skip | dp[i] |
|---|---:|---:|---:|---:|
| 0 | 2 | — | — | 2 |
| 1 | 7 | — | — | 7 |
| 2 | 9 | 11 | 7 | 11 |
| 3 | 3 | 10 | 11 | 11 |
| 4 | 1 | 12 | 11 | 12 |

Final DP array:

```cpp
dp = [2, 7, 11, 11, 12]
```

**Answer: 12**

## Complexity Analysis

- **Time Complexity:** `O(n)` – We visit every house exactly once.
- **Space Complexity:** `O(n)` – We use a DP array of size n to store previous results.

## Key Learnings

1. This problem follows the **Take or Skip** DP pattern.
2. At every index, compare two choices: rob or skip.
3. If we rob the current house, we must skip the previous house.
4. If we skip the current house, we retain the previous maximum.
5. DP helps us reuse previously calculated results instead of recalculating them.

### Remember This Formula

```cpp
dp[i] = max(nums[i] + dp[i - 2], dp[i - 1]);
```

**Core Idea:** At every house, either take its money and skip the previous house, or skip it and retain the previous maximum. Always choose the option that gives the maximum profit.