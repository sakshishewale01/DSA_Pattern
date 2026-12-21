# LeetCode 125 – Valid Palindrome

**Problem:** [LeetCode – Valid Palindrome](https://leetcode.com/problems/valid-palindrome/)

## 1. Problem Statement

Given a string `s`, determine whether it is a palindrome after:
- Converting uppercase letters into lowercase.
- Removing all non-alphanumeric characters (spaces and special characters).

Return `true` if it is a palindrome; otherwise, return `false`.

**Example:**

```cpp
Input:  s = "A man, a plan, a canal: Panama"
Output: true
```

**Explanation:**

After removing spaces and special characters and converting to lowercase:

```text
amanaplanacanalpanama
```

The string reads the same forward and backward.

---

## 2. Approach: Two Pointers (Optimal)

**Logic:**

Use two pointers to compare characters from opposite ends of the string.

1. Initialize `left` at index `0` and `right` at the last index.
2. Skip non-alphanumeric characters using `isalnum()`.
3. Convert both characters to lowercase using `tolower()`.
4. If both characters are different, return `false`.
5. If they match, move `left` forward and `right` backward.
6. If all comparisons match, return `true`.

### C++ Code

```cpp
class Solution {
public:
    bool isPalindrome(string s) {
        int left = 0;
        int right = s.length() - 1;

        while(left < right) {

            if(!isalnum(s[left])) {
                left++;
                continue;
            }

            if(!isalnum(s[right])) {
                right--;
                continue;
            }

            char a = tolower(s[left]);
            char b = tolower(s[right]);

            if(a != b)
                return false;

            left++;
            right--;
        }

        return true;
    }
};
```

### Complexity Analysis

- **Time Complexity:** O(n) – Each pointer traverses the string at most once.
- **Space Complexity:** O(1) – No additional string or data structure is created.

---

## 3. Key Learnings

- Learned the Two Pointers technique.
- Understood left and right pointer initialization.
- Practiced traversing strings from both ends.
- Learned to skip special characters using `isalnum()`.
- Learned character conversion using `tolower()`.
- Understood early termination using `return false`.
- Practiced optimizing auxiliary space to O(1).

### Pattern Recognition

Use Two Pointers when a problem involves:
- Checking palindromes.
- Comparing elements from opposite ends.
- Reversing arrays or strings.
- Finding pairs in sorted arrays.
- Processing elements from both directions.

### Important C++ Concepts

| Concept | Purpose |
|---|---|
| `string` | Stores characters |
| `s.length()` | Returns string length |
| `s[index]` | Accesses a character |
| `isalnum()` | Checks letters and digits |
| `tolower()` | Converts uppercase to lowercase |
| `continue` | Skips current loop iteration |
| `left++` | Moves left pointer forward |
| `right--` | Moves right pointer backward |

---



**Key Takeaway:** The Two Pointers technique efficiently checks palindromes by comparing characters from both ends without using extra space.