# Diameter of a Binary Tree

## 1. Problem Understanding

The diameter of a binary tree is the **longest path between any two nodes** in the tree.

- The path does not necessarily pass through the root.
- It can pass through any node.
- The path may lie entirely inside the left subtree, entirely inside the right subtree, or pass through the current node.

**Important:** Diameter can be measured in either nodes or edges. In this implementation, we calculate diameter in **number of nodes**.

---

## 2. Thought Process

### Step 1: Think at a single node

At every node, we want to calculate the longest path passing through that node.

To calculate this, we need:

- Height of the left subtree (`lh`).
- Height of the right subtree (`rh`).

The longest path passing through the current node is:

```python
lh + rh + 1
```

The `+1` accounts for the current node.

### Step 2: Connect it to the Height of a Tree problem

We already know how to calculate the height of a node:

```python
height = max(lh, rh) + 1
```

We can reuse this height calculation.

### Step 3: Important observation

The diameter of the entire tree does not necessarily pass through the current node.

At every node, there are three possibilities:

1. Maximum diameter entirely inside the left subtree.
2. Maximum diameter entirely inside the right subtree.
3. Maximum diameter passing through the current node.

Therefore:

```python
diameter = max(left_diameter, right_diameter, lh + rh + 1)
```

We need to evaluate this at every node.

---

## 3. Approach 1: Height + Global / Nonlocal Diameter

### Reasoning

We maintain a variable that tracks the maximum diameter found so far.

The recursive function returns the height because the parent needs the left and right subtree heights to calculate its own diameter.

At every node:

1. Recursively calculate the left subtree height.
2. Recursively calculate the right subtree height.
3. Calculate the diameter passing through the current node.
4. Update the maximum diameter found so far.
5. Return the height of the current node.

### Implementation

```python
def diameter(root):
    diameter = 0

    def dfs(node):
        nonlocal diameter

        if node is None:
            return 0

        lh = dfs(node.left)
        rh = dfs(node.right)

        diameter = max(diameter, lh + rh + 1)

        return max(lh, rh) + 1

    dfs(root)

    return diameter
```

### Important understanding

The recursive function returns only height.

The diameter is maintained separately because we need to track the maximum diameter encountered at every node.

---

## 4. Approach 2: Return Both Diameter and Height

We can avoid maintaining an external variable by returning two pieces of information from every recursive call.

Each call returns:

```python
(diameter, height)
```

### Base Case

For an empty node:

```python
return 0, 0
```

Both diameter and height are zero.

### Recursive Reasoning

First, calculate the diameter and height of the left subtree:

```python
ld, lh = dfs(node.left)
```

Then calculate the diameter and height of the right subtree:

```python
rd, rh = dfs(node.right)
```

Calculate the current node's height:

```python
height = max(lh, rh) + 1
```

Calculate the current node's diameter:

```python
diameter = max(ld, rd, lh + rh + 1)
```

Why these three possibilities?

- `ld`: Longest path entirely inside the left subtree.
- `rd`: Longest path entirely inside the right subtree.
- `lh + rh + 1`: Longest path passing through the current node.

Return both:

```python
return diameter, height
```

### Implementation

```python
def diameter(root):

    def dfs(node):
        if node is None:
            return 0, 0  # diameter, height

        ld, lh = dfs(node.left)
        rd, rh = dfs(node.right)

        height = max(lh, rh) + 1

        diameter = max(
            ld,
            rd,
            lh + rh + 1
        )

        return diameter, height

    dia, height = dfs(root)

    return dia
```

---

## 5. Important Confusion Cleared: Why Don't We Add 1 to `ld` and `rd`?

This was an important distinction to understand.

`ld` represents the maximum diameter entirely inside the left subtree.

`rd` represents the maximum diameter entirely inside the right subtree.

These are already complete paths between two nodes.

They do not need the current node to become valid paths.

We only include the current node when calculating the path passing through it:

```python
lh + rh + 1
```

Therefore, the correct formula is:

```python
diameter = max(ld, rd, lh + rh + 1)
```

Not:

```python
diameter = max(ld, rd, lh + rh) + 1
```

The second expression incorrectly adds the current node even when the longest path lies entirely inside a child subtree.

---

## 6. Complexity Analysis

Let N be the number of nodes and H be the height of the tree.

| Metric | Complexity | Reason |
|---|---|---|
| Time | O(N) | Every node is visited once. |
| Auxiliary Space | O(H) | Recursive call stack. |
| Balanced tree | O(log N) | Recursion depth is logarithmic. |
| Skewed tree | O(N) | Recursion depth can reach N. |

Both approaches have the same time and auxiliary space complexity.

---

## 7. Edge Cases

1. **Empty tree:** Diameter = 0 nodes.
2. **Single node:** Diameter = 1 node.
3. **Left-skewed tree:** Longest path is the entire chain.
4. **Right-skewed tree:** Longest path is the entire chain.
5. **Balanced tree:** Longest path may pass through the root.
6. **Unbalanced tree:** Longest path may exist entirely inside one subtree.

---

## 8. Key Learnings and Interview Reminders

### Height vs Diameter

| Height | Diameter |
|---|---|
| Longest path from a node to a leaf | Longest path between any two nodes |
| Returned to the parent | Maximum path across the subtree |
| `max(lh, rh) + 1` | `max(ld, rd, lh + rh + 1)` |

### Traversal Identification

Diameter requires information from both children before processing the current node.

Therefore, we use **postorder traversal**:

```text
Left → Right → Root
```

### General Tree Recursion Pattern

At every node:

1. Identify what information the parent needs.
2. Recursively obtain that information from the children.
3. Calculate the current node's result.
4. Return the required information to the parent.

### Two ways to maintain information

- Return one value (height) and maintain another using a `nonlocal` variable.
- Return multiple values (diameter and height) as a tuple.

**Remember:** A recursive function can return multiple pieces of information. Don't restrict yourself to returning only one value when the parent needs more.

---

## 9. Interview Explanation

The diameter is the longest path between any two nodes, and it need not pass through the root.

At every node, I calculate the longest path passing through it using the heights of its left and right subtrees.

However, the overall diameter might also lie entirely inside either subtree. So I compare the left subtree diameter, right subtree diameter, and the path passing through the current node.

I use postorder traversal because I need the heights and diameters of both children before calculating the current node's result.

I can either maintain a nonlocal maximum diameter while returning height, or return both diameter and height from each recursive call.

Both approaches visit every node once, giving O(N) time complexity and O(H) auxiliary space.
