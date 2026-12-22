# LeetCode 3 – Longest Substring Without Repeating Characters

**Problem Link:** [LeetCode 3 – Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/)

## Problem Statement

Given a string `s`, find the length of the longest substring without repeating characters.

## Approach: Sliding Window + Two Pointers + Hashing

Used the Sliding Window technique with an `unordered_set` to maintain unique characters in the current window.

### Logic

1. Initialize `left = 0` and `count = 0`.
2. Create an `unordered_set<char>` to store unique characters.
3. Use the `right` pointer to traverse the string.
4. If the current character already exists in the set, remove characters from the left until the duplicate is removed.
5. Insert the current character into the set.
6. Calculate the current window length using `right - left + 1`.
7. Update the maximum length.
8. Return the maximum length.

## C++ Solution

```cpp
class Solution {
public:
    int lengthOfLongestSubstring(string s) {

        int count = 0;
        int left = 0;

        unordered_set<char> st;

        for(int right = 0; right < s.length(); right++)
        {
            while(st.find(s[right]) != st.end())
            {
                st.erase(s[left]);
                left++;
            }

            st.insert(s[right]);

            count = max(count, right - left + 1);
        }

        return count;
    }
};
```

## Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Time | O(n) average | Each character is inserted and removed at most once. |
| Space | O(min(n, charset)) | Stores unique characters in the current window. |

## Example

**Input:**
```cpp
s = "abcabcbb";
```

**Output:**
```cpp
3
```

**Explanation:** The longest substring without repeating characters is `"abc"`, with a length of 3.

## Concepts Learned

- Sliding Window
- Two Pointers
- `unordered_set`
- `find()` – Search for an element.
- `insert()` – Insert an element.
- `erase()` – Remove an element.
- `while` loop for handling duplicates.
- `max()` – Maintain maximum window length.

## Key Learnings

- A substring must contain continuous characters.
- An `unordered_set` stores only unique elements.
- The `left` pointer moves when a duplicate is found.
- The `right` pointer expands the window.
- `right - left + 1` calculates the current window length.


**Pattern:** Sliding Window + Two Pointers + Hashing