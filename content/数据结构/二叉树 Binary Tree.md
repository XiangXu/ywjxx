---
title: "二叉树 Binary Tree"
aliases:
  - 二叉树
  - Binary Tree
  - TreeNode
  - 叶子节点
  - Leaf Node
  - 树的高度
  - Tree Height
  - Tree Depth
tags:
  - DSA
  - Data-Structures
  - Binary-Tree
  - Interview-Prep
created: 2027-01-01
publish: true
---

# 🌳 二叉树 Binary Tree

> [!abstract] TL;DR
> 二叉树由节点组成，每个节点最多有**左、右两个孩子**；除了根，每个节点**恰好有一个父节点**，所以没有环。一棵树就是“根加两棵更小的子树”，因此多数题目用[[递归 Recursion|递归 Recursion]]解。复杂度要看**树高**：平衡时约为 log n，退化成一条链时是 n。
> A binary tree is made of nodes with **at most two children, left and right**. Every node except the root has **exactly one parent**, so there are no cycles. A tree is "a root plus two smaller subtrees", so most problems are solved with [[递归 Recursion|recursion]]. Complexity often depends on the **height**: about log n when balanced, n when the tree degenerates into a chain.

## 1. 🎯 核心概念 Overview

### 1.1 节点 The node

和[[链表 Linked List|链表 Linked List]]的节点很像，只是把一个 `next` 换成了 `left` 和 `right` 两个引用，没有孩子就是 `null`。
It looks like a [[链表 Linked List|linked list]] node, with `next` replaced by two references, `left` and `right`; a missing child is `null`.

```java
public class TreeNode {
    int val;
    TreeNode left;     // 默认是 null defaults to null
    TreeNode right;
    TreeNode(int val) { this.val = val; }
}
```

### 1.2 术语 Terms

```
            2          ← 根 root
          /   \
         1     3       ← 3 是叶子 3 is a leaf
        /
       4               ← 叶子 leaf
```

| 术语 Term | 含义 Meaning | 图中例子 In the tree above |
| --- | --- | --- |
| **根 Root** | 唯一没有父节点的节点，从它能走到所有节点 The only node without a parent; every node is reachable from it | 2 |
| **叶子 Leaf** | 左右孩子都是空的节点，可以出现在不同的层 A node with no children; leaves can sit on different levels | 3, 4 |
| **父与子 Parent / child** | 直接相连的上下两个节点 Two directly connected nodes, one above the other | 2 → 1, 2 → 3 |
| **祖先 Ancestor** | 从父节点一路往上到根的所有节点 Every node on the way up, from the parent to the root | 1, 2 → 4 |
| **后代 Descendant** | 孩子，以及孩子的后代 The children, and the children's descendants | 2 → 1, 3, 4 |
| **子树 Subtree** | 一个节点加上它的所有后代 A node together with all its descendants | 1, 4 |

### 1.3 深度和高度 Depth vs height

- **深度 Depth:** 从根**往下**走到这个节点有多远，越往下越大。
  How far the node is **down from the root**; it grows as you go down.
- **高度 Height:** 从这个节点往下走到**最远的叶子**有多远，叶子的高度最小。
  How far it is from the node down to its **farthest leaf**; leaves have the smallest height.
- **树的高度 Height of the tree:** 就是根的高度，也等于最大深度。
  The root's height, which equals the maximum depth.

按节点数计算，上图的结果是：
Counting nodes, the tree above gives:

| 节点 Node | 深度 Depth | 高度 Height |
| --- | --- | --- |
| 2 | 1 | 3 |
| 1 | 2 | 2 |
| 3 | 2 | 1 |
| 4 | 3 | 1 |

> [!warning] 数节点还是数边 Nodes or edges?
> 两种约定都常见：单个节点的高度，数节点是 1，数边是 0，整体正好差一。力扣 104 数的是节点，543（直径）数的是边。面试时先问清楚。
> Both conventions are common: a single node has height 1 counting nodes and 0 counting edges, so they differ by exactly one. LeetCode 104 counts nodes, while 543 (diameter) counts edges. Ask in an interview.

### 1.4 常见形状 Common shapes

| 类型 Type | 定义 Definition |
| --- | --- |
| **满二叉树 Full** | 每个节点有零个或两个孩子 Every node has zero or two children |
| **完全二叉树 Complete** | 除最后一层外都填满，最后一层靠左排列，堆就是这种形状 Every level is full except possibly the last, which fills from the left; heaps have this shape |
| **完美二叉树 Perfect** | 每一层都填满 Every level is completely full |
| **平衡二叉树 Balanced** | 每个节点的左右子树高度最多差一 At every node, the two subtree heights differ by at most one |
| **二叉搜索树 BST** | 左子树都更小，右子树都更大，这是对值的要求，不是对形状的要求 Everything on the left is smaller and everything on the right is larger; a rule about values, not shape |

中文教材常把 perfect 也叫“满二叉树”，面试时直接说定义更稳妥。
Chinese textbooks often use the same word for "full" and "perfect", so state the definition in an interview.

## 2. 🧠 什么时候用 When to Use

- 🔎 题目信号 Signals in the problem:
  - **答案来自左右子树 The answer comes from both subtrees:** 用后序求高度、直径、是否平衡 use post-order for height, diameter and balance (104, 543, 110)
  - **信息从上往下传 Information flows down:** 用前序加参数求路径和、当前深度 use pre-order with parameters for path sum and current depth (112)
  - **按层处理 Work level by level:** 用[[队列 Queue|队列 Queue]]做广度优先，求每层的节点、最小深度 use BFS with a [[队列 Queue|queue]] for nodes per level and minimum depth (102, 111)
  - **搜索树要有序结果 Sorted order from a BST:** 中序遍历就是升序 in-order traversal is ascending (98, 230)

## 3. ⚙️ 原理 How It Works

### 3.1 为什么天然适合递归 Why recursion fits

每个孩子本身就是一棵更小的二叉树的根，空树是最自然的出口。所以一道题通常只要回答：空树返回什么？拿到左右子树的结果后，本层怎么结合？
Each child is itself the root of a smaller binary tree, and the empty tree is the natural base case. So a problem usually comes down to: what does an empty tree return, and how does this node combine its two subtree results?

### 3.2 四种遍历 Four traversals

前、中、后指的是**根**在什么时候处理，左子树总在右子树之前。
Pre, in and post say when the **root** is handled; the left subtree always comes before the right.

| 遍历 Traversal | 顺序 Order | 上图结果 Result above |
| --- | --- | --- |
| **前序 Pre-order** | 根、左、右 root, left, right | 2, 1, 4, 3 |
| **中序 In-order** | 左、根、右 left, root, right | 4, 1, 2, 3 |
| **后序 Post-order** | 左、右、根 left, right, root | 4, 1, 3, 2 |
| **层序 Level-order** | 从上到下，每层从左到右 top to bottom, left to right | 2, 1, 3, 4 |

前三种是深度优先，跑在调用栈或显式[[栈 Stack|栈 Stack]]上；层序是广度优先，用队列。
The first three are depth-first and run on the call stack or an explicit [[栈 Stack|stack]]; level-order is breadth-first and uses a queue.

### 3.3 关键数字 Key numbers

下面的高度都按节点数计算。
Heights below count nodes.

- **边数 Edges:** 非空树有 n 个节点就有 n − 1 条边，因为除了根，每个节点都有一条边连向父节点。
  A non-empty tree with n nodes has n − 1 edges: every node except the root has one edge to its parent.
- **每层上限 Nodes per level:** 第 k 层（根是第 1 层）最多有 2ᵏ⁻¹ 个节点。
  Level k (the root is level 1) holds at most 2ᵏ⁻¹ nodes.
- **总数上限 Total nodes:** 高度为 h 的树最多有 2ʰ − 1 个节点，最少有 h 个。
  A tree of height h has at most 2ʰ − 1 nodes and at least h.
- **高度范围 Height range:** 最矮是 ⌈log₂(n + 1)⌉，最高是 n，也就是退化成链表。
  At best ⌈log₂(n + 1)⌉; at worst n, when the tree is effectively a linked list.

## 4. 💻 模板代码 Code Template

```java
// ① 深度优先框架 DFS skeleton
void dfs(TreeNode node) {
    if (node == null) return;      // 出口：空树 base case: empty tree
    // 前序位置：进入节点时 pre-order: on the way in
    dfs(node.left);
    // 中序位置：左边做完 in-order: left side done
    dfs(node.right);
    // 后序位置：左右都做完 post-order: both sides done
}

// ② 后序：树的高度，数节点 Post-order: height, counting nodes（104）
int height(TreeNode node) {
    if (node == null) return 0;    // 数边则返回 -1 return -1 to count edges
    return Math.max(height(node.left), height(node.right)) + 1;
}

// ③ 判断叶子 Leaf check
boolean isLeaf(TreeNode node) {
    return node != null && node.left == null && node.right == null;
}
```

按层广度优先的模板见[[队列 Queue|队列 Queue]]第 4 节。
For the level-by-level BFS template, see section 4 of [[队列 Queue|the queue note]].

## 5. ⏱️ 复杂度 Complexity

n 是节点数，h 是树高，w 是最宽一层的节点数。
n is the number of nodes, h the height, and w the node count of the widest level.

| 操作 Operation | ⏱️ Time | 🗄️ Space |
| --- | --- | --- |
| 深度优先遍历 DFS traversal | O(n) | O(h) |
| 广度优先遍历 BFS traversal | O(n) | O(w) |
| 在普通二叉树里查找 Search a plain binary tree | O(n) | O(h) |
| 在二叉搜索树里查找 Search a BST | O(h) | 迭代写法是常数空间 O(1) when iterative |

平衡时 h 是 O(log n)，退化成链时是 O(n)；完美二叉树的最后一层约有一半节点，所以 w 最坏是 O(n)。
h is O(log n) when balanced and O(n) for a chain. A perfect tree keeps about half its nodes on the last level, so w is O(n) in the worst case.

## 6. ⚠️ 常见坑 Common Pitfalls

- **忘了空树 Forgetting the empty tree:** 根可能是空的，先判空再读字段，否则抛空指针异常。
  The root may be `null`; check before reading `val`, `left` or `right`, or you get an NPE.
- **把单孩子节点当叶子 Treating a one-child node as a leaf:** 两个孩子都为空才是叶子。求最小深度（111）时直接取两边较小值就会错，因为空的那一边会返回零。
  A leaf has no children at all. Taking the min of both sides for minimum depth (111) is wrong, because the missing side returns 0.
- **默认树是平衡的 Assuming the tree is balanced:** 没说平衡时，空间写树高，并说明最坏等于节点数；很深的链还可能栈溢出。
  Unless balance is given, state the space as O(h), O(n) in the worst case; a very deep chain can also overflow the stack.
- **混淆深度和高度 Mixing up depth and height:** 深度从根往下数，高度从最远的叶子往上数。同一个节点的两个值通常不同，只有整棵树的最大值一定相等。
  Depth counts down from the root and height counts up from the farthest leaf. For a single node they usually differ; only the maximums over the whole tree are guaranteed to match.

> [!note] 对课程原文的更正 Clarifications to the lesson text
> - **为什么没有环 Why there are no cycles:** 原文说是因为指针只有一个方向，但单链表也是单向的，照样可以成环。真正的原因是定义：每个节点最多一个父节点，根没有父节点，并且从根能到达所有节点。代码本身不会阻止你连出环。
>   The lesson credits one-directional pointers, but a singly linked list is one-directional too and can still have a cycle. The real reason is the definition: each node has at most one parent, the root has none, and everything is reachable from the root. The code itself won't stop you from wiring a cycle.
> - **图的定义不完整 The graph definition is incomplete:** “连通、无环的无向图”定义的是一般的树。二叉树还要有根、每个节点最多两个孩子，并且区分左右。
>   "A connected, undirected graph with no cycles" defines a tree in general. A binary tree also has a root, at most two children per node, and a left/right distinction.
> - **叶子一定存在 A leaf always exists:** 前提是树非空且节点有限，空树没有叶子。
>   Only for a non-empty, finite tree; an empty tree has no leaves.
> - **两种节点数 Two node counts:** 按边算高度时，n 是**最长路径上**的节点数；算总边数时，n 是**整棵树**的节点数。
>   For height in edges, n is the node count **on the longest path**; for the total number of edges, n is the node count of **the whole tree**.
> - **补充内容 Added here:** 原文只讲术语，形状、遍历、模板和复杂度是为面试补充的。
>   The lesson covers terminology only; shapes, traversals, templates and complexity were added for interviews.

## 7. ❓ 复习题 Review Questions

**Q1.** 深度和高度有什么区别？ What's the difference between depth and height?

> [!success]- 答案 Answer
> 深度是从根到这个节点的距离，高度是从这个节点到它最远叶子的距离。根的高度等于整棵树的最大深度。数节点还是数边要先说清楚，两者差一。
> Depth is the distance from the root to the node; height is the distance from the node to its farthest leaf. The root's height equals the tree's maximum depth. Say whether you count nodes or edges, since they differ by one.

**Q2.** 为什么一棵树的边数比节点数少一？ Why does a tree have one edge fewer than nodes?

> [!success]- 答案 Answer
> 除了根，每个节点恰好有一条边连向自己的父节点，这些边互不重复，也没有别的边，所以正好是 n − 1 条。
> Every node except the root has exactly one edge to its parent. Those edges are all distinct and there are no others, so the count is n − 1.

**Q3.** 递归遍历的空间是多少？ How much space does a recursive traversal use?

> [!success]- 答案 Answer
> 是树高，因为调用栈上同一时刻只有一条从根往下的路径。平衡时是 O(log n)，退化成链时是 O(n)。
> O(h), because the call stack only ever holds one path down from the root. That's O(log n) when balanced and O(n) for a chain.

**Q4.** 求高度为什么用后序？ Why is height computed in post-order?

> [!success]- 答案 Answer
> 本层的高度取决于左右子树的高度，必须等两个子调用都返回，才能取较大值再加一。
> A node's height depends on both subtree heights, so both calls must return before you take the larger one and add 1.

## 8. 🧩 经典题 Practice Problems

| 题目 Problem | 练的是什么 What it practices | 难度 Difficulty |
| --- | --- | --- |
| 104. 二叉树的最大深度 Maximum Depth of Binary Tree | 后序求高度 post-order height | Easy |
| 226. 翻转二叉树 Invert Binary Tree | 交换每个节点的左右孩子 swap the children at every node | Easy |
| 94. 二叉树的中序遍历 Binary Tree Inorder Traversal | 递归和显式栈 recursion and an explicit stack | Easy |
| 543. 二叉树的直径 Diameter of Binary Tree | 返回高度，顺便更新答案 return the height, update the answer on the side | Easy |
| 110. 平衡二叉树 Balanced Binary Tree | 一次后序同时求高度和判断平衡 height and balance in one post-order pass | Easy |
| 111. 二叉树的最小深度 Minimum Depth of Binary Tree | 小心只有一个孩子的节点 watch out for one-child nodes | Easy |
| 102. 二叉树的层序遍历 Binary Tree Level Order Traversal | 按层广度优先 level-by-level BFS | Medium |
| 236. 二叉树的最近公共祖先 Lowest Common Ancestor of a Binary Tree | 祖先关系，合并左右结果 ancestors, combining both sides | Medium |
| 98. 验证二叉搜索树 Validate Binary Search Tree | 往下传上下界，或者中序 pass bounds down, or go in-order | Medium |

## 9. 🔗 相关 Related

- [[📌 数据结构总览]]
- 对比 Compare with: [[链表 Linked List|链表 Linked List]]（每个节点只有一个后继 one successor per node）
- 遍历用到 Used by traversals: [[栈 Stack|栈 Stack]]（深度优先 DFS） · [[队列 Queue|队列 Queue]]（广度优先 BFS）
- 算法 Algorithms: [[递归 Recursion|递归 Recursion]]（根加两棵子树 a root plus two subtrees） · [[复杂度分析 Big-O|复杂度分析 Big-O]]（递归栈也算空间 the recursion stack counts as space）
