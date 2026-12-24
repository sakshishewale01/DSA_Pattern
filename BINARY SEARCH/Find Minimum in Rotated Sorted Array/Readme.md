# LeetCode 153 – Find Minimum in Rotated Sorted Array

**Problem Link:** [LeetCode 153 – Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/)

## Problem Statement

Given an array of distinct integers that was originally sorted in ascending order but then rotated between 1 and `n` times, find and return the minimum element.

The solution must run in **O(log n)** time complexity.

## Approach: Modified Binary Search

Instead of checking every element, we use Binary Search to eliminate half of the search space in every iteration.

We compare the middle element with the last element to determine which half contains the minimum.

### Logic

1. Initialize `low = 0` and `high = nums.size() - 1`.
2. Calculate the middle index using `mid = low + (high - low) / 2`.
3. Run the loop while `low < high`.
4. Compare `nums[mid]` with `nums[high]`.
5. If `nums[mid] > nums[high]`:
   - The minimum element lies in the right half.
   - Update `low = mid + 1`.
6. Otherwise:
   - The minimum element lies at `mid` or in the left half.
   - Update `high = mid`.
7. Continue until `low == high`.
8. Return `nums[low]` as the minimum element.

## C++ Solution

```cpp
class Solution {
public:
    int findMin(vector<int>& nums) {

        int low = 0;
        int high = nums.size() - 1;

        while(low < high) {

            int mid = low + (high - low) / 2;

            if(nums[mid] > nums[high]) {
                low = mid + 1;
            }
            else {
                high = mid;
            }
        }

        return nums[low];
    }
};
```

## Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Time Complexity | O(log n) | Search space is divided approximately in half in every iteration. |
| Space Complexity | O(1) | Only three variables (`low`, `high`, and `mid`) are used. |

## Example

**Input:**
```cpp
nums = {4, 5, 6, 7, 0, 1, 2}
```

**Output:**
```cpp
0
```

**Explanation:** The minimum element in the rotated sorted array is `0`, present at index `4`.

## Concepts Learned

- Binary Search
- Modified Binary Search
- Rotated Sorted Array
- Two Pointers (`low`, `high`)
- Finding the Minimum Element
- Search Space Reduction
- Binary Search Boundary Conditions

## Key Learnings

- A rotated sorted array can be searched efficiently using Binary Search.
- Compare `nums[mid]` with `nums[high]` to identify the half containing the minimum.
- If `nums[mid] > nums[high]`, search the right half.
- Otherwise, the minimum lies at `mid` or in the left half.
- Use `high = mid` instead of `high = mid - 1` because `mid` itself could be the minimum.
- Use `while(low < high)` because the search stops when both pointers meet.

**Pattern:** Modified Binary Search