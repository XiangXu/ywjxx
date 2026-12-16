---
title: "23. 合并 K 个升序链表 Merge k Sorted Lists"
aliases:
  - 合并 K 个升序链表
  - LeetCode 23
  - Merge k Sorted Lists
  - Merge K Sorted Linked Lists
tags:
  - LeetCode
  - Interview-Prep
  - Linked-List
  - Divide-and-Conquer
  - Recursion
  - Hard
difficulty: Hard
pattern: "Divide and Conquer / Pairwise Merge (Merge Sort on Lists)"
link: https://leetcode.com/problems/merge-k-sorted-lists/
status: 🟡 review
created: 2026-12-08
publish: true
last-reviewed: 2026-12-08
---

# 🔀 23. 合并 K 个升序链表 Merge k Sorted Lists

> [!abstract] TL;DR
> 像归并排序一样分治：把 `k` 条链表对半分，递归合并左边一半和右边一半，最后用 [[Merge Two Sorted Lists|21. 合并两个有序链表 Merge Two Sorted Lists]] 的方法合并两条结果。一共 log k 层，每层处理全部 N 个节点。
> Divide and conquer like merge sort: split the `k` lists in half, recursively merge each half, then merge the two results the way [[Merge Two Sorted Lists|21. 合并两个有序链表 Merge Two Sorted Lists]] does. There are log k levels and each level touches all N nodes. ⏱️ O(N log k) · 🗄️ O(log k)

## 1. 📋 题目 Problem

给定 `k` 条链表组成的数组 `lists`，每条都按升序排好。把它们合并成一条升序链表并返回。
Given an array `lists` of `k` linked lists, each sorted in ascending order, merge them into one sorted linked list and return it.

| 输入 Input | 输出 Output |
| --- | --- |
| `[[1,2,4],[1,3,5],[3,6]]` | `[1,1,2,3,3,4,5,6]` |
| `[]` | `[]` |
| `[[]]` | `[]` |

约束 Constraints: 0 ≤ `lists.length` ≤ 10⁴, 0 ≤ `lists[i].length` ≤ 500, -10⁴ ≤ `lists[i][j]` ≤ 10⁴, total nodes ≤ 10⁴.

## 2. 💡 思路 Intuition

- **关键观察 Key insight:** 一条一条往结果上合并，前面的节点会被反复扫描；两两配对合并时，每个节点每层只被扫一次，层数只有 log k。
  Merging lists into the result one at a time rescans the early nodes again and again; merging in pairs touches each node once per level, and there are only log k levels.
- **套路 Pattern:** 把每条链表当成归并排序里的一个元素，合并步骤就是第 21 题。
  Treat each list as one element of a merge sort; the merge step is problem 21.

下面 N 是节点总数，k 是链表条数。
Below, N is the total number of nodes and k is the number of lists.

## 3. 🐢 暴力解 Brute Force

- **收集后排序 Collect and sort:** 把所有值放进数组，排序，再建一条新链表。
  Copy all values into an array, sort it, and build a new list. ⏱️ O(N log N) · 🗄️ O(N)
- **逐条合并 One by one:** 结果依次和第 1、2……k 条合并。每条长 n 时，第 i 次合并要扫约 i·n 个节点，总共约 n·k²/2。
  Merge the result with list 1, 2, …, k in turn. With lists of length n, merge i scans about i·n nodes, about n·k²/2 in total. ⏱️ O(kN) · 🗄️ O(1)

## 4. 🚀 最优解 Optimal Solution

我的解法 (My solution, Java):

```java
// ListNode {int val; ListNode next;} 由题目提供 ListNode is provided by the problem
class Solution {
    public ListNode mergeKLists(ListNode[] lists) {
        if (lists == null || lists.length == 0) {      // 没有链表 no lists at all
            return null;
        }

        return divide(lists, 0, lists.length - 1);
    }

    private ListNode divide(ListNode[] lists, int s, int e) {   // 闭区间 inclusive [s, e]
        if (e - s <= 0) {
            // 只剩下一个数组了 only one list left
            return lists[s];
        }
        int m = s + (e - s) / 2;                       // 防溢出 avoids overflow
        ListNode left = divide(lists, s, m);           // 合并左半 merge the left half
        ListNode right = divide(lists, m + 1, e);      // 合并右半 merge the right half
        return mergeTwo(left, right);                  // 就是第 21 题 this is problem 21
    }

    private ListNode mergeTwo(ListNode left, ListNode right) {
        ListNode dummyHead = new ListNode(0);          // 哑节点 dummy head
        ListNode curr = dummyHead;                     // 结果的尾巴 tail of the result
        while (left != null && right != null) {
            if (left.val < right.val) {
                curr.next = left;
                left = left.next;
            }
            else {
                curr.next = right;
                right = right.next;
            }
            curr = curr.next;
        }

        curr.next = (left != null) ? left : right;     // 直接接上剩下的 attach the rest as is

        return dummyHead.next;
    }
}
```

- ⏱️ Time: O(N log k)：递归树有 ⌈log₂ k⌉ 层，每层的合并加起来处理 N 个节点
  The recursion tree has ⌈log₂ k⌉ levels, and the merges on each level touch N nodes in total
- 🗄️ Space: O(log k)：只有递归栈；合并只改 `next` 指针，不新建节点
  Only the recursion stack; merging just relinks `next` pointers and creates no new nodes

> [!example] 走一遍 Trace: `[[1,2,4],[1,3,5],[3,6]]`
>
> | 调用 Call | 结果 Result |
> | --- | --- |
> | `divide(0, 1)` → `mergeTwo([1,2,4], [1,3,5])` | `[1,1,2,3,4,5]` |
> | `divide(2, 2)` | `[3,6]` |
> | `divide(0, 2)` → `mergeTwo([1,1,2,3,4,5], [3,6])` | `[1,1,2,3,3,4,5,6]` |
>
> 第一次合并时两个 1 相等，`1 < 1` 不成立，先取右边的 1。
> In the first merge the two 1s tie; `1 < 1` is false, so the right 1 goes first.

> [!note] 其他写法 Alternatives
> **最小堆 Min-heap:** 把每条链表的头放进 `PriorityQueue`，每次弹出最小的接到结果上，再把它的 `next` 放回去。同样 O(N log k)，空间 O(k)，面试里也很常见。
> Put each list's head into a `PriorityQueue`, poll the smallest onto the result, and offer its `next` back. Also O(N log k), with O(k) space, and just as common in interviews.
>
> ```java
> PriorityQueue<ListNode> pq = new PriorityQueue<>((a, b) -> Integer.compare(a.val, b.val));
> for (ListNode head : lists) {
>     if (head != null) pq.offer(head);          // 跳过空链表 skip empty lists
> }
> ListNode dummy = new ListNode(0), tail = dummy;
> while (!pq.isEmpty()) {
>     ListNode node = pq.poll();                 // 当前最小 current smallest
>     tail.next = node;
>     tail = node;
>     if (node.next != null) pq.offer(node.next);
> }
> return dummy.next;
> ```
>
> **自底向上 Bottom-up:** 按间隔 1、2、4…… 把 `lists[i]` 和 `lists[i + interval]` 合并，不用递归，额外空间 O(1)。
> Merge `lists[i]` with `lists[i + interval]` for intervals 1, 2, 4, …, with no recursion and O(1) extra space.

## 5. ⚠️ 易错点 Edge Cases & Pitfalls

- [x] 空数组 Empty array: `lists = []` 时 `lists.length - 1 = -1`，必须先判断 → for `lists = []`, `lists.length - 1 = -1`, so check it first
- [x] 空链表 Empty lists: `[[]]` 里 `lists[0]` 是 `null`，`mergeTwo` 也能处理空指针 → in `[[]]`, `lists[0]` is `null`, and `mergeTwo` handles `null` too
- [x] 不用收尾循环 No cleanup loop: 链表剩下的部分整段接上就行，不像数组要一个个拷 → attach the rest of a list in one step, unlike arrays where you copy element by element
- [x] 别逐条合并 Don't merge one by one: 看起来也对，但是 O(kN)，k 大时会超时 → it looks right but is O(kN) and times out for large k
- [x] 相等时取右 Ties go right: `<` 让相等时先取右边；对 `int` 没区别，要稳定就用 `<=` 比较 → `<` takes the right node on ties; it doesn't matter for `int`s, but use `<=` for a stable merge
- [x] 最小堆比较器 Heap comparator: 用 `Integer.compare(a.val, b.val)`，别用 `a.val - b.val`，数值大时会溢出（本题范围小，但这是坏习惯）→ use `Integer.compare(a.val, b.val)`, not `a.val - b.val`, which can overflow for large values (the range here is small, but it's a bad habit)

## 6. 🔁 进阶 Follow-ups

| 题目 Problem | 和本题的关系 Connection |
| --- | --- |
| [[Merge Two Sorted Lists\|21. 合并两个有序链表 Merge Two Sorted Lists]] | 本题的合并步骤 the merge step used here |
| [[Merge Sorted Array\|88. 合并两个有序数组 Merge Sorted Array]] | 数组版的两路合并 the two-way merge on arrays |
| 148. Sort List | 链表归并排序，先拆再合并 merge sort on one list: split, then merge |
| 378. Kth Smallest Element in a Sorted Matrix | 多路合并加最小堆 a k-way merge with a min-heap |
| 外部排序 External sorting | 磁盘上的多路合并 a k-way merge on disk |

## 7. ❓ 复习题 Review Questions

**Q1.** 为什么分治是 O(N log k)，逐条合并是 O(kN)？ Why is divide and conquer O(N log k) but one-by-one merging O(kN)?

> [!success]- 答案 Answer
> 分治时递归树有 log k 层，每个节点每层只被合并一次，所以是 N × log k。逐条合并时结果越来越长，前面的节点在之后的每次合并里都被重新扫描，最多被扫 k 次。
> With divide and conquer the recursion tree has log k levels and each node is merged once per level, so N × log k. Merging one by one grows the result, and early nodes are rescanned in every later merge, up to k times.

**Q2.** 分治和最小堆怎么选？ Divide and conquer or a min-heap?

> [!success]- 答案 Answer
> 时间都是 O(N log k)。分治只要 O(log k) 栈空间，代码复用第 21 题；最小堆要 O(k) 空间，但适合链表是流式到来、不能先全部拿到的情况。
> Both are O(N log k). Divide and conquer needs only an O(log k) stack and reuses problem 21; the heap needs O(k) space but fits streaming input, where you can't see all the lists up front.

**Q3.** 空间为什么是 O(log k) 而不是 O(N)？ Why is the space O(log k), not O(N)?

> [!success]- 答案 Answer
> 合并只改 `next` 指针，不新建节点也不用临时数组，所以只剩递归栈，深度是 log k。这也是链表版归并比数组版省空间的原因。
> Merging only relinks `next` pointers, with no new nodes or buffers, so only the recursion stack remains, log k deep. That's also why merging lists needs less space than merging arrays.

## 8. 🔗 相关题目 Related

- [[📌 LeetCode 总览]]
- 🧠 概念 Concepts: [[链表 Linked List|链表 Linked List]]（哑节点拼结果，剩余部分整段接上 a dummy head builds the result; attach the rest in one step） · [[归并排序 Merge Sort|归并排序 Merge Sort]]（把每条链表当成一个元素做归并 merge sort with each list as one element） · [[递归 Recursion|递归 Recursion]]（两分支分治 two-branch divide and conquer） · [[双指针 Two Pointers|双指针 Two Pointers]]（合并时两条链表各一个指针 one pointer per list in the merge） · [[复杂度分析 Big-O|复杂度分析 Big-O]]（对比 O(N log k) 和 O(kN) Compare O(N log k) with O(kN)）
- 上一题 Previous: [[Merge Sorted Array|88. 合并两个有序数组 Merge Sorted Array]]（两路合并 two-way merge）
- 下一题 Next: [[LeetCode 题库/Quick Sort|快速排序题 Quick Sort (NeetCode)]]（另一种分治排序：先分区再递归，不用合并 the other divide-and-conquer sort: partition, then recurse, with no merge）

## 9. 🔁 复习记录 Review Log

| 📅 Date | ⏱️ Time spent | ✅ Solved alone? | 📝 Notes |
| --- | --- | --- | --- |
| 2026-12-08 |  | ✅ | 像归并排序一样两两合并，O(N log k) Merge in pairs like merge sort, O(N log k) |
