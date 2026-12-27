# LeetCode 215 – Kth Largest Element in an Array

**LeetCode:** [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/)

**Difficulty:** Medium

**Pattern:** Heap / Priority Queue, Quickselect

## Problem Statement

Given an integer array `nums` and an integer `k`, return the kth largest element in the sorted order.

The kth largest element is not necessarily the kth distinct element. Duplicates are counted.

## Example

**Input:**
```cpp
nums = [3,2,1,5,6,4], k = 2
```

**Output:**
```cpp
5
```

**Explanation:**

Descending order: `[6,5,4,3,2,1]`

The second largest element is `5`.

## Approach 1: Min Heap (Priority Queue)

### Logic

1. Create a Min Heap using `priority_queue`.
2. Traverse every element in the array.
3. Insert each element into the Min Heap.
4. If the heap size becomes greater than `k`, remove the smallest element.
5. After processing all elements, the heap contains the K largest elements.
6. Return `pq.top()`, which is the Kth largest element.

### C++ Solution

```cpp
class Solution {
public:
    int findKthLargest(vector<int>& nums, int k) {

        priority_queue<int, vector<int>, greater<int>> pq;

        for(int i = 0; i < nums.size(); i++) {

            pq.push(nums[i]);

            if(pq.size() > k) {
                pq.pop();
            }
        }

        return pq.top();
    }
};
```

### Complexity Analysis

- **Time Complexity:** O(n log k)
- **Space Complexity:** O(k)


## Concepts Learned

- Min Heap and Max Heap
- C++ STL Priority Queue
- `push()`, `pop()`, `top()` and `size()`
- Maintaining K largest elements
- Quickselect algorithm
- Pivot and Partitioning
- Kth element and index conversion
- Time and Space Complexity

## Key Learnings

- A Min Heap keeps the smallest element at the top.
- Maintaining only K elements helps find the Kth largest without sorting the complete array.
- `pq.top()` gives the Kth largest element when the heap contains the K largest elements.


**Important Pattern:** Heap / Priority Queue (Top K Elements).