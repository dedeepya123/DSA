# Check if a Binary Tree is Balanced

## 1. Problem

A binary tree is height-balanced if, for every node, the absolute difference between the heights of its left and right subtrees is at most 1.

\[
|height(left)-height(right)| \leq 1
\]

We need to check whether the entire tree is balanced.

## 2. Thought Process

### Step 1: Which traversal?

At every node, we need the heights of its left and right subtrees before checking whether the current node is balanced.

Therefore, we need to process the children first and then the current node.

This is **Postorder Traversal**:

```text
Left → Right → Root
```

### Step 2: What information should the recursive function return?

We need two pieces of information from each subtree:

1. Whether the subtree is balanced.
2. The height of the subtree.

So, our recursive function returns a tuple:

```python
(is_balanced, height)
```

**Why do we need both?**

Suppose a child subtree is unbalanced.

Its parent still needs the child's height to calculate its own height.

If we return only the balance status, the parent loses the height information.

Therefore, we propagate both values upward.

## 3. Base Case

An empty subtree is balanced and has height zero.

```python
if node is None:
    return True, 0
```

This also handles an empty tree and leaf nodes naturally.

## 4. Recursive Logic

At every node:

1. Recursively calculate the left subtree's balance status and height.
2. Recursively calculate the right subtree's balance status and height.
3. Calculate the current node's height.
4. Check whether both child subtrees are balanced.
5. Check whether the difference between their heights is at most one.

The current node is balanced only if all three conditions hold:

```python
left_balanced
and right_balanced
and abs(lh - rh) <= 1
```

### Important Learning

Checking only the height difference at the current node is insufficient.

A node can have balanced left and right subtree heights, but one of those subtrees may already be unbalanced internally.

Balance must be valid throughout the entire subtree, not just at its root.

## 5. Implementation

```python
def isBalanced(root):

    def dfs(node):
        if node is None:
            return True, 0

        left_balanced, lh = dfs(node.left)
        right_balanced, rh = dfs(node.right)

        curr_height = max(lh, rh) + 1

        is_curr_balanced = (
            left_balanced
            and right_balanced
            and abs(lh - rh) <= 1
        )

        return is_curr_balanced, curr_height

    balanced, height = dfs(root)
    return balanced
```

## 6. Complexity Analysis

**Time Complexity: O(N)**

- Every node is visited exactly once.
- At each node, we perform constant-time operations.
- Height is calculated using values already returned by the children.

**Auxiliary Space: O(H)**

- Recursion stack depth depends on the height of the tree.
- Balanced tree: O(log N).
- Skewed tree: O(N).

This is an efficient single-traversal solution.

## 7. Edge Cases

| Case | Expected result |
|---|---|
| Empty tree | Balanced |
| Single node | Balanced |
| Left-skewed tree | Depends on its height |
| Right-skewed tree | Depends on its height |
| Balanced tree | Balanced |
| Unbalanced subtree inside a tree | Unbalanced |

## 8. Key Learnings

- Use postorder when the parent depends on information calculated from its children.
- A recursive function can return multiple pieces of information using a tuple.
- The parent needs both the child's balance status and height.
- A subtree is balanced only if both its child subtrees are balanced and its own height difference satisfies the condition.
- Avoid recalculating heights separately; return the information needed by the parent.

## 9. Interview Explanation

"I use postorder traversal because I need the heights and balance status of both child subtrees before checking the current node.

My recursive function returns a tuple containing the balance status and height.

At each node, I calculate its height and check three conditions: the left subtree is balanced, the right subtree is balanced, and the difference between their heights is at most one.

Returning both values allows the parent to calculate its height without losing balance information. Every node is visited once, giving O(N) time complexity and O(H) auxiliary space."
