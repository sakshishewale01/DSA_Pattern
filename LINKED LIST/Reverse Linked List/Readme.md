# LeetCode 206 – Reverse Linked List

**Problem Link:** [LeetCode 206 – Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/)

## Problem Statement

Given the head of a singly linked list, reverse the list and return the head of the reversed list.

Example:

```cpp
Input:  head = [1, 2, 3, 4, 5]
Output: [5, 4, 3, 2, 1]
```

## Approach 1: Iterative Approach (Three Pointers)

We use three pointers (`prev`, `curr`, and `next`) to reverse the direction of the Linked List connections.

Instead of changing node values, we change the `next` pointers of each node.

### Logic

1. Initialize `prev = nullptr` and `curr = head`.
2. Traverse the Linked List while `curr != nullptr`.
3. Store the next node using `next = curr->next` to avoid losing the remaining list.
4. Reverse the current node's connection using `curr->next = prev`.
5. Move `prev` forward using `prev = curr`.
6. Move `curr` forward using `curr = next`.
7. Repeat until `curr` becomes `nullptr`.
8. Return `prev`, which points to the new head of the reversed Linked List.

## C++ Solution (Iterative)

```cpp
class Solution {
public:
    ListNode* reverseList(ListNode* head) {

        ListNode* prev = nullptr;
        ListNode* curr = head;

        while(curr != nullptr) {

            ListNode* next = curr->next;

            curr->next = prev;

            prev = curr;

            curr = next;
        }

        return prev;
    }
};
```

## Approach 2: Recursive Approach

We use recursion to reach the last node first and then reverse the connections while returning from recursive calls.

### Logic

1. Check the base condition:
   - If the list is empty or contains only one node, return `head`.
2. Recursively reverse the remaining Linked List using `reverseList(head->next)`.
3. Reverse the connection using `head->next->next = head`.
4. Set `head->next = nullptr` to break the old connection and avoid a cycle.
5. Return `newHead`, which points to the new head of the reversed Linked List.

## C++ Solution (Recursive)

```cpp
class Solution {
public:
    ListNode* reverseList(ListNode* head) {

        if(head == nullptr || head->next == nullptr) {
            return head;
        }

        ListNode* newHead = reverseList(head->next);

        head->next->next = head;

        head->next = nullptr;

        return newHead;
    }
};
```

## Complexity Analysis

| Complexity | Iterative | Recursive |
|---|---|---|
| Time Complexity | O(n) | O(n) |
| Space Complexity | O(1) | O(n) |

**Explanation:**
- Time Complexity: Both approaches visit every node exactly once.
- Iterative Space Complexity: Only three pointers are used, requiring constant extra space.
- Recursive Space Complexity: Recursive function calls occupy the call stack, requiring O(n) extra space.

## Example

**Input:**
```cpp
head = [1, 2, 3, 4, 5]
```

**Output:**
```cpp
[5, 4, 3, 2, 1]
```

**Explanation:**

The direction of every node's `next` pointer is reversed.

Original Linked List:
```text
1 -> 2 -> 3 -> 4 -> 5 -> NULL
```

Reversed Linked List:
```text
5 -> 4 -> 3 -> 2 -> 1 -> NULL
```

## Concepts Learned

- Linked List Data Structure
- Singly Linked List
- Node and Pointer Concepts
- Pointer Manipulation
- `ListNode*`
- `nullptr`
- `curr->next`
- Iterative Approach
- Recursive Approach
- Reversing Node Connections

## Key Learnings

- A Linked List consists of nodes connected through pointers.
- `head` points to the first node of the Linked List.
- Three pointers (`prev`, `curr`, and `next`) are used in the iterative approach.
- Always save the next node before reversing the current connection.
- `curr->next = prev` reverses the direction of the connection.
- After completing the reversal, `prev` points to the new head.
- Iterative reversal takes O(1) extra space, while recursive reversal takes O(n) extra space.

**Pattern:** Linked List – Pointer Manipulation