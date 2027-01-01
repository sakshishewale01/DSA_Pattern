# 238. Product of Array Except Self

**LeetCode:** [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/)

**Pattern:** Prefix Sum / Prefix and Suffix Product

**Difficulty:** Medium

## Problem

Given an integer array `nums`, return an array `answer` where each element contains the product of all elements of `nums` except the element at the corresponding index.

**Conditions:**
- Do not use the division operation.
- Solve the problem in O(n) time complexity.
- Optimize auxiliary space to O(1), excluding the output array.

## Example

**Input:**
```cpp
nums = [1, 2, 3, 4]
```

**Output:**
```cpp
[24, 12, 8, 6]
```

**Explanation:**

- answer[0] = 2 × 3 × 4 = 24
- answer[1] = 1 × 3 × 4 = 12
- answer[2] = 1 × 2 × 4 = 8
- answer[3] = 1 × 2 × 3 = 6

## Approach: Prefix and Suffix Product

Instead of calculating the product of all other elements separately for every index, we use two passes.

### Step 1: Initialize the answer array

```cpp
vector<int> ans(n, 1);
```

Create an output array initialized with 1.

### Step 2: Calculate Prefix Products

```cpp
int prefix = 1;

for(int i = 0; i < n; i++)
{
    ans[i] = prefix;
    prefix *= nums[i];
}
```

- Store the product of all elements to the left of the current index.
- Update the prefix by multiplying it with the current element.

### Step 3: Calculate Suffix Products

```cpp
int suffix = 1;

for(int i = n - 1; i >= 0; i--)
{
    ans[i] *= suffix;
    suffix *= nums[i];
}
```

- Multiply the existing prefix product with the suffix product.
- Updying it ate the suffix by multiplwith the current element.
- Traverse the array from right to left.

### Step 4: Return the Result

```cpp
return ans;
```

Each position now contains the product of all elements except itself.

## C++ Solution

```cpp
class Solution {
public:
    vector<int> productExceptSelf(vector<int>& nums) {

        int n = nums.size();

        vector<int> ans(n, 1);

        int prefix = 1;

        for(int i = 0; i < n; i++)
        {
            ans[i] = prefix;

            prefix *= nums[i];
        }

        int suffix = 1;

        for(int i = n - 1; i >= 0; i--)
        {
            ans[i] *= suffix;

            suffix *= nums[i];
        }

        return ans;
    }
};
```

## Dry Run

**Input:**
```cpp
nums = [1, 2, 3, 4]
```

**After prefix calculation:**

```cpp
ans = [1, 1, 2, 6]
```

**After suffix calculation:**

```cpp
ans = [24, 12, 8, 6]
```

**Final Output:**
```cpp
[24, 12, 8, 6]
```

## Complexity Analysis

- **Time Complexity:** O(n) – Two traversals of the array, one for prefix and one for suffix products.
- **Auxiliary Space Complexity:** O(1) – Only two variables (`prefix` and `suffix`) are used. The output array is excluded as allowed by the problem.

## Key Learnings

1. Prefix product stores the product of elements to the left.
2. Suffix product stores the product of elements to the right.
3. Combining both gives the product except the current element.
4. Division is not required.
5. The approach automatically handles arrays containing zeros and negative numbers.
6. Two traversals are sufficient to achieve O(n) time complexity.

## Remember This Pattern

**Prefix:** Left-side product.

**Suffix:** Right-side product.

**Answer:** Prefix × Suffix.

**Core Idea:** Calculate the left product in the first traversal and multiply it by the right product in the second traversal to obtain the product of all elements except the current element.