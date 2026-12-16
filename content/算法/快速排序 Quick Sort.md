---
title: "快速排序 Quick Sort"
aliases:
  - 快速排序
  - 快排
  - Quick Sort
  - Quicksort
  - 分区 Partition
  - 快速选择 Quickselect
tags:
  - DSA
  - Algorithms
  - Sorting
  - Divide-and-Conquer
  - Interview-Prep
created: 2026-12-12
publish: true
---

# ⚡ 快速排序 Quick Sort

> [!abstract] TL;DR
> **分治**：选一个**基准 pivot**，把数组**分区**成“比它小 | 它 | 比它大”，基准就落在最终位置，再递归排两边。平均 O(n log n)、原地、缓存友好，但**最坏 O(n²)** 且**不稳定**，所以要**随机选基准**。
> **Divide and conquer:** pick a **pivot**, **partition** the array into "smaller | pivot | larger" so the pivot lands in its final spot, then recurse on both sides. Average O(n log n), in place and cache-friendly, but **worst case O(n²)** and **not stable**, so **pick the pivot at random**.

## 1. 🎯 核心概念 Overview

- **分区 Partition:** 选基准，一次扫描把小的放左边、大的放右边，基准放到中间。所有真正的工作都在分区里。
  Pick a pivot and, in one scan, move smaller elements left and larger ones right, with the pivot between them. All the real work happens in the partition.
- **递归 Recurse:** 基准已经到位，不再动它；递归排它左边和右边两段。
  The pivot is now in place and never moves again; recursively sort the parts to its left and right.
- **不用合并 No combine step:** 两边排好，整体就排好了。和归并正相反：归并“拆得轻松、合得辛苦”，快排“分得辛苦、合得轻松”。
  Once both sides are sorted, the whole array is sorted. It's the mirror of merge sort: merge sort splits trivially and works in the merge; quicksort works in the partition and has nothing to combine.

```text
[3 6 2 5 1 4]          基准 pivot = 4
[3 2 1] 4 [6 5]        分区 partition: 4 已到最终位置 4 is final
[1] 2 [3]   4   5 [6]  递归两边 recurse on both sides
[1 2 3 4 5 6]
```

**选基准 Picking a pivot:** 理想的基准是中位数，正好对半分；下面几种都是在近似它。
The ideal pivot is the median, which splits evenly; the common choices all approximate it.

| 方法 Method                    | 优点 Pros                                                                                          | 缺点 Cons                                                                   |
| ------------------------------ | -------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| 第一个 / 最后一个 First / last | 最好写，课程用最后一个 simplest; the lesson uses the last                                          | 有序或逆序输入退化成 O(n²) sorted or reverse-sorted input degrades to O(n²) |
| 三数取中 Median-of-three       | 取首、中、尾的中位数，有序输入也能对半分 median of first, middle, last; splits sorted input evenly | 仍有特制的坏输入 crafted inputs can still hit O(n²)                         |
| 随机 Random                    | 没有固定的坏输入，期望 O(n log n) no input is reliably bad; expected O(n log n)                    | 最坏仍是 O(n²)，只是概率极低 worst case is still O(n²), just very unlikely  |
| 真中位数 True median           | 用中位数的中位数算法，最坏也是 O(n log n) median-of-medians guarantees O(n log n)                  | 常数太大，实际很少用 constants too large; rarely used in practice           |

## 2. 🧠 什么时候用 When to Use

- 🔎 题目信号 Signals in the problem:
  - 给**数组**原地排序，只要平均快、不要求稳定 Sorting an **array** in place when average speed matters and stability doesn't
  - 求**第 k 大**或**前 k 个**（215、973），用只递归一边的**快速选择**，平均线性时间 **K-th largest** or **top k** (215, 973): **quickselect** recurses into one side only, O(n) on average
  - **按条件分成两组或三组**（75 荷兰国旗、奇偶分组）：只用分区这一步 **Splitting into two or three groups** (75 Dutch flag, odds vs evens): just the partition step
- 🚫 不适合 Poor fits: 要稳定、要保证最坏 O(n log n)、给链表排序时用归并 When you need stability, a guaranteed worst case, or a linked list, use merge sort
- 💡 实际应用 In practice:
  - Java 的 `Arrays.sort(int[])` 等基本类型数组用**双轴快排**（两个基准、分三段），对象数组用稳定的 TimSort（实现细节，版本间可能变化）。
    Java's `Arrays.sort(int[])` and other primitive arrays use **dual-pivot quicksort** (two pivots, three parts); object arrays use the stable TimSort (an implementation detail that can change between versions).
  - C++ 的 `std::sort` 通常是**内省排序** introsort：快排为主，递归太深就换堆排序保住 O(n log n)，小段用插入排序。
    C++'s `std::sort` is usually **introsort**: quicksort first, switching to heapsort when recursion gets too deep to keep O(n log n), and insertion sort for short ranges.

## 3. ⚙️ 原理 How It Works

平均情况下基准把数组分成大致两半：T(n) = 2T(n/2) + O(n)，和归并一样是 O(n log n)。最坏情况下每次基准都是最小或最大值，只剥掉一个元素：T(n) = T(n − 1) + O(n)，加起来是 n + (n − 1) + … + 1 = O(n²)。
On average the pivot splits the array roughly in half: T(n) = 2T(n/2) + O(n), O(n log n) like merge sort. In the worst case every pivot is the min or max and peels off a single element: T(n) = T(n − 1) + O(n), which sums to n + (n − 1) + … + 1 = O(n²).

- **最坏输入 The bad input:** 固定取首元素或尾元素当基准时，**已经有序**或**逆序**的数组就是最坏情况，而面试和 LeetCode 的测试最爱放这种数据。
  With the first or last element as a fixed pivot, **already sorted** or **reverse-sorted** input is the worst case, and interview and LeetCode tests love that input.
- **随机基准 Random pivot:** 随机选基准后，任何输入的**期望**时间都是 O(n log n)；O(n²) 仍有可能，但概率极低，且和输入无关。
  With a random pivot the **expected** time is O(n log n) on every input; O(n²) is still possible but vanishingly unlikely, and no input can force it.
- **不必完美对半 No need for a perfect half:** 哪怕每次都按 1:9 分，递归树也只有 O(log n) 层，每层 O(n)，仍是 O(n log n)。
  Even a 1:9 split every time gives O(log n) levels of O(n) work each, still O(n log n).

> [!example] Lomuto 分区跟踪 Lomuto partition trace: `[6 2 4 1 3]`，基准取最后一个 pivot = last = 3
> 课程的例子，变量名和下面的代码一致。`left` 是“小于基准”区域的下一个位置；`i` 扫描，遇到比基准小的就和 `arr[left]` 交换。
> The lesson's example, with the same names as the code below. `left` is the next slot of the "less than pivot" zone; `i` scans and swaps anything smaller than the pivot into `arr[left]`.
>
> | `i`      | `arr[i]` | 动作 Action                 | 数组 Array    | `left` |
> | -------- | -------- | --------------------------- | ------------- | ------ |
> | 0        | 6        | 跳过 skip                   | `[6 2 4 1 3]` | 0      |
> | 1        | 2        | 比 3 小，交换 swap(0, 1)    | `[2 6 4 1 3]` | 1      |
> | 2        | 4        | 跳过 skip                   | `[2 6 4 1 3]` | 1      |
> | 3        | 1        | 比 3 小，交换 swap(1, 3)    | `[2 1 4 6 3]` | 2      |
> | 结束 end | —        | 基准归位 pivot → swap(2, 4) | `[2 1 3 6 4]` | 2      |
>
> 结果 `left = 2`：`arr[2] = 3` 已在最终位置，左边 `[2 1]` 都更小，右边 `[6 4]` 都更大，两边本身还没排好。整个过程只在原数组里移动下标，不分配新数组。
> Result `left = 2`: `arr[2] = 3` is final, `[2 1]` on the left is smaller and `[6 4]` on the right is larger, though neither side is sorted yet. The whole thing moves indexes within the original array and never allocates a new one.

## 4. 💻 模板代码 Code Template

**课程写法 The lesson's version:** Lomuto 分区，取最后一个当基准，闭区间 `[s, e]`。
Lomuto partition with the last element as the pivot, inclusive `[s, e]`.

```java
public static int[] quickSort(int[] arr, int s, int e) {
    if (e - s + 1 <= 1) {                 // 0 或 1 个元素 0 or 1 element
        return arr;
    }

    int pivot = arr[e];                   // 取最后一个当基准 last element as the pivot
    int left = s;                         // 下一个放“小于基准”的位置 next slot for "< pivot"

    // 分区：比基准小的放左边 Partition: elements smaller than pivot on left side
    for (int i = s; i < e; i++) {
        if (arr[i] < pivot) {
            int tmp = arr[left];
            arr[left] = arr[i];
            arr[i] = tmp;
            left++;
        }
    }

    // 基准归位到两段中间 Move pivot in-between left & right sides
    arr[e] = arr[left];
    arr[left] = pivot;

    quickSort(arr, s, left - 1);          // 排左边，不含基准 sort the left side, pivot excluded
    quickSort(arr, left + 1, e);          // 排右边 sort the right side

    return arr;
}

// 调用 Call: quickSort(nums, 0, nums.length - 1);
```

> [!tip] 随机基准只要多两行 A random pivot is two more lines
> 固定取最后一个，遇到有序数组会退化成 O(n²)（912 会超时）。在取基准之前，先把随机一个元素换到末尾：
> A fixed last pivot degrades to O(n²) on sorted input (912 times out). Before reading the pivot, swap a random element to the end:
>
> ```java
> int r = s + (int) (Math.random() * (e - s + 1));   // [s, e] 里随机 random index in [s, e]
> int t = arr[r]; arr[r] = arr[e]; arr[e] = t;       // 换到末尾 move it to the end
> int pivot = arr[e];
> ```

> [!note]- 进阶写法 Advanced variants: 三路分区、快速选择、Hoare 分区 three-way partition, quickselect, Hoare partition
> **三路分区 Three-way partition**（大量重复值时用 for many duplicates；也就是 75 荷兰国旗 this is 75 Dutch flag）
>
> ```java
> static void sort3(int[] a, int lo, int hi) {
>     if (lo >= hi) return;
>     int pivot = a[lo + (int) (Math.random() * (hi - lo + 1))];
>     int lt = lo, i = lo, gt = hi;   // [lo, lt) < p · [lt, i) == p · (gt, hi] > p
>     while (i <= gt) {
>         if (a[i] < pivot)      swap(a, lt++, i++);
>         else if (a[i] > pivot) swap(a, i, gt--);  // i 不动：换过来的还没看 don't advance i: the swapped-in value is unseen
>         else                   i++;
>     }
>     sort3(a, lo, lt - 1);                         // 等于基准的整段不再递归 the "== pivot" block is done
>     sort3(a, gt + 1, hi);
> }
>
> static void swap(int[] a, int i, int j) { int t = a[i]; a[i] = a[j]; a[j] = t; }
> ```
>
> **快速选择 Quickselect**（第 k 小，下标从 0 开始；215 第 k 大就找下标 `n - k` k-th smallest, 0-indexed; for 215's k-th largest use index `n - k`）
>
> ```java
> static int quickSelect(int[] a, int k) {
>     int lo = 0, hi = a.length - 1;
>     while (lo < hi) {
>         int p = partition(a, lo, hi);
>         if (p == k) return a[p];
>         if (p < k) lo = p + 1;                    // 只走一边 go into one side only
>         else       hi = p - 1;
>     }
>     return a[lo];
> }
>
> // 和课程代码一样的分区，加随机基准，返回基准位置 the lesson's partition plus a random pivot, returning the pivot's index
> static int partition(int[] a, int lo, int hi) {
>     swap(a, lo + (int) (Math.random() * (hi - lo + 1)), hi);
>     int pivot = a[hi], left = lo;
>     for (int i = lo; i < hi; i++) {
>         if (a[i] < pivot) swap(a, left++, i);
>     }
>     swap(a, left, hi);
>     return left;
> }
> ```
>
> **Hoare 分区 Hoare partition:** 两个指针从两端相向走，左边找 ≥ 基准的、右边找 ≤ 基准的，然后交换。交换次数大约是 Lomuto 的三分之一，重复值也能分得比较均匀；但基准**不一定**落在返回的位置，所以递归区间是 `[lo, j]` 和 `[j + 1, hi]`，不能跳过 `j`。
> Two pointers walk inward from both ends, the left one stopping at values ≥ pivot and the right one at values ≤ pivot, then swap. It does about a third as many swaps as Lomuto and splits duplicates evenly, but the pivot is **not** necessarily at the returned index, so recurse on `[lo, j]` and `[j + 1, hi]` without skipping `j`.
>
> ```java
> static void sortHoare(int[] a, int lo, int hi) {
>     if (lo >= hi) return;
>     int pivot = a[lo + (hi - lo) / 2];        // 中间元素，不能取 a[hi] middle element; a[hi] can loop forever
>     int i = lo - 1, j = hi + 1;
>     while (true) {
>         do i++; while (a[i] < pivot);
>         do j--; while (a[j] > pivot);
>         if (i >= j) break;
>         swap(a, i, j);
>     }
>     sortHoare(a, lo, j);                      // 包含 j includes j
>     sortHoare(a, j + 1, hi);
> }
> ```

## 5. ⏱️ 复杂度 Complexity

| 情况 Case    | ⏱️ Time    | 为什么 Why                                                                                                   |
| ------------ | ---------- | ------------------------------------------------------------------------------------------------------------ |
| 最好 Best    | O(n log n) | 每次正好对半分 every pivot splits in half                                                                    |
| 平均 Average | O(n log n) | 随机基准的期望，约 1.39 n log₂ n 次比较 expected with a random pivot, about 1.39 n log₂ n compares           |
| 最坏 Worst   | O(n²)      | 每次基准都是最值，比如固定基准遇上有序数组 every pivot is the min or max, e.g. a fixed pivot on sorted input |

- 🗄️ **空间 Space:** 原地分区 O(1)，递归栈平均 O(log n)、最坏 O(n)。只递归**较短**的一边、较长的一边用循环处理，最坏也能压到 O(log n)。
  In-place partition is O(1); the recursion stack is O(log n) on average and O(n) in the worst case. Recurse only into the **smaller** side and loop on the larger one to cap it at O(log n) even then.
- ❌ **不稳定 Not stable:** 远距离交换会打乱相等元素的先后，例如 `[2a 2b 1]` 分区后变成 `[1 2b 2a]`（见 Q3、Q7）。
  Long-distance swaps reorder equal elements; for example `[2a 2b 1]` partitions to `[1 2b 2a]` (see Q3, Q7).
  题目 [[LeetCode 题库/Quick Sort|快速排序题 Quick Sort (NeetCode)]] 的例 2 里，三个 key 为 9 的元素顺序完全反过来。
  In that problem's example 2, the three pairs with key 9 come out fully reversed.
- ✅ **原地 In place:** 不需要归并那样的 O(n) 临时数组。
  No O(n) buffer like merge sort's.
- ⚡ **快速选择 Quickselect:** 平均 O(n)（n + n/2 + n/4 + … ≈ 2n），最坏 O(n²)。
  O(n) on average (n + n/2 + n/4 + … ≈ 2n), O(n²) in the worst case.

| 对比 Compare         | 快排 Quicksort                                           | 归并 Merge sort                                         | 堆排序 Heapsort                                     |
| -------------------- | -------------------------------------------------------- | ------------------------------------------------------- | --------------------------------------------------- |
| 最坏 Worst           | O(n²)                                                    | O(n log n)                                              | O(n log n)                                          |
| 平均 Average         | O(n log n)                                               | O(n log n)                                              | O(n log n)                                          |
| 额外空间 Extra space | 平均 O(log n) Average O(log n)                           | O(n)                                                    | O(1)                                                |
| 稳定 Stable          | ❌                                                       | ✅                                                      | ❌                                                  |
| 擅长 Good at         | 数组上平均通常最快 usually fastest on average for arrays | 链表、稳定、外部排序 Lists, stability, external sorting | 保证最坏且不占内存 worst-case bound with O(1) space |

## 6. ⚠️ 常见坑 Common Pitfalls

- **固定基准 A fixed pivot:** 总取 `a[hi]` 或 `a[lo]`，有序或逆序输入会退化成 O(n²)，递归还可能深到栈溢出（912 会超时）。随机选，或取三数中值。
  Always taking `a[hi]` or `a[lo]` makes sorted or reverse-sorted input O(n²), and the recursion can get deep enough to overflow the stack (912 times out). Pick at random or use median-of-three.
- **大量重复值 Lots of duplicates:** Lomuto 把所有相等元素都放到一边，全是同一个值的数组也是 O(n²)。用三路分区或 Hoare。
  Lomuto puts every equal element on one side, so an all-equal array is O(n²) too. Use a three-way partition or Hoare.
- **Hoare 的区间 Hoare's ranges:** Hoare 返回的 `j` 不一定是基准的位置，递归 `[lo, p - 1]` 会漏元素；基准取 `a[hi]` 时 `[lo, j]` 可能和原区间一样大，无限递归。
  Hoare's `j` isn't necessarily the pivot's index, so recursing on `[lo, p - 1]` drops elements; with `a[hi]` as the pivot, `[lo, j]` can equal the whole range and recurse forever.
- **三路分区里多走一步 Advancing `i` too early:** 和 `gt` 交换后 `i` 不能 `++`，换过来的值还没检查过。
  After swapping with `gt`, don't increment `i`; the swapped-in value hasn't been checked.
- **随机下标的范围 Random index range:** 区间 `[s, e]` 有 `e - s + 1` 个元素，要写 `s + (int) (Math.random() * (e - s + 1))`；漏了 `+ 1` 永远取不到 `e`，漏了 `s +` 会跑出区间。
  `[s, e]` holds `e - s + 1` elements, so write `s + (int) (Math.random() * (e - s + 1))`; dropping the `+ 1` never picks `e`, and dropping `s +` leaves the range.
- **快速选择的下标 Quickselect indexing:** 第 k 大是升序下标 `n - k`，不是 `k - 1`；k 从 1 开始。
  The k-th largest is ascending index `n - k`, not `k - 1`; k is 1-based.

## 7. 🛠️ 课程原文的更正 Clarifications to the lesson text

- **随机化不改变最坏情况 Randomizing doesn't fix the worst case:** 原文说随机快排“最坏是 O(n log n)”，不对。随机化让**期望**时间变成 O(n log n)，而且没有哪种输入能稳定触发最坏；但运气差时仍是 O(n²)。要保证最坏 O(n log n)，得用内省排序或真中位数基准。
  The lesson says randomized quicksort is "O(n log n) in the worst case"; it isn't. Randomizing makes the **expected** time O(n log n) and means no input reliably triggers the worst case, but bad luck still gives O(n²). A guaranteed O(n log n) needs introsort or a true-median pivot.
- **定义和代码不一致 Definition vs code:** 文字说“左边 ≤ 基准、右边 > 基准”，代码用的是 `arr[i] < pivot`，所以等于基准的值去了右边。两种都对，只要两边都比原区间小。
  The text says "left ≤ pivot, right > pivot", but the code uses `arr[i] < pivot`, so values equal to the pivot go right. Either works, as long as both sides shrink.
- **不止最好情况 Not only the best case:** 原文说递归树只有最好情况才是 O(log n) 层。其实平均情况、甚至每次都按 1:9 分，也是 O(log n) 层，所以平均是 O(n log n)。
  The lesson says the recursion tree has O(log n) levels only in the best case. The average case, and even a 1:9 split every time, also gives O(log n) levels, so the average is O(n log n).
- **出口不只是长度一 Base case is size 0 or 1:** 基准是最值时，一边是空区间（`e < s`）。代码的 `e - s + 1 <= 1` 正好两种都覆盖了。
  When the pivot is a min or max, one side is empty (`e < s`). The code's `e - s + 1 <= 1` covers both cases.
- **“不分配内存”不等于 O(1) 空间 No allocation isn't O(1) space:** 分区确实原地，但递归栈平均 O(log n)、最坏 O(n)。
  Partitioning is in place, but the recursion stack is O(log n) on average and O(n) in the worst case.
- **稳定性的例子不成立 The stability example doesn't hold:** 对 `[7 3 7 4 5]` 用课程代码，分区中途是 `[3 4 7b 7a 5]`（课程写的 `[3,4,7,7,5]`），两个 7 确实反了；但最后基准归位时 `7b` 被换到末尾，结果是 `[3 4 5 7a 7b]`，顺序又恢复了。快排确实不稳定，但要换个例子，比如 `[2a 2b 1]` → `[1 2b 2a]`。
  Running the lesson's code on `[7 3 7 4 5]`, the array mid-partition is `[3 4 7b 7a 5]` (the lesson's `[3,4,7,7,5]`), with the 7s reversed; but the final pivot swap moves `7b` to the end, giving `[3 4 5 7a 7b]`, so the order is restored. Quicksort is unstable, but it needs a different example, such as `[2a 2b 1]` → `[1 2b 2a]`.
- **三数取中不是真中位数 Median-of-three isn't the median:** 原文的“取中位数”是首、中、尾三个数的中位数，只是近似；它能救有序输入，但不能保证对半分。
  The lesson's "pick the median" is the median of first, middle and last, an approximation; it fixes sorted input but doesn't guarantee an even split.
- **课程代码 The lesson's code:** 固定取 `arr[e]` 当基准，有序输入会退化，加上随机基准的两行就好；`return arr` 返回的还是同一个数组，写成 `void` 也可以。
  It always uses `arr[e]` as the pivot, which degrades on sorted input; add the two random-pivot lines to fix it. `return arr` hands back the same array, so `void` works too.

## 8. ❓ 复习题 Review Questions

**Q1.** 快排什么时候退化成 O(n²)？怎么避免？ When does quicksort degrade to O(n²), and how do you avoid it?

> [!success]- 答案 Answer
> 每次基准都是当前区间的最小或最大值时，每层只少一个元素，共 n 层。固定取首尾元素时，有序或逆序输入就会触发；Lomuto 遇到全相等的数组也会。随机选基准（或三数取中）让期望变成 O(n log n)，重复值多时再用三路分区；内省排序在递归过深时换堆排序，保证最坏 O(n log n)。
> When every pivot is the min or max of its range, each level removes only one element, giving n levels. A fixed first/last pivot hits this on sorted or reverse-sorted input, and Lomuto hits it on an all-equal array. A random pivot (or median-of-three) makes the expected time O(n log n), a three-way partition handles duplicates, and introsort switches to heapsort when recursion gets too deep to guarantee O(n log n).

**Q2.** 快排和归并都是 O(n log n)，为什么数组上快排通常更快？ Both are O(n log n); why is quicksort usually faster on arrays?

> [!success]- 答案 Answer
> 快排原地分区，顺序扫描连续内存，缓存命中率高，也不用分配和拷贝 O(n) 的临时数组；内层循环只有比较和偶尔的交换，常数很小。归并每层都要把数据拷进临时数组再拷回去。
> Quicksort partitions in place with sequential scans over contiguous memory, which is cache-friendly, and it never allocates or copies an O(n) buffer; its inner loop is a compare and an occasional swap, so the constant is small. Merge sort copies everything into a buffer and back on every level.

**Q3.** 为什么快排不稳定？ Why isn't quicksort stable?

> [!success]- 答案 Answer
> 分区会把元素和远处的位置交换，可能把一个元素跳过和它相等的另一个元素。例如 `[2a 2b 1]` 以 1 为基准，Lomuto 最后交换 `a[0]` 和 `a[2]`，得到 `[1 2b 2a]`。
> Partitioning swaps elements across long distances, which can jump one element past an equal one. For `[2a 2b 1]` with pivot 1, Lomuto's final swap exchanges `a[0]` and `a[2]`, giving `[1 2b 2a]`.

**Q4.** 快速选择为什么平均是 O(n)，而不是 O(n log n)？ Why is quickselect O(n) on average instead of O(n log n)?

> [!success]- 答案 Answer
> 分区之后只需要进入包含第 k 个的那一边。平均每次范围减半，总工作量是 n + n/2 + n/4 + … ≈ 2n。快排要递归两边，每层都是 n，所以多一个 log n。
> After partitioning you only continue into the side that holds index k. The range halves on average, so the total is n + n/2 + n/4 + … ≈ 2n. Quicksort recurses into both sides, paying n on every level, hence the extra log n.

**Q5.** 怎样让快排最坏情况下的栈深度也是 O(log n)？ How do you keep quicksort's stack depth O(log n) even in the worst case?

> [!success]- 答案 Answer
> 每次只对较短的一边递归，较长的一边改成在循环里继续处理（尾递归消除）。较短的一边最多是 n/2，所以递归深度最多 log₂ n。时间最坏仍是 O(n²)。
> Recurse only into the smaller side and handle the larger side by looping (tail-call elimination). The smaller side is at most n/2, so the depth is at most log₂ n. The worst-case time is still O(n²).

**Q6.** Lomuto 和 Hoare 分区有什么区别？ How do Lomuto and Hoare partitioning differ?

> [!success]- 答案 Answer
> Lomuto 单指针从左扫，基准最后放到返回的下标上，好写好记，但交换多、遇到重复值会退化。Hoare 双指针相向，交换少、重复值分得均匀，但基准不一定在返回的位置，递归区间要写成 `[lo, j]` 和 `[j + 1, hi]`。
> Lomuto scans from the left with one pointer and puts the pivot at the returned index; it's easy to write but swaps more and degrades on duplicates. Hoare uses two inward pointers, swaps less and splits duplicates evenly, but the pivot isn't necessarily at the returned index, so the ranges must be `[lo, j]` and `[j + 1, hi]`.

**Q7.** 课程用 `[7 3 7 4 5]` 说明快排不稳定，对吗？ The lesson uses `[7 3 7 4 5]` to show instability; does it work?

> [!success]- 答案 Answer
> 不对。中途两个 7 反了，但基准归位那一步把后一个 7 换到最后，结果 `[3 4 5 7a 7b]` 反而保持了原顺序。要举反例，得让交换真的把一个元素跳过与它相等的元素，比如 `[2a 2b 1]` → `[1 2b 2a]`。
> No. The 7s are reversed mid-partition, but the final pivot swap moves the later 7 to the end, so `[3 4 5 7a 7b]` keeps the original order. A real counterexample needs a swap that jumps one element past an equal one, such as `[2a 2b 1]` → `[1 2b 2a]`.

## 9. 🧩 经典题 Practice Problems

| 题目 Problem                                                      | 练的是什么 What it practices                                                                                     |
| ----------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| ✅ [[LeetCode 题库/Quick Sort\|快速排序题 Quick Sort (NeetCode)]] | 课程的 Lomuto 分区用在键值对上，看出不稳定 the lesson's Lomuto partition on key-value pairs, showing instability |
| 912. Sort an Array                                                | 手写完整快排；固定基准会超时 write the full quicksort; a fixed pivot times out                                   |
| ✅ [[Sort Colors\|75. 颜色分类 Sort Colors]]                      | 三路分区（荷兰国旗）一次扫描；我用的是计数 three-way partition (Dutch flag) in one pass; I used counting         |
| 215. Kth Largest Element in an Array                              | 快速选择，找下标 `n - k` quickselect for index `n - k`                                                           |
| 973. K Closest Points to Origin                                   | 按距离快速选择前 k 个 quickselect the first k by distance                                                        |
| 347. Top K Frequent Elements                                      | 对频率做快速选择（也可以用堆或桶）quickselect on counts (a heap or buckets work too)                             |
| 905. Sort Array By Parity                                         | 只用一次分区：偶数在前 a single partition: evens first                                                           |

## 10. 🔗 相关 Related

- [[📌 算法总览]]
- 分治靠递归 Divide and conquer via: [[递归 Recursion|递归 Recursion]]（分区后相信子调用排好两边 trust each call to sort its side after the partition）
- 分区步骤 The partition step: [[双指针 Two Pointers|双指针 Two Pointers]]（Lomuto 是读写指针，Hoare 是相向指针 Lomuto is read/write pointers, Hoare is opposite pointers）
- 对比 Compare with: [[归并排序 Merge Sort|归并排序 Merge Sort]]（稳定、最坏 O(n log n)，但要 O(n) 空间 stable and worst-case O(n log n), but O(n) space） · [[插入排序 Insertion Sort|插入排序 Insertion Sort]]（实际实现里用来排小段 used for short ranges in real implementations） · [[桶排序 Bucket Sort|桶排序 Bucket Sort]]（不比较，小值域时 O(n + k) no comparisons, O(n + k) for a small range）
- 数据结构 Data structures: [[数组 Array|数组 Array]]（需要随机访问，所以不适合链表 needs random access, so a poor fit for lists）
- 复杂度 Complexity: [[复杂度分析 Big-O|复杂度分析 Big-O]]（平均和最坏差别很大的经典例子 the classic case where average and worst differ）
