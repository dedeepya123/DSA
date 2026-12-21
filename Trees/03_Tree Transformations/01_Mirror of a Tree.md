# Convert Binary Tree to Mirror Tree

## 1. Problem

Given a binary tree, convert it into its mirror tree.

A mirror tree is obtained by swapping the left and right subtrees at every node.

In other words, at every node:

```python
node.left, node.right = node.right, node.left
```

We need to perform this transformation throughout the entire tree.

## 2. Thought Process

### Step 1: What needs to happen?

At every node:
- Swap its left and right children.
- Mirror the left subtree.
- Mirror the right subtree.

We need to perform this operation at every node in the tree.

### Step 2: Which traversal?

We can use **Preorder Traversal**:

```text
Root → Left → Right
```

Why?

We can process the current node first by swapping its children, then recursively mirror the resulting left and right subtrees.

Unlike height or diameter, we don't need information from the children before processing the current node.

## 3. Base Case

If the current node is `None`, there is nothing to mirror.

```python
if node is None:
    return None
```

## 4. Implementation

```python
def mirrorTree(root):

    def dfs(node):
        if node is None:
            return None

        # Swap the children of the current node
        node.left, node.right = node.right, node.left

        # Recursively mirror the swapped subtrees
        dfs(node.left)
        dfs(node.right)

        return node

    return dfs(root)
```

## 5. Important Learning: Why Simultaneous Assignment?

An initial attempt was:

```python
node.left = dfs(node.right)
node.right = dfs(node.left)
```

This is incorrect because the first assignment changes `node.left`. The second assignment then uses the modified reference instead of the original left subtree.

Instead, first swap both child references:

```python
node.left, node.right = node.right, node.left
```

Then recursively process both children.

**Important:** After swapping, `node.left` refers to the original right subtree, and `node.right` refers to the original left subtree. Both are then mirrored recursively.

## 6. Complexity Analysis

**Time Complexity: O(N)**

Every node is visited exactly once, and swapping two child references takes O(1) time.

**Auxiliary Space: O(H)**

The recursion stack depends on the height of the tree.

- Balanced tree: O(log N)
- Skewed tree: O(N)

The transformation modifies the existing tree in place, so no additional tree is created.

## 7. Edge Cases

| Case | Expected behavior |
|---|---|
| Empty tree | Return `None` |
| Single node | Tree remains unchanged |
| Left-skewed tree | Becomes right-skewed |
| Right-skewed tree | Becomes left-skewed |
| Complete binary tree | Every node's children are swapped |

## 8. Key Learnings

- Preorder works naturally when the current node can be modified before processing its children.
- Swapping child references must happen before recursively processing the subtrees.
- Use simultaneous assignment to swap two references safely.
- This is an in-place structural transformation.
- Return the current node so the transformed tree's root is returned to the caller.

## 9. Interview Explanation

"I use preorder traversal because I can transform the current node before processing its children.

At each node, I swap its left and right child references, then recursively mirror both resulting subtrees. I return the current node after processing its children.

Every node is visited exactly once, giving O(N) time complexity and O(H) auxiliary recursion space."
