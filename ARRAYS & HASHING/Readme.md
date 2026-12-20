# LeetCode 1 – Two Sum


**Problem:** [LeetCode – Two Sum](https://leetcode.com/problems/two-sum/)

## 1. Problem Statement

Given an integer array `nums` and an integer `target`, find two different elements whose sum equals the target and return their original indices.

**Example:**

```cpp
Input:  nums = [2, 7, 11, 15], target = 9
Output: [0, 1]
```

**Constraints:**
- Array size: 2 to 10⁴.
- Negative and positive numbers are allowed.
- Exactly one valid answer exists.
- The same element cannot be used twice.

---

## 2. Approaches

### Approach 1: Brute Force (Nested Loops)

**Logic:** Check every possible pair using two loops.

```cpp
class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        for(int i = 0; i < nums.size(); i++) {
            for(int j = i + 1; j < nums.size(); j++) {
                if(nums[i] + nums[j] == target)
                    return {i, j};
            }
        }
        return {};
    }
};
```

- Time: O(n²)
- Space: O(1)

### Approach 2: Sorting + Two Pointers

**Logic:** Store numbers with their original indices, sort them, and use two pointers to find the target sum.

```cpp
class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        vector<pair<int,int>> arr;

        for(int i = 0; i < nums.size(); i++)
            arr.push_back({nums[i], i});

        sort(arr.begin(), arr.end());

        int left = 0, right = arr.size() - 1;

        while(left < right) {
            long long sum = (long long)arr[left].first
                          + arr[right].first;

            if(sum == target)
                return {arr[left].second, arr[right].second};
            else if(sum < target)
                left++;
            else
                right--;
        }
        return {};
    }
};
```

- Time: O(n log n)
- Space: O(n)

### Approach 3: HashMap (Optimal)

**Logic:** Calculate the required number and check whether it already exists in the HashMap.

**Formula:**

```text
Required Number = Target - Current Number
```

```cpp
class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        unordered_map<long long, int> mp;

        for(int i = 0; i < nums.size(); i++) {
            long long need = (long long)target - nums[i];

            if(mp.find(need) != mp.end())
                return {mp[need], i};

            mp[nums[i]] = i;
        }
        return {};
    }
};
```

- Time: O(n) average
- Space: O(n)

**Important:** Check the HashMap before inserting the current element to avoid using the same index twice.

### Approach 4: Sorting + Binary Search

**Logic:** Sort number-index pairs and use `lower_bound()` to search for each element's required complement.

- Time: O(n log n)
- Space: O(n)

---

## 3. Complexity Comparison

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Brute Force | O(n²) | O(1) |
| Sorting + Two Pointers | O(n log n) | O(n) |
| HashMap | O(n) average | O(n) |
| Sorting + Binary Search | O(n log n) | O(n) |

**Best Approach:** HashMap – O(n) average time complexity.

---

## 4. Key Learnings

- Learned Brute Force using nested loops.
- Understood Sorting + Two Pointers.
- Learned HashMap (`unordered_map`) in C++.
- Understood key-value pairs and index mapping.
- Learned how to optimize O(n²) to O(n) average time.
- Practiced time and space complexity analysis.

### Pattern Recognition

Use HashMap when a problem requires:
- Finding complementary values.
- Checking whether an element already exists.
- Finding duplicates.
- Frequency counting.
- Searching previously visited elements.

### Important C++ Concepts

| Concept | Purpose |
|---|---|
| `unordered_map` | Key-value storage |
| `mp.find()` | Search for a key |
| `mp.end()` | Indicates key not found |
| `pair<int,int>` | Store value and original index |
| `sort()` | Sort elements |
| `lower_bound()` | Binary search |

---



 