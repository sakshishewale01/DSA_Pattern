# LeetCode 217 – Contains Duplicate

**LeetCode:** [217. Contains Duplicate](https://leetcode.com/problems/contains-duplicate/)
**Topic:** Array, Hashing, Unordered Set  

## Problem Statement

Given an integer array `nums`, return `true` if any element appears at least twice. Return `false` if all elements are distinct.

## Approach: Hash Set (`unordered_set`)

Use an `unordered_set` to keep track of elements that have already appeared.

1. Create an empty `unordered_set`.
2. Traverse the array using a loop.
3. For every element, check whether it already exists in the set using `find()`.
4. If the element exists, return `true` because a duplicate is found.
5. Otherwise, insert the current element into the set.
6. If the complete array is traversed without finding duplicates, return `false`.

### C++ Solution

```cpp
class Solution {
public:
    bool containsDuplicate(vector<int>& nums) {

        unordered_set<int> st;

        for(int i = 0; i < nums.size(); i++)
        {
            if(st.find(nums[i]) != st.end())
            {
                return true;
            }

            st.insert(nums[i]);
        }

        return false;
    }
};
```

## Example Dry Run

**Input:** `nums = [1, 2, 3, 1]`

| Current Element | Already Exists? | Set |
|---|---|---|
| 1 | No | {1} |
| 2 | No | {1, 2} |
| 3 | No | {1, 2, 3} |
| 1 | Yes | Return true |

**Output:** `true`

## Complexity Analysis

- **Time Complexity:** O(n) average — each element is searched and inserted into the unordered set in O(1) average time.
- **Space Complexity:** O(n) — the set can store up to n distinct elements.

## Key Concepts Learned

- Understanding `unordered_set` in C++.
- Using `find()` to check whether an element exists.
- Understanding `st.end()` as the not-found indicator.
- Using hashing to detect duplicates efficiently.
- Avoiding unnecessary nested loops.

## Important Syntax to Remember

```cpp
st.find(nums[i]) != st.end()
```

Checks whether the current element already exists in the set.

```cpp
st.insert(nums[i]);
```

Inserts the element into the set if it is not already present.

**Pattern:** Array + Hashing (Hash Set)