# LeetCode 704 – Binary Search

**Problem Link:** [LeetCode 704 – Binary Search](https://leetcode.com/problems/binary-search/)

## Problem Statement

Given a sorted array of integers `nums` and an integer `target`, find the index of the target.

- If the target exists, return its index.
- Otherwise, return `-1`.

The algorithm must have O(log n) time complexity.

## Approach: Binary Search

Used the Binary Search technique to find the target by repeatedly dividing the sorted array into half.

### Logic

1. Initialize `low = 0` and `high = nums.size() - 1`.
2. Use a `while(low <= high)` loop to continue searching.
3. Calculate the middle index using `mid = low + (high - low) / 2`.
4. If `nums[mid] == target`, return `mid`.
5. If `nums[mid] < target`, search the right half by updating `low = mid + 1`.
6. If `nums[mid] > target`, search the left half by updating `high = mid - 1`.
7. If the target is not found, return `-1`.

## C++ Solution

```cpp
class Solution {
public:
    int search(vector<int>& nums, int target) {

        int low = 0;
        int high = nums.size() - 1;

        while(low <= high) {

            int mid = low + (high - low) / 2;

            if(nums[mid] == target) {
                return mid;
            }

            else if(nums[mid] < target) {
                low = mid + 1;
            }

            else {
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
| Time | O(log n) | The search space is divided into half in every iteration. |
| Space | O(1) | Uses only `low`, `high`, and `mid` variables. |

## Example

**Input:**
```cpp
nums = {-1, 0, 3, 5, 9, 12};
target = 9;
```

**Output:**
```cpp
4
```

**Explanation:** The target `9` exists at index `4` in the sorted array.

## Concepts Learned

- Binary Search
- Sorted Arrays
- Two Search Boundaries (`low` and `high`)
- Middle Index Calculation (`mid`)
- `while` loop
- `nums.size()` – Get the array size.
- `low = mid + 1` – Search the right half.
- `high = mid - 1` – Search the left half.

## Key Learnings

- Binary Search works on sorted arrays.
- Instead of checking every element, it eliminates half of the search space in each iteration.
- `low` represents the starting index, and `high` represents the ending index.
- `mid` calculates the middle index of the current search space.
- `low <= high` ensures that the remaining search space is checked.
- Return `mid` when the target is found.
- Return `-1` when the target does not exist.

**Pattern:** Binary Search