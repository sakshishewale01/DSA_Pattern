# LeetCode 33 – Search in Rotated Sorted Array

**Problem Link:** [LeetCode 33 – Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/)

## Problem Statement

Given an array of distinct integers that was originally sorted in ascending order but then rotated, search for a given target.

Return the index of the target if it exists, otherwise return `-1`.

The solution must run in **O(log n)** time complexity.

## Approach: Modified Binary Search

Instead of applying normal binary search, we identify which half of the rotated array is sorted.

At least one half of the array is always sorted.

### Logic

1. Initialize `low = 0` and `high = nums.size() - 1`.
2. Calculate the middle index using `mid = low + (high - low) / 2`.
3. If `nums[mid] == target`, return `mid`.
4. Check whether the left half is sorted using `nums[low] <= nums[mid]`.
5. If the left half is sorted:
   - Check whether the target lies between `nums[low]` and `nums[mid]`.
   - If yes, search the left half by updating `high = mid - 1`.
   - Otherwise, search the right half by updating `low = mid + 1`.
6. If the right half is sorted:
   - Check whether the target lies between `nums[mid]` and `nums[high]`.
   - If yes, search the right half by updating `low = mid + 1`.
   - Otherwise, search the left half by updating `high = mid - 1`.
7. If the target is not found, return `-1`.

## C++ Solution

```cpp
class Solution {
public:
    int search(vector<int>& nums, int target)
    {
        int low = 0;
        int high = nums.size() - 1;

        while(low <= high)
        {
            int mid = low + (high - low) / 2;

            if(nums[mid] == target)
                return mid;

            if(nums[low] <= nums[mid])
            {
                if(target >= nums[low] && target < nums[mid])
                    high = mid - 1;
                else
                    low = mid + 1;
            }
            else
            {
                if(target > nums[mid] && target <= nums[high])
                    low = mid + 1;
                else
                    high = mid - 1;
            }
        }

        return -1;
    }
};
```

## Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Time Complexity | O(log n) | Search space is divided approximately in half in every iteration. |
| Space Complexity | O(1) | Only a few variables are used. |

## Example

**Input:**
```cpp
nums = {4, 5, 6, 7, 0, 1, 2}
target = 0
```

**Output:**
```cpp
4
```

**Explanation:** The target `0` is present at index `4`.

## Concepts Learned

- Binary Search
- Modified Binary Search
- Rotated Sorted Array
- Two Pointers (`low`, `high`)
- Identifying sorted halves
- Search Space Reduction

## Key Learnings

- A rotated sorted array can still be searched in O(log n).
- At least one half of the array is always sorted.
- Identify the sorted half before deciding where to search.
- Boundary conditions (`<`, `<=`, `>`, `>=`) are very important in binary search.
- Always update `low` or `high` to avoid an infinite loop.

**Pattern:** Modified Binary Search