# LeetCode 70 – Climbing Stairs

**LeetCode:** [70. Climbing Stairs](https://leetcode.com/problems/climbing-stairs/)

**Pattern:** Dynamic Programming (1D DP) – Fibonacci Pattern


---

## 1. Problem Understanding

We are given a staircase with `n` steps.

We can climb either:
- 1 step at a time.
- 2 steps at a time.

We need to find the total number of distinct ways to reach the top.

**Example:**

Input: `n = 3`

Possible ways:

1. `1 + 1 + 1`
2. `1 + 2`
3. `2 + 1`

Output: `3`

**Important:** The order of steps matters. `1 + 2` and `2 + 1` are different ways.

---

## 2. Approach: Dynamic Programming (Fibonacci Pattern)

### Main Logic

To reach step `n`, there are only two possibilities:

**Case 1:** We reach step `n` from step `n-1` by taking 1 step.

**Case 2:** We reach step `n` from step `n-2` by taking 2 steps.

Therefore, the total number of ways is:

`ways(n) = ways(n-1) + ways(n-2)`

This is the Fibonacci pattern because every answer is the sum of the previous two answers.

### Base Cases

- `ways(1) = 1` → Only one way: `1`
- `ways(2) = 2` → Two ways: `1+1` or `2`

### Formula

`dp[i] = dp[i-1] + dp[i-2]`

---

## 3. C++ Solution (Space Optimized)

```cpp
class Solution {
public:
    int climbStairs(int n) {

        if(n <= 2)
        {
            return n;
        }

        int prev2 = 1;
        int prev1 = 2;

        for(int i = 3; i <= n; i++)
        {
            int curr = prev1 + prev2;

            prev2 = prev1;
            prev1 = curr;
        }

        return prev1;
    }
};
```

---

## 4. Code Explanation

| Code | Explanation |
|---|---|
| `if(n <= 2)` | Handles the two base cases directly. |
| `prev2 = 1` | Number of ways to reach step 1. |
| `prev1 = 2` | Number of ways to reach step 2. |
| `for(int i = 3; i <= n; i++)` | Starts calculating from step 3. |
| `curr = prev1 + prev2` | Adds the previous two answers. |
| `prev2 = prev1` | Moves the previous answer one position back. |
| `prev1 = curr` | Stores the newly calculated answer. |
| `return prev1` | Returns the final number of ways. |

### Why do we update the variables?

We only need the previous two answers to calculate the next answer.

Example:

| Step | prev2 | prev1 | curr |
|---|---:|---:|---:|
| Initial | 1 | 2 | - |
| 3 | 1 | 2 | 3 |
| 4 | 2 | 3 | 5 |
| 5 | 3 | 5 | 8 |

After each iteration, we shift the values forward.

---

## 5. Dry Run

Input: `n = 5`

Initial values:

`prev2 = 1`, `prev1 = 2`

**Iteration 1: i = 3**

`curr = 1 + 2 = 3`

Update:
- `prev2 = 2`
- `prev1 = 3`

**Iteration 2: i = 4**

`curr = 2 + 3 = 5`

Update:
- `prev2 = 3`
- `prev1 = 5`

**Iteration 3: i = 5**

`curr = 3 + 5 = 8`

Update:
- `prev2 = 5`
- `prev1 = 8`

Final Output: `8`

---

## 6. Complexity Analysis

- **Time Complexity: O(n)** – We calculate the answer for each step from 3 to n.
- **Space Complexity: O(1)** – We only use three variables (`prev1`, `prev2`, `curr`). No additional array is required.

---

## 7. Important Concepts Learned

- Dynamic Programming (DP): Solving a larger problem using previously calculated smaller problems.
- Fibonacci Pattern: Current answer = Previous answer + Previous-previous answer.
- Base Cases: Starting values required to build the solution.
- Space Optimization: Using two previous variables instead of storing an entire DP array.

---

