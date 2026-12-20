# Height of a Binary Tree

## Problem

Given a binary tree, find its height (maximum depth).

The height of a tree is the maximum number of nodes along a path from the root node to a leaf node.

## 1. Thought Process

### Step 1: What are we calculating?

We need the longest root-to-leaf path.

Instead of calculating the path directly, we can calculate the height of each subtree and use it to determine the height of its parent.

### Step 2: Think from a single node

Consider any node.

Its height depends on the heights of its left and right subtrees.

- Get the height of the left subtree.
- Get the height of the right subtree.
- Take the maximum of both.
- Add `1` for the current node.

Therefore:

```python
height(node) = 1 + max(height(node.left), height(node.right))
```

### Step 3: Which traversal should we use?

We need the heights of both children before calculating the height of the current node.

So, we process the current node after processing its children.

This is **Postorder Traversal**:

```text
Left → Right → Root
```

## 2. Base Case

If the node is `None`, its height is `0`.

```python
if node is None:
    return 0
```

This also handles an empty tree.

A leaf node has two `None` children, so its height becomes:

```python
1 + max(0, 0) = 1
```

## 3. Implementation

```python
def heightOfTree(root):

    def dfs(node):
        if node is None:
            return 0

        left_height = dfs(node.left)
        right_height = dfs(node.right)

        return 1 + max(left_height, right_height)

    return dfs(root)
```

## 4. Complexity Analysis

**Time Complexity: O(N)**

Every node is visited exactly once, and we perform constant work at each node.

**Auxiliary Space: O(H)**

The recursion stack can go as deep as the height of the tree.

- Balanced tree: O(log N)
- Skewed tree: O(N)

## 5. Edge Cases

| Case | Expected height |
|---|---:|
| Empty tree | 0 |
| Single node | 1 |
| Left-skewed tree with 3 nodes | 3 |
| Right-skewed tree with 4 nodes | 4 |
| Balanced tree with 3 levels | 3 |

## 6. Key Learnings

- Identify what information a parent needs from its children.
- If the parent depends on the results from both children, postorder is a natural choice.
- The recursive function returns the height of the subtree rooted at the current node.
- Base cases should match the definition of the quantity being calculated.
- Height here is measured in **number of nodes**, not edges.

## 7. Interview Explanation

"I use postorder traversal because the height of a node depends on the heights of its left and right subtrees. I recursively calculate both heights, take their maximum, and add one for the current node. An empty subtree has height zero, which naturally handles leaf nodes and an empty tree. Every node is visited once, so the time complexity is O(N), with O(H) recursion stack space."
