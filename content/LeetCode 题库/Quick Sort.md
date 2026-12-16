---
title: "快速排序题 Quick Sort (NeetCode)"
aliases:
  - NeetCode Quick Sort
tags:
  - LeetCode
  - Interview-Prep
  - Sorting
  - Divide-and-Conquer
  - Recursion
  - Medium
difficulty: Medium
pattern: "Sorting / Quick Sort (Lomuto, Unstable)"
link: https://neetcode.io/problems/quick-sort
status: 🟡 review
created: 2026-12-12
publish: true
last-reviewed: 2026-12-12
---

# 🧩 快速排序题 Quick Sort (NeetCode)

> [!abstract] TL;DR
> 取最右边的元素当基准，用 `left` 指针把 key 比它小的换到左边，最后把基准换到 `left`，它就到了最终位置，再递归排两边。不稳定：基准归位那一步是远距离交换。
> Take the right-most element as the pivot, use a `left` pointer to swap smaller keys to the front, then swap the pivot into `left`, its final spot, and recurse on both sides. Not stable: the pivot swap is a long-distance swap. ⏱️ O(n log n) average, O(n²) worst · 🗄️ O(log n) average, O(n) worst

## 1. 📋 题目 Problem

对一组 `(int key, String value)` 键值对按 `key` 做快速排序。每次分区都取**最右边**的元素当基准，key 小于基准的放左边，大于等于基准的放右边。结果不要求稳定，判题按这个分区规则算出的顺序比对。
Sort a list of `(int key, String value)` pairs by `key` with quicksort. Each partition uses the **right-most** element as the pivot; keys less than the pivot go left, keys greater than or equal go right. The result needn't be stable, and the grader expects the exact order these rules produce.

| 输入 Input | 输出 Output |
| --- | --- |
| `[(3,cat),(2,dog),(3,bird)]` | `[(2,dog),(3,bird),(3,cat)]` |
| `[(5,apple),(9,banana),(9,cherry),(1,date),(9,elderberry)]` | `[(1,date),(5,apple),(9,elderberry),(9,cherry),(9,banana)]` |

约束 Constraints: 0 ≤ `pairs.length` ≤ 100.

## 2. 💡 思路 Intuition

- **关键观察 Key insight:** 分区之后，基准左边都比它小、右边都不比它小，所以基准已经在最终位置，以后不用再动；两边各自排好，整体就排好了，不需要合并。
  After partitioning, everything left of the pivot is smaller and everything right is not, so the pivot is already final; sort each side and the whole list is sorted, with no merge step.
- **套路 Pattern:** 分治（分区、递归两边），分区用 Lomuto 读写指针：`i` 读，`left` 写。
  Divide and conquer (partition, recurse on both sides), with a Lomuto read/write partition: `i` reads, `left` writes.

## 3. 🐢 暴力解 Brute Force

`pairs.sort(Comparator.comparingInt(p -> p.key))` 一行就能排好，但它是稳定的 TimSort，相同 key 的顺序和题目要求的不一样（例 1 会得到 `cat` 在 `bird` 前面），判题不通过。这题必须按规定的分区规则自己实现。
`pairs.sort(Comparator.comparingInt(p -> p.key))` sorts in one line, but it's the stable TimSort, so equal keys come out in a different order from the expected one (example 1 would put `cat` before `bird`) and the grader rejects it. You have to implement the specified partition yourself.

## 4. 🚀 最优解 Optimal Solution

我的解法 (My solution, Java):

```java
// Pair {int key; String value} 由题目提供 Pair is provided by the problem
class Solution {
    public List<Pair> quickSort(List<Pair> pairs) {
        quickSortHelper(pairs, 0, pairs.size() - 1);
        return pairs;                                   // 原地排好的同一个列表 the same list, sorted in place
    }

    private void quickSortHelper(List<Pair> arr, int s, int e) {    // 闭区间 inclusive [s, e]
        if (e - s + 1 <= 1) {                           // 0 或 1 个元素 0 or 1 element
            return;
        }

        Pair pivot = arr.get(e); // pivot is the last element
        int left = s; // pointer for the left side

        // Partition: elements smaller than pivot on the left side
        for (int i = s; i < e; i++) {
            if (arr.get(i).key < pivot.key) {           // 严格小于，相等的留在右边 strictly less; ties stay right
                Pair temp = arr.get(left);
                arr.set(left, arr.get(i));
                arr.set(i, temp);
                left++;
            }
        }

        // Move pivot in-between left & right sides
        arr.set(e, arr.get(left));
        arr.set(left, pivot);

        // quick sort left side
        quickSortHelper(arr, s, left - 1);
        // quick sort right side
        quickSortHelper(arr, left + 1, e);
    }
}
```

- ⏱️ Time: 平均 O(n log n)，最坏 O(n²)：基准固定取最右边，有序输入或全部 key 相等时每次只剥掉一个元素
  O(n log n) on average, O(n²) in the worst case: with a fixed right-most pivot, sorted input or all-equal keys peel off one element per call
- 🗄️ Space: 原地分区 O(1)，递归栈平均 O(log n)、最坏 O(n)
  O(1) for the in-place partition; the recursion stack is O(log n) on average and O(n) in the worst case

> [!example] 走一遍 Trace: `[(5,apple),(9,banana),(9,cherry),(1,date),(9,elderberry)]`
>
> | 调用 Call | 基准 Pivot | 过程 What happens | 结果 Result |
> | --- | --- | --- | --- |
> | `[0, 4]` | `(9,elderberry)` | `5 < 9` 留在 0；`1 < 9` 和下标 1 交换；`left = 2` `5 < 9` stays at 0; `1 < 9` swaps into index 1; `left = 2` | `[5a,1d,9c,9b,9e]` |
> | 基准归位 Pivot swap | `(9,elderberry)` | `arr[2]` 的 `9c` 换到末尾，基准放到下标 2 `9c` at `arr[2]` moves to the end; the pivot goes to index 2 | `[5a,1d,9e,9b,9c]` |
> | `[0, 1]` | `(1,date)` | `5` 不小于 1，`left = 0`，交换 `5` isn't less than 1, `left = 0`, swap | `[1d,5a,9e,9b,9c]` |
> | `[3, 4]` | `(9,cherry)` | `9` 不小于 9，`left = 3`，交换 `9` isn't less than 9, `left = 3`, swap | `[1d,5a,9e,9c,9b]` |
>
> 三个 9 的顺序从 banana、cherry、elderberry 变成 elderberry、cherry、banana：每次基准归位都把 `arr[left]` 远距离换到末尾，所以不稳定。
> The three 9s go from banana, cherry, elderberry to elderberry, cherry, banana: each pivot swap moves `arr[left]` far away to the end, which is why the sort isn't stable.

> [!note] 其他写法 Alternatives
> **随机基准 Random pivot:** 先把 `[s, e]` 中随机一个元素换到末尾再取基准，任何输入的期望时间都是 O(n log n)（见 [[快速排序 Quick Sort|快速排序 Quick Sort]] 的提示框）。但这题规定了取最右边，改了顺序就对不上，只能在 912 这类题里用。
> Swap a random element of `[s, e]` to the end before reading the pivot, and every input runs in expected O(n log n) (see the tip in [[快速排序 Quick Sort|快速排序 Quick Sort]]). This problem fixes the right-most pivot, though, so the output would no longer match; use it on problems like 912.
>
> **跳过自己和自己交换 Skip self-swaps:** `i == left` 时交换没有意义，可以加 `if (i != left)`，或抽一个 `swap(arr, i, j)` 方法，用 `Collections.swap(arr, left, i)` 也行。
> When `i == left` the swap does nothing; add `if (i != left)`, or factor out a `swap(arr, i, j)` helper, or just call `Collections.swap(arr, left, i)`.
>
> **三路分区 Three-way partition:** key 重复很多时分成 `< | == | >` 三段，等于基准的整段不再递归，全相等的输入也是 O(n)。同样会改变输出顺序，这题不能用。
> With many duplicate keys, split into `< | == | >` and skip the whole `==` block, so all-equal input is O(n). It also changes the output order, so it doesn't fit this problem.

## 5. ⚠️ 易错点 Edge Cases & Pitfalls

- [x] 严格小于 Strictly less: 必须写 `<`，写成 `<=` 时相同 key 会去左边，输出顺序和题目要求的不一样 → it must be `<`; with `<=` equal keys go left and the order no longer matches the expected output
- [x] 空输入 Empty input: `size() - 1 = -1`，出口条件 `e - s + 1 <= 1` 直接返回 → `size() - 1 = -1`, and the base case `e - s + 1 <= 1` returns at once
- [x] 空区间 Empty side: 基准是最小或最大值时，`left - 1 < s` 或 `left + 1 > e`，出口条件同样覆盖 → when the pivot is the min or max, `left - 1 < s` or `left + 1 > e`, and the same base case covers it
- [x] 递归不含基准 Exclude the pivot: 递归 `[s, left - 1]` 和 `[left + 1, e]`；包含 `left` 时区间可能不缩小，无限递归 → recurse on `[s, left - 1]` and `[left + 1, e]`; including `left` can leave a range unchanged and recurse forever
- [x] 先存基准 Save the pivot first: `pivot` 存的是对象引用，归位时先 `arr.set(e, arr.get(left))` 再 `arr.set(left, pivot)`，顺序反了会丢元素 → `pivot` holds the object, so do `arr.set(e, arr.get(left))` before `arr.set(left, pivot)`; the other order loses an element
- [x] 退化 Degenerate input: 已经有序或 key 全相等时是 O(n²)，递归深度 n；这题 n ≤ 100 没问题，n 很大时会超时甚至栈溢出 → sorted or all-equal input is O(n²) with recursion depth n; fine for n ≤ 100, but large inputs time out or overflow the stack
- [x] `List` 的类型 The `List` type: `get` / `set` 在 `ArrayList` 上是 O(1)，传进来的若是 `LinkedList` 就是 O(n)，整体变慢一个量级 → `get` / `set` are O(1) on an `ArrayList` but O(n) on a `LinkedList`, which makes the whole sort an order slower
- [x] 会修改输入 Mutates the input: 返回的就是传进来的那个列表 → the returned list is the `pairs` that was passed in

## 6. 🔁 进阶 Follow-ups

| 题目 Problem | 和本题的关系 Connection |
| --- | --- |
| [[LeetCode 题库/Merge Sort\|归并排序题 Merge Sort (NeetCode)]] | 同样的键值对，稳定、最坏 O(n log n)，但要 O(n) 空间 the same pairs, stable and worst-case O(n log n), but O(n) space |
| 912. Sort an Array | 同样的快排用在 `int[]` 上，固定基准会超时，要随机基准 the same quicksort on an `int[]`; a fixed pivot times out, so randomize |
| [[Sort Colors\|75. 颜色分类 Sort Colors]] | 只用分区，三路分区一次扫描 just the partition, a three-way one in one pass |
| 215. Kth Largest Element in an Array | 快速选择：分区后只递归一边，平均 O(n) quickselect: recurse into one side only, O(n) on average |
| 905. Sort Array By Parity | 一次分区，偶数在前 a single partition with evens first |

## 7. ❓ 复习题 Review Questions

**Q1.** 为什么分区之后基准就在最终位置？ Why is the pivot in its final position after partitioning?

> [!success]- 答案 Answer
> 分区后它左边的 key 都比它小，右边的都不比它小。排好序后比它小的元素个数正好是 `left - s`，所以它在排序结果里也在下标 `left`，以后的递归都不会碰它。
> Everything to its left is smaller and everything to its right is not. Exactly `left - s` elements are smaller, so it sits at index `left` in the sorted result too, and later calls never touch it.

**Q2.** 为什么这个快排不稳定？用例 2 说明。 Why is this quicksort unstable? Use example 2.

> [!success]- 答案 Answer
> 基准归位时把 `arr[left]` 远距离换到区间末尾，跳过了和它相等的元素。例 2 第一次分区后 `9c` 被换到末尾、`9e` 换到前面，最后三个 9 的顺序完全反过来。
> The pivot swap moves `arr[left]` to the end of the range, jumping past equal elements. In example 2, the first partition moves `9c` to the end and `9e` forward, and the three 9s end up fully reversed.

**Q3.** 什么输入会让这段代码变成 O(n²)？怎么改？ What input makes this code O(n²), and how would you fix it?

> [!success]- 答案 Answer
> 已经有序（或逆序）的输入，以及 key 全相等的输入：基准每次都是最值（或全等时所有元素都去右边），每层只少一个元素。随机选基准解决有序输入，三路分区解决大量重复；但这题规定了取最右边，只能在其他题里这么改。
> Sorted (or reverse-sorted) input, and input where every key is equal: each pivot is an extreme (or, with all-equal keys, everything goes right), so each level removes only one element. A random pivot fixes sorted input and a three-way partition fixes duplicates, but this problem mandates the right-most pivot, so save those for other problems.

**Q4.** 快排和归并排序各适合什么场景？ When would you pick quicksort over merge sort, and vice versa?

> [!success]- 答案 Answer
> 数组、只要平均快、不要求稳定时用快排：原地、缓存友好、常数小。要稳定、要保证最坏 O(n log n)、给链表排序时用归并。Java 的 `Arrays.sort` 也是这么分的：基本类型数组用双轴快排，对象用稳定的 TimSort。
> Use quicksort on arrays when average speed matters and stability doesn't: it's in place, cache-friendly and has small constants. Use merge sort for stability, a guaranteed O(n log n), or linked lists. Java's `Arrays.sort` splits the same way: dual-pivot quicksort for primitive arrays, the stable TimSort for objects.

## 8. 🔗 相关题目 Related

- [[📌 LeetCode 总览]]
- 🧠 概念 Concepts: [[快速排序 Quick Sort|快速排序 Quick Sort]]（Lomuto 分区，取最后一个当基准 Lomuto partition with the last element as the pivot） · [[递归 Recursion|递归 Recursion]]（两分支递归，分区在两个调用之前 two-branch recursion, partitioning before both calls） · [[双指针 Two Pointers|双指针 Two Pointers]]（`i` 读、`left` 写的同向指针 same-direction pointers: `i` reads, `left` writes） · [[数组 Array|数组 Array]]（`ArrayList` 按下标原地交换 in-place index swaps on an `ArrayList`） · [[复杂度分析 Big-O|复杂度分析 Big-O]]（平均 O(n log n)，最坏 O(n²) average O(n log n), worst O(n²)）
- 上一题 Previous: [[Merge k Sorted Lists|23. 合并 K 个升序链表 Merge k Sorted Lists]]（归并式的分治 merge-style divide and conquer）
- 下一题 Next: [[Sort Colors|75. 颜色分类 Sort Colors]]（计数写回，或三路分区一次扫完 count and write back, or a one-pass three-way partition）

## 9. 🔁 复习记录 Review Log

| 📅 Date | ⏱️ Time spent | ✅ Solved alone? | 📝 Notes |
| --- | --- | --- | --- |
| 2026-12-12 |  | ✅ | 分区用 `<`，基准换到 `left` 后递归两边，不含基准 Partition with `<`, swap the pivot into `left`, then recurse on both sides without it |
