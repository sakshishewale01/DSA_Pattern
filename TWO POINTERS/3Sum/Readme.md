# LeetCode 15 – 3Sum

**Problem:** [LeetCode – 3 Sum](https://leetcode.com/problems/3sum/)

## Problem
Given an integer array `nums`, find all unique triplets `[nums[i], nums[j], nums[k]]` such that:

`nums[i] + nums[j] + nums[k] == 0`

Duplicate triplets are not allowed.

## Approach: Sorting + Two Pointers

1. Sort the array.
2. Use a `for` loop to fix the first element.
3. Initialize two pointers:
   - `left = i + 1`
   - `right = nums.size() - 1`
4. Calculate the sum of the three elements.
5. If sum is less than zero, move `left` forward.
6. If sum is greater than zero, move `right` backward.
7. If sum is zero, store the triplet and move both pointers.
8. Skip duplicate values to avoid repeated triplets.

## C++ Code

```cpp
class Solution {
public:
    vector<vector<int>> threeSum(vector<int>& nums) {
        sort(nums.begin(), nums.end());

        vector<vector<int>> ans;

        for (int i = 0; i < nums.size() - 2; i++) {
            if (i > 0 && nums[i] == nums[i - 1])
                continue;

            int left = i + 1;
            int right = nums.size() - 1;

            while (left < right) {
                int sum = nums[i] + nums[left] + nums[right];

                if (sum < 0) {
                    left++;
                }
                else if (sum > 0) {
                    right--;
                }
                else {
                    ans.push_back({nums[i], nums[left], nums[right]});

                    left++;
                    right--;

                    while (left < right && nums[left] == nums[left - 1])
                        left++;

                    while (left < right && nums[right] == nums[right + 1])
                        right--;
                }
            }
        }

        return ans;
    }
};
```

## Complexity Analysis

- **Time Complexity:** O(n²)
- **Auxiliary Space Complexity:** O(1), excluding sorting and output storage.

## Key Learnings

- Sorting an array before applying Two Pointers.
- Combining an outer loop with two pointers.
- Finding triplets with a target sum.
- Handling duplicate elements.
- Using `vector<vector<int>>` to store multiple triplets.

## Pattern Recognition

**Sorting + Two Pointers**

Useful for problems involving pairs or triplets with a target sum.