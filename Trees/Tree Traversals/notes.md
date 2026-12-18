# Binary Tree Traversals

## 1. What is Tree Traversal?

Tree traversal determines the order in which we visit the nodes of a tree.

For Binary Trees, the three fundamental DFS traversals are:

- Preorder
- Inorder
- Postorder

## 2. Problem-Solving Thought Process

Whenever a tree traversal problem is given:

1. Identify the type of tree.
2. Understand what order the nodes must be visited in.
3. Think about what needs to happen at a single node.
4. Determine whether the same operation needs to be repeated for its subtrees.
5. If so, consider recursion.

### Important Recursion Intuition

Always think in terms of a single node.

- What do I need to do at this node?
- Do I need to process its left subtree?
- Do I need to process its right subtree?
- When should I process the current node?

When the same operation needs to be repeated on smaller subtrees, recursion is a natural approach.

## 3. Recursive Traversals

### Preorder: Root → Left → Right

1. Process the current node.
2. Recursively traverse the left subtree.
3. Recursively traverse the right subtree.

### Inorder: Left → Root → Right

1. Recursively traverse the left subtree.
2. Process the current node.
3. Recursively traverse the right subtree.

### Postorder: Left → Right → Root

1. Recursively traverse the left subtree.
2. Recursively traverse the right subtree.
3. Process the current node.

## 4. Implementation

```python
def preorder(node):
    if node is None:
        return

    print(node.data)
    preorder(node.left)
    preorder(node.right)


def inorder(node):
    if node is None:
        return

    inorder(node.left)
    print(node.data)
    inorder(node.right)


def postorder(node):
    if node is None:
        return

    postorder(node.left)
    postorder(node.right)
    print(node.data)
```

## 5. Complexity Analysis

Let N be the number of nodes and H be the height of the tree.

**Time Complexity: O(N)**

Every node is visited exactly once.

**Auxiliary Space Complexity: O(H)**

The recursive call stack depends on the height of the tree.

- Balanced tree: O(log N)
- Skewed tree: O(N)

## 6. Things to Remember

- All three traversals use the same recursive structure.
- Only the position of processing the current node changes.
- The base case is when the current node is None.
- Recursive calls process the left and right subtrees.
- Understand why the node is processed before, between, or after its children rather than memorizing code.
