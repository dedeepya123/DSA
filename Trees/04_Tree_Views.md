# Left View and Right View of Binary Tree

## 1. Problem Understanding

Given a binary tree, return the nodes visible when viewing the tree from the left or right side.

- **Left View:** First visible node at every level.
- **Right View:** Last visible node at every level.

## 2. Approach: Level Order Traversal (BFS)

Both problems can be solved using the same level-order traversal.

Since BFS processes nodes level by level, we can select one node from each level.

### Key Observation

We process nodes from left to right at every level:

- Left View: Select the first node (`i == 0`).
- Right View: Select the last node (`i == level_size - 1`).

We capture `level_size = len(queue)` before processing each level so that we process only the nodes belonging to the current level.

## 3. Implementation

```python
from collections import deque


def leftView(root):
    res = []

    if root is None:
        return res

    queue = deque([root])

    while queue:
        level_size = len(queue)

        for i in range(level_size):
            node = queue.popleft()

            # First node at every level
            if i == 0:
                res.append(node.data)

            if node.left:
                queue.append(node.left)

            if node.right:
                queue.append(node.right)

    return res


def rightView(root):
    res = []

    if root is None:
        return res

    queue = deque([root])

    while queue:
        level_size = len(queue)

        for i in range(level_size):
            node = queue.popleft()

            # Last node at every level
            if i == level_size - 1:
                res.append(node.data)

            if node.left:
                queue.append(node.left)

            if node.right:
                queue.append(node.right)

    return res
```

## 4. Complexity Analysis

Let:
- N = Total number of nodes.
- W = Maximum width of the tree.

| Complexity | Analysis |
|---|---|
| Time | O(N) — Every node is visited exactly once. |
| Auxiliary Space | O(W) — Queue stores nodes of the current and upcoming levels; maximum queue size is proportional to tree width. |

Worst-case auxiliary space: O(N).

## 5. Edge Cases

1. Empty tree: Return an empty list.
2. Single-node tree: Both views contain the root.
3. Left-skewed tree: Both views contain all nodes.
4. Right-skewed tree: Both views contain all nodes.
5. Complete binary tree: Left and right views select opposite boundary nodes at each level.

## 6. Key Learnings

- Both Left View and Right View use the same BFS structure.
- The only difference is the node selected at each level.
- Left View selects the first node; Right View selects the last node.
- Processing nodes from left to right makes these index-based conditions straightforward.
- Capturing `level_size` before processing a level ensures newly added children are not processed as part of the current level.

**Important:** A node visible from the left or right is not necessarily a left or right child. For example, in a skewed tree, the only node at each level is visible from both sides.
