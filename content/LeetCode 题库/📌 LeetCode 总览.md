---
title: "LeetCode 总览"
tags:
  - LeetCode
created: 2026-10-15
---

# 🧩 LeetCode 总览 LeetCode Overview

> 每道题一篇笔记，用 `模板/LeetCode 题解模板` 创建 ✍️
> One note per problem, created from the `模板/LeetCode 题解模板` template ✍️

## 🗺️ 按套路分类 By Pattern
- 📦 数组一次遍历 Array / One Pass:
  - 🟡 [[Max Consecutive Ones|485. 最大连续 1 的个数 Max Consecutive Ones]]: 计数器遇 0 清零，记录最长的连续段 Reset a counter on 0 and keep the longest run of 1s · Easy
  - 🟡 [[Replace Elements with Greatest Element on Right Side|1299. 将每个元素替换为右侧最大元素 Replace Elements with Greatest Element on Right Side]]: 从右往左遍历，维护后缀最大值 Walk right to left, keeping a running suffix max · Easy
  - 🟡 [[Concatenation of Array|1929. 数组串联 Concatenation of Array]]: 下标映射 `ans[i + n] = nums[i]`，环形数组技巧的入门 Index mapping with `ans[i + n] = nums[i]`, a first look at the circular-array trick · Easy
- 👉👈 双指针 Two Pointers:
  - 🟡 [[Remove Element|27. 移除元素 Remove Element]]: 快慢指针原地过滤，慢指针写、快指针读 Filter in place with fast/slow pointers: the slow one writes, the fast one reads · Easy
  - 🟡 [[Merge Sorted Array|88. 合并两个有序数组 Merge Sorted Array]]: 从后往前合并，较大的放进 `nums1` 末尾的空位，不覆盖未读的数 Merge from the back, putting the larger value into `nums1`'s free tail so nothing unread is overwritten · Easy
- 📚 栈 Stack:
  - 🟡 [[Baseball Game|682. 棒球比赛 Baseball Game]]: 栈模拟：数字压栈，`C` 弹栈，`D` 和 `+` 读栈顶的一两个数 Simulate with a stack: push numbers, pop on `C`, read the top one or two on `D` and `+` · Easy
  - 🟡 [[Valid Parentheses|20. 有效的括号 Valid Parentheses]]: 左括号压入对应的右括号，右括号弹栈比较，最后栈必须为空 Push the matching closer for each opener, pop and compare on each closer, and end with an empty stack · Easy
  - 🟡 [[Min Stack|155. 最小栈 Min Stack]]: 辅助栈和主栈同步压入弹出，每层存到这层为止的最小值 An auxiliary stack pushed and popped in lockstep, each level storing the minimum so far · Medium
- 🚶 队列 Queue:
  - 🟡 [[Number of Students Unable to Eat Lunch|1700. 无法吃午餐的学生数量 Number of Students Unable to Eat Lunch]]: 队列模拟，连续一圈没人吃就卡死；看出顺序无关后换成两个计数器 Simulate with a queue and stop after a full lap with no one eating; once you see order doesn't matter, two counters are enough · Easy
  - 🟡 [[Implement Stack using Queues|225. 用队列实现栈 Implement Stack using Queues]]: 新元素入队后把前面 `n - 1` 个转到队尾，它就到了队头，`pop` / `top` 直接用队头 Offer the new element, then rotate the `n - 1` in front of it to the back so it lands at the front, and `pop` / `top` just use the front · Easy
- 🔗 链表 Linked List:
  - 🟡 [[Reverse Linked List|206. 反转链表 Reverse Linked List]]: 迭代先存 `next` 再调头；递归先反转后面，再把自己接到尾巴，原样返回 `newHead` Iteratively, save `next` before flipping; recursively, reverse the rest, attach yourself at its tail, and return `newHead` unchanged · Easy
  - 🟡 [[Design Singly Linked List|设计单链表 Design Singly Linked List]]: 自己实现链表，详见下方设计题 Build the list yourself; see Design below · Easy
  - 🟡 [[Merge Two Sorted Lists|21. 合并两个有序链表 Merge Two Sorted Lists]]: 递归选较小的头、`next` 交给子调用、返回自己；迭代用哑节点加尾指针拉拉链 Recursively, pick the smaller head, let the child build its `next`, and return yourself; iteratively, zip with a dummy head and a tail pointer · Easy
  - 🟡 [[Design Linked List|707. 设计链表 Design Linked List]]: 双向链表加双哨兵，详见下方设计题 A doubly linked list with two sentinels; see Design below · Medium
  - 🟡 [[Design Browser History|1472. 设计浏览器历史记录 Design Browser History]]: 双向链表加游标，详见下方设计题 A doubly linked list with a cursor; see Design below · Medium
  - 🟡 [[Merge k Sorted Lists|23. 合并 K 个升序链表 Merge k Sorted Lists]]: 像归并排序一样对半分治，两两用第 21 题合并，O(N log k) Divide and conquer like merge sort, merging pairs with problem 21, O(N log k) · Hard
- 🪟 滑动窗口 Sliding Window:
- 🔍 二分查找 Binary Search:
  - 🟡 [[Guess Number Higher or Lower|374. 猜数字大小 Guess Number Higher or Lower]]: 对 1 到 n 的值域二分，按反馈丢掉一半；注意返回值方向和中点溢出 Binary search the range 1 to n, dropping half on each reply; watch the return value's direction and midpoint overflow · Easy
  - 🟡 [[First Bad Version|278. 第一个错误的版本 First Bad Version]]: 找第一个坏版本，坏的留着、好的排除 Find the first bad version: keep `mid` when it's bad, drop it when it's good · Easy
  - 🟡 [[Koko Eating Bananas|875. 爱吃香蕉的珂珂 Koko Eating Bananas]]: 对答案二分：试一个速度，算总小时数，来得及就试更慢的 Binary search on the answer: try a speed, add up the hours, and go slower if it fits · Medium
- 🌳 树 Trees / DFS / BFS:
- 🕸️ 图 Graphs:
- 🧠 动态规划 Dynamic Programming:
  - 🟡 [[Climbing Stairs|70. 爬楼梯 Climbing Stairs]]: 看最后一步得到 `f(n) = f(n - 1) + f(n - 2)`，用数组记住算过的结果 The last step gives `f(n) = f(n - 1) + f(n - 2)`, and an array remembers computed results · Easy
- 🔢 排序 Sorting:
  - 🟡 [[Insertion Sort|插入排序题 Insertion Sort (NeetCode)]]: 左边有序，新元素向左冒泡，只在 key 严格更大时交换以保持稳定；每轮复制快照 Keep the left part sorted and bubble each new element left, swapping only when the key is strictly greater to stay stable; copy a snapshot each round · Easy
  - 🟡 [[LeetCode 题库/Merge Sort|归并排序题 Merge Sort (NeetCode)]]: 对半拆、递归排、三指针合并，相等取左保证稳定；`subList` 要复制一份 Split in half, sort each half, merge with three pointers, taking the left on ties for stability; copy each `subList` · Medium
  - 🟡 [[LeetCode 题库/Quick Sort|快速排序题 Quick Sort (NeetCode)]]: 取最右边当基准，`left` 指针把小的换到前面，基准换到 `left` 后递归两边；不稳定 Take the right-most pivot, swap smaller keys forward with a `left` pointer, put the pivot at `left` and recurse on both sides; not stable · Medium
  - 🟡 [[Sort Colors|75. 颜色分类 Sort Colors]]: 只有三种值，先计数再按顺序写回，O(n)；一遍扫描用荷兰国旗三指针 Only three values, so count them and write back in order, O(n); for one pass, use the Dutch flag's three pointers · Medium
- 🔙 回溯 Backtracking:
- ⛰️ 堆 Heap / Top-K:
- 🏗️ 设计 Design:
  - 🟡 [[Design Dynamic Array|设计动态数组 Design Dynamic Array]]: `int[]` 加 size、capacity 两个计数器，满了翻倍复制，均摊 O(1) 的 `pushback` An `int[]` with size and capacity counters that doubles when full, for amortized O(1) `pushback` · Easy
  - 🟡 [[Design Singly Linked List|设计单链表 Design Singly Linked List]]: 哑节点加尾指针；`remove` 从哑节点走 index 步停在目标前一个，删尾巴时把 `tail` 退回来 A dummy head plus a tail pointer; `remove` walks index steps from the dummy to stop before the target and moves `tail` back when removing the last node · Easy
  - 🟡 [[Design Linked List|707. 设计链表 Design Linked List]]: 双向链表加头尾两个哨兵，插入删除不用判空；三个按下标的方法共用一个循环，落在尾哨兵上就是追加 A doubly linked list with head and tail sentinels, so inserts and deletes need no null checks; the three index methods share one loop, and landing on the tail sentinel means append · Medium
  - 🟡 [[Design Browser History|1472. 设计浏览器历史记录 Design Browser History]]: `curr` 指着当前页，后退前进沿 `prev` / `next` 走到头就停；`visit` 覆盖 `curr.next`，一行剪掉前进历史 `curr` marks the current page; back and forward walk `prev` / `next` and stop at the ends; `visit` overwrites `curr.next`, cutting off the forward history in one line · Medium

## 🚦 状态说明 Status Legend
- 🔴 todo: 还没做出来 Not solved yet
- 🟡 review: 做出来了但需要复习 Solved, needs review
- 🟢 mastered: 熟练掌握 Mastered
