# LeetCode 20 – Valid Parentheses

**Problem Link:** [LeetCode 20 – Valid Parentheses](https://leetcode.com/problems/valid-parentheses/)

## Problem Statement

Given a string containing only parentheses `()`, curly brackets `{}`, and square brackets `[]`, determine whether the input string is valid.

A string is valid if:
1. Every opening bracket is closed by the same type of bracket.
2. Brackets are closed in the correct order.
3. Every closing bracket has a corresponding opening bracket.

Return `true` if the string is valid, otherwise return `false`.

## Approach: Stack (LIFO)

We use a Stack to keep track of opening brackets and match them with their corresponding closing brackets.

Stack follows the **LIFO (Last In, First Out)** principle, meaning the last inserted element is removed first.

### Logic

1. Create a character stack using `stack<char> st`.
2. Traverse the string character by character.
3. If the current character is an opening bracket (`(`, `{`, `[`):
   - Insert it into the stack using `st.push(s[i])`.
4. If the current character is a closing bracket:
   - Check whether the stack is empty. If yes, return `false`.
   - Check whether the top element matches the current closing bracket.
   - If the brackets do not match, return `false`.
   - If they match, remove the top element using `st.pop()`.
5. After traversing the complete string, check whether the stack is empty.
6. If the stack is empty, return `true`; otherwise, return `false`.

## C++ Solution

```cpp
class Solution {
public:
    bool isValid(string s) {

        stack<char> st;

        for(int i = 0; i < s.length(); i++) {

            if(s[i] == '(' || s[i] == '{' || s[i] == '[') {
                st.push(s[i]);
            }

            else {

                if(st.empty()) {
                    return false;
                }

                if((s[i] == ')' && st.top() != '(') ||
                   (s[i] == '}' && st.top() != '{') ||
                   (s[i] == ']' && st.top() != '[')) {

                    return false;
                }

                st.pop();
            }
        }

        return st.empty();
    }
};
```

## Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Time Complexity | O(n) | Every character is traversed exactly once. |
| Space Complexity | O(n) | In the worst case, all characters can be opening brackets stored in the stack. |

## Example

**Input:**
```cpp
s = "([])"
```

**Output:**
```cpp
true
```

**Explanation:**

- `(` → Push into stack.
- `[` → Push into stack.
- `]` → Matches `[` → Pop.
- `)` → Matches `(` → Pop.
- Stack becomes empty, so return `true`.

## Concepts Learned

- Stack Data Structure
- LIFO (Last In, First Out)
- `stack<char>`
- `push()`
- `pop()`
- `top()`
- `empty()`
- Matching Parentheses
- String Traversal

## Key Learnings

- Stack is useful for problems involving nested structures and matching brackets.
- LIFO ensures that the most recently opened bracket is checked first.
- Always check `st.empty()` before accessing `st.top()`.
- Use `st.pop()` only after confirming that the brackets match.
- At the end, an empty stack indicates that all opening brackets have been closed.
- A single traversal is sufficient to solve this problem efficiently.

**Pattern:** Stack (LIFO)