---
title: "归并排序题 Merge Sort (NeetCode)"
aliases:
  - NeetCode Merge Sort
tags:
  - LeetCode
  - Interview-Prep
  - Sorting
  - Divide-and-Conquer
  - Recursion
  - Medium
difficulty: Medium
pattern: "Sorting / Merge Sort (Stable)"
link: https://neetcode.io/problems/merge-sort
status: 🟡 review
created: 2026-12-08
publish: true
last-reviewed: 2026-12-08
---

# 🧩 归并排序题 Merge Sort (NeetCode)

> [!abstract] TL;DR
> 对半拆到只剩一个元素，递归排好两半，再用三个指针 `i`、`j`、`k` 合并。合并时相等取左（`<=`），所以排序是稳定的。
> Split in half down to single elements, sort both halves recursively, then merge with three pointers `i`, `j`, `k`. Ties take the left element (`<=`), so the sort is stable. ⏱️ O(n log n) · 🗄️ O(n)

## 1. 📋 题目 Problem

对一组 `(int key, String value)` 键值对按 `key` 做归并排序，必须稳定（key 相同的元素保持原来的相对顺序），返回排好序的列表。
Sort a list of `(int key, String value)` pairs by `key` with merge sort. It must be stable (equal keys keep their relative order). Return the sorted list.

| 输入 Input | 输出 Output |
| --- | --- |
| `[(5,apple),(2,banana),(9,cherry),(1,date),(9,elderberry)]` | `[(1,date),(2,banana),(5,apple),(9,cherry),(9,elderberry)]` |
| `[(3,cat),(2,dog),(3,bird)]` | `[(2,dog),(3,cat),(3,bird)]` |

约束 Constraints: 0 ≤ `pairs.length` ≤ 100.

## 2. 💡 思路 Intuition

- **关键观察 Key insight:** 一个元素天然有序；两个有序段可以用双指针在线性时间内合并成一个有序段。
  A single element is already sorted, and two sorted runs can be merged into one in linear time with two pointers.
- **套路 Pattern:** 分治（拆、治、合），合并时 `<=` 保证稳定。
  Divide and conquer (split, sort, merge), with `<=` in the merge for stability.

## 3. 🐢 暴力解 Brute Force

用库函数一行搞定：`pairs.sort(Comparator.comparingInt(p -> p.key))`。`List.sort` 底层是 TimSort，本身就稳定，O(n log n)。但题目要的是自己实现归并排序。
One library line does it: `pairs.sort(Comparator.comparingInt(p -> p.key))`. `List.sort` uses TimSort, which is already stable and O(n log n). The task, though, is to implement merge sort yourself.

## 4. 🚀 最优解 Optimal Solution

我的解法 (My solution, Java):

```java
// Pair {int key; String value} 由题目提供 Pair is provided by the problem
class Solution {
    public List<Pair> mergeSort(List<Pair> pairs) {
        mergeSortHelper(0, pairs.size() - 1, pairs);
        return pairs;                                   // 原地排好的同一个列表 the same list, sorted in place
    }

    private void mergeSortHelper(int s, int e, List<Pair> pairs) {   // 闭区间 inclusive [s, e]
        if (e - s + 1 <= 1) {                           // 0 或 1 个元素 0 or 1 element
            return;
        }
        int m = s + (e - s) / 2;                        // 防溢出 avoids overflow
        mergeSortHelper(s, m, pairs);                   // 排左半 sort the left half
        mergeSortHelper(m + 1, e, pairs);               // 排右半 sort the right half
        merge(s, m, e, pairs);                          // 两半都返回后才合并 merge after both return
    }

    private void merge(int s, int m, int e, List<Pair> pairs) {
        // 复制两半，subList 只是视图 copy both halves; subList is only a view
        List<Pair> left = new ArrayList<>(pairs.subList(s, m + 1));
        List<Pair> right = new ArrayList<>(pairs.subList(m + 1, e + 1));

        int i = 0; // index for left
        int j = 0; // index for right
        int k = s; // index for pairs

        while (i < left.size() && j < right.size()) {
            if (left.get(i).key <= right.get(j).key) {  // <= 相等取左，保证稳定 tie → left keeps it stable
                pairs.set(k, left.get(i));
                i++;
            } else {
                pairs.set(k, right.get(j));
                j++;
            }
            k++;
        }

        while (i < left.size()) {                       // 左边剩下的 rest of the left
            pairs.set(k, left.get(i));
            i++;
            k++;
        }

        while (j < right.size()) {                      // 右边剩下的 rest of the right
            pairs.set(k, right.get(j));
            j++;
            k++;
        }
    }
}
```

- ⏱️ Time: O(n log n)：一共 log n 层，每层的合并加起来处理 n 个元素
  There are log n levels, and the merges on each level touch n elements in total
- 🗄️ Space: O(n)：同一时刻只有一次合并的 `left` / `right` 活着，加上 O(log n) 的递归栈
  Only one merge's `left` / `right` copies are live at a time, plus an O(log n) recursion stack

> [!example] 走一遍 Trace: `[(3,cat),(2,dog),(3,bird)]`
>
> | 步骤 Step | 区间 Range | 左 Left | 右 Right | 结果 Result |
> | --- | --- | --- | --- | --- |
> | ① | `[0, 1]` | `[(3,cat)]` | `[(2,dog)]` | `[(2,dog),(3,cat)]` |
> | ② | `[2, 2]` | 单个元素 single | 无 none | `[(3,bird)]` |
> | ③ | `[0, 2]` | `[(2,dog),(3,cat)]` | `[(3,bird)]` | `[(2,dog),(3,cat),(3,bird)]` |
>
> 第三步比较 `3 <= 3` 成立，相等取左，所以 cat 留在 bird 前面。
> In step ③, `3 <= 3` holds, so the tie goes left and cat stays ahead of bird.

> [!note] 其他写法 Alternatives
> **只分配一次 One buffer:** 每次合并都 `new ArrayList` 会产生很多临时对象。可以在外面建一个 `Pair[] tmp` 传下去，合并进 `tmp` 再拷回（见 [[归并排序 Merge Sort|归并排序 Merge Sort]] 的模板）。
> Each merge allocates two new `ArrayList`s. Instead, create one `Pair[] tmp` up front, pass it down, merge into it and copy back (see the template in [[归并排序 Merge Sort|归并排序 Merge Sort]]).
>
> **自底向上 Bottom-up:** 不用递归，按宽度 1、2、4…… 两两合并。
> No recursion: merge runs of width 1, 2, 4, … pairwise.

## 5. ⚠️ 易错点 Edge Cases & Pitfalls

- [x] 稳定性 Stability: 必须写 `<=`，写成 `<` 时相同 key 会先取右边的 → it must be `<=`; with `<` equal keys take the right element first
- [x] 复制子列表 Copy the sublists: `subList` 只是原列表的视图，不复制的话 `pairs.set` 会覆盖还没读到的元素 → `subList` is a view of `pairs`, so without copying, `pairs.set` overwrites elements that haven't been read yet
- [x] 空输入 Empty input: `size() - 1 = -1`，出口条件 `e - s + 1 <= 1` 直接返回 → `size() - 1 = -1`, and the base case `e - s + 1 <= 1` returns at once
- [x] 剩余元素 Leftovers: 两个收尾的 `while` 都要写，只会执行其中一个 → write both trailing `while` loops; only one of them runs
- [x] 中点 Midpoint: `s + (e - s) / 2` 避免 `s + e` 溢出 → `s + (e - s) / 2` avoids overflowing `s + e`
- [x] 会修改输入 Mutates the input: 返回的就是传进来的那个列表 → the returned list is the `pairs` that was passed in

## 6. 🔁 进阶 Follow-ups

| 题目 Problem | 和本题的关系 Connection |
| --- | --- |
| [[Merge Sorted Array\|88. 合并两个有序数组 Merge Sorted Array]] | 只有合并这一步，从后往前、不用额外空间 just the merge step, from the back with no extra space |
| [[Merge Two Sorted Lists\|21. 合并两个有序链表 Merge Two Sorted Lists]] | 链表版的合并 the merge step on linked lists |
| 912. Sort an Array | 同样的归并排序，用在 `int[]` 上 the same merge sort on an `int[]` |
| 148. Sort List | 链表归并排序，快慢指针找中点 merge sort on a linked list, split with fast/slow pointers |
| 315. Count of Smaller Numbers After Self | 合并时顺便计数 count during the merge (Hard) |

## 7. ❓ 复习题 Review Questions

**Q1.** 为什么 `<=` 能保证稳定？ Why does `<=` make the sort stable?

> [!success]- 答案 Answer
> 左半的元素原来就在右半前面。key 相等时取左边的，相同 key 的元素就保持原来的先后顺序，比如例 2 里 `(3,cat)` 一直在 `(3,bird)` 前面。
> Elements in the left half originally came before those in the right half. Taking the left one on ties keeps equal keys in their original order, e.g. `(3,cat)` stays ahead of `(3,bird)` in example 2.

**Q2.** 为什么要 `new ArrayList<>(pairs.subList(...))`，不能直接用 `subList`？ Why `new ArrayList<>(pairs.subList(...))` instead of using `subList` directly?

> [!success]- 答案 Answer
> `subList` 返回的是原列表的视图，不是副本。合并时 `pairs.set(k, ...)` 会改掉视图里还没读的元素，结果出现重复、丢元素。
> `subList` returns a view of the original list, not a copy. While merging, `pairs.set(k, ...)` would overwrite elements in the view that haven't been read yet, duplicating some and losing others.

**Q3.** 时间和空间复杂度分别是多少？ What are the time and space complexities?

> [!success]- 答案 Answer
> 时间 O(n log n)：log n 层，每层 O(n)。空间 O(n)：每次合并的临时列表在返回后就能回收，同一时刻最多 n 个元素，再加 O(log n) 的递归栈。
> Time O(n log n): log n levels at O(n) each. Space O(n): each merge's temp lists can be collected once it returns, so at most n elements are buffered at once, plus an O(log n) recursion stack.

## 8. 🔗 相关题目 Related

- [[📌 LeetCode 总览]]
- 🧠 概念 Concepts: [[归并排序 Merge Sort|归并排序 Merge Sort]]（拆、治、合 split, sort, merge） · [[递归 Recursion|递归 Recursion]]（两分支递归，合并在两个调用之后 two-branch recursion, merging after both calls） · [[双指针 Two Pointers|双指针 Two Pointers]]（合并时两半各一个指针 one pointer per half in the merge） · [[数组 Array|数组 Array]]（`ArrayList` 按下标读写 `ArrayList` index reads and writes） · [[复杂度分析 Big-O|复杂度分析 Big-O]]（典型的 O(n log n) the classic O(n log n)）
- 上一题 Previous: [[Insertion Sort|插入排序题 Insertion Sort (NeetCode)]]（同样的键值对，换成 O(n log n) 的稳定排序 the same pairs, now with an O(n log n) stable sort）
- 下一题 Next: [[Merge Sorted Array|88. 合并两个有序数组 Merge Sorted Array]]（只做合并，从后往前 just the merge, from the back）

## 9. 🔁 复习记录 Review Log

| 📅 Date | ⏱️ Time spent | ✅ Solved alone? | 📝 Notes |
| --- | --- | --- | --- |
| 2026-12-08 |  | ✅ | `<=` 保证稳定，`subList` 要复制一份 `<=` keeps it stable; copy the `subList` |
