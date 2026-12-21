# Minimum Depth of a Binary Tree

## 1. Problem

Given a binary tree, find its minimum depth.

Minimum depth is the minimum number of nodes along a path from the root node to the nearest leaf node.

**Important:** The path must end at a leaf node. A node with only one child cannot be treated as an endpoint.

## 2. Thought Process

### Step 1: What are we calculating?

We need the shortest root-to-leaf path.

At each node, we need the minimum depth of its left and right subtrees.

### Step 2: Which traversal?

We need the depths of both child subtrees before calculating the current node's minimum depth.

Therefore, we use **Postorder Traversal**:

```text
Left → Right → Root
```

### Step 3: Think from a single node

Let:

- `ld` = minimum depth of the left subtree.
- `rd` = minimum depth of the right subtree.

There are three possible cases.

**Case 1: Both children exist**

We can choose the shorter path:

```python
return min(ld, rd) + 1
```

**Case 2: Left child is missing**

We cannot choose the left subtree because that would not lead to a leaf through the current node.

We must follow the right subtree:

```python
return rd + 1
```

**Case 3: Right child is missing**

We must follow the left subtree:

```python
return ld + 1
```

## 3. Base Case

If the node is `None`, return zero.

```python
if node is None:
    return 0
```

This represents an empty subtree.

## 4. Implementation

```python
def minDepth(root):

    def dfs(node):
        if node is None:
            return 0

        ld = dfs(node.left)
        rd = dfs(node.right)

        if ld > 0 and rd > 0:
            return min(ld, rd) + 1

        elif ld == 0:
            return rd + 1

        else:
            return ld + 1

    return dfs(root)
```

### Alternative: Explicit single-child handling

```python
def minDepth(root):

    def dfs(node):
        if node is None:
            return 0

        ld = dfs(node.left)
        rd = dfs(node.right)

        if ld == 0:
            return rd + 1

        if rd == 0:
            return ld + 1

        return min(ld, rd) + 1

    return dfs(root)
```

Both implementations follow the same logic.

## 5. Important Learning: Why Can't We Directly Use `min()`?

Consider:

```text
        1
       /
      2
     /
    3
```

At node `1`:

- Left subtree depth = 2
- Right subtree depth = 0

If we blindly calculate:

```python
min(2, 0) + 1
```

We get `1`, which is incorrect.

The path cannot end at node `1` because it is not a leaf.

The correct minimum depth is `3`.

**Key distinction:** A missing child does not represent a valid path to a leaf.

## 6. Complexity Analysis

**Time Complexity: O(N)**

Every node is visited exactly once, with constant work at each node.

**Auxiliary Space: O(H)**

The recursion stack depends on the height of the tree.

- Balanced tree: O(log N)
- Skewed tree: O(N)

## 7. Edge Cases

| Case | Expected result |
|---|---:|
| Empty tree | 0 |
| Single node | 1 |
| Left-skewed tree with 3 nodes | 3 |
| Right-skewed tree with 4 nodes | 4 |
| Root has only a left child | Follow left subtree |
| Root has only a right child | Follow right subtree |
| Both children exist with different depths | Choose shorter valid path |

## 8. Key Learnings

- Postorder is useful when the parent depends on information from both children.
- Minimum depth must always reach a leaf node.
- A missing child must not be treated as a valid shorter path.
- Handle single-child cases before taking the minimum.
- Recursive return values should represent valid paths according to the problem definition.

## 9. Interview Explanation

"I use postorder traversal to calculate the minimum depth of the left and right subtrees before processing the current node.

If both children exist, I take the minimum of their depths and add one for the current node.

If one child is missing, I must follow the existing child because the path needs to end at a leaf. I cannot choose the missing subtree just because its depth is zero.

Every node is visited once, so the time complexity is O(N), and the auxiliary recursion space is O(H)."
