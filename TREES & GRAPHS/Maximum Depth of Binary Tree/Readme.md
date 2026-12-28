# LeetCode 104 – Maximum Depth of Binary Tree

**Problem:** [Maximum Depth of Binary Tree – LeetCode 104](https://leetcode.com/problems/maximum-depth-of-binary-tree/)


**Topics:** Binary Tree, DFS, Recursion

## Approach: Recursive DFS

1. Check whether the current node is `NULL`. If yes, return `0`.
2. Recursively calculate the maximum depth of the left subtree.
3. Recursively calculate the maximum depth of the right subtree.
4. Return `1 + max(leftDepth, rightDepth)`.

## C++ Solution

```cpp
class Solution {
public:
    int maxDepth(TreeNode* root) {

        if(root == NULL)
        {
            return 0;
        }

        int leftDepth = maxDepth(root->left);
        int rightDepth = maxDepth(root->right);

        return 1 + max(leftDepth, rightDepth);
    }
};
```

## Complexity Analysis

- **Time Complexity:** O(N) – Each node is visited exactly once.
- **Space Complexity:** O(H) – Recursive call stack, where H is the height of the tree. Worst case O(N).
