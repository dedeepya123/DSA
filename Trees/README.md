# Trees – Problem Solving Notes

## 1. Introduction

A Tree is a non-linear data structure used to represent hierarchical relationships between elements.

Examples:
- File systems
- Organizational hierarchies
- HTML DOM
- Decision trees

## 2. Tree Problem-Solving Framework

Whenever a problem involves a Tree, first identify:

1. **Type of Tree**
   - Binary Tree
   - Binary Search Tree (BST)
   - N-ary Tree
   - Other specialized trees

2. **What is the problem asking?**
   - Traversal?
   - Height or depth?
   - Number of nodes?
   - Relationship between nodes?
   - Path-related information?
   - Structural properties?

3. **Think in terms of HOW**
   - How do I reach the required nodes?
   - How should I process each node?
   - Does the problem require a particular traversal?
   - Do I need information from the left and right subtrees?
   - Can recursion help?

4. **Choose the traversal / approach**
   - DFS: Inorder, Preorder, Postorder
   - BFS: Level Order Traversal
   - Other approaches depending on the problem.

## 3. Current Focus: Binary Trees

Initially, we focus on ordinary Binary Tree problems.

A Binary Tree is a tree in which each node has at most two children:
- Left child
- Right child

We will progressively study:
- Tree traversals
- Tree properties
- Views of a binary tree
- Ancestor and path problems
- Tree construction
- Advanced binary tree variations

## 4. Problem-Solving Philosophy

For every problem:

1. Understand the requirements.
2. Identify the tree type.
3. Determine what information is required.
4. Reason about how to process the tree.
5. Identify the traversal or algorithm.
6. Implement and dry-run.
7. Derive time and space complexity.

**Important:** Don't memorize which traversal belongs to which problem. Understand why a particular traversal or recursive approach works.
