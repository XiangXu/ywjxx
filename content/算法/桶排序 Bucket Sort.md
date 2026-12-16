---
title: "桶排序 Bucket Sort"
aliases:
  - 桶排序
  - Bucket Sort
  - 计数排序 Counting Sort
tags:
  - DSA
  - Algorithms
  - Sorting
  - Interview-Prep
created: 2026-12-16
publish: true
---

# 🪣 桶排序 Bucket Sort

> [!abstract] TL;DR
> **不做比较**：按值把元素**分进桶里**，每个桶内部排好，再按桶的顺序收回来。值域小、或者分布均匀时是 O(n + k)，能打破比较排序 O(n log n) 的下界。最常考的是**每个值一个桶**的写法（也就是计数排序）：数一数每个值出现几次，再按顺序写回去。
> **No comparisons:** **distribute** elements into buckets by value, sort inside each bucket, then collect the buckets in order. With a small value range or a uniform distribution it's O(n + k), beating the O(n log n) lower bound for comparison sorts. The version interviews use most is **one bucket per value** (that is, counting sort): count how often each value appears, then write them back in order.

## 1. 🎯 核心概念 Overview

- **分桶 Scatter:** 用一个函数把每个值映射到桶的下标，例如值本身（计数式）或 `(int) (x * n)`（范围桶）。
  A function maps each value to a bucket index, such as the value itself (counting style) or `(int) (x * n)` (range buckets).
- **桶内排序 Sort each bucket:** 每个值一个桶时桶里的值都相同，不用排；范围桶通常用插入排序，因为每个桶很小。
  With one bucket per value, every bucket holds equal values and needs no sorting; range buckets usually use insertion sort, since each bucket is small.
- **收集 Gather:** 从小号桶到大号桶依次倒出来，结果就有序了。
  Empty the buckets from lowest to highest, and the result is sorted.

```text
计数式 Counting style   [3 1 2 1 0 3]，值域 range 0..3
counts:  值 value  0  1  2  3
         次数 count 1  2  1  2
写回 write back →   [0 1 1 2 3 3]

范围桶 Range buckets    [0.78 0.17 0.39 0.26 0.72 0.94 0.21 0.12 0.23 0.68]，10 个桶 buckets
桶 1: 0.17 0.12  →  0.12 0.17
桶 2: 0.26 0.21 0.23  →  0.21 0.23 0.26
桶 3: 0.39 · 桶 6: 0.68 · 桶 7: 0.78 0.72 → 0.72 0.78 · 桶 9: 0.94
收集 gather →  [0.12 0.17 0.21 0.23 0.26 0.39 0.68 0.72 0.78 0.94]
```

| 变体 Variant           | 桶 Bucket                                                   | 桶内 Inside a bucket                          | 适合 Good for                                                                            |
| ---------------------- | ----------------------------------------------------------- | --------------------------------------------- | ---------------------------------------------------------------------------------------- |
| 计数排序 Counting sort | 每个值一个，只存次数 one per value, storing only a count    | 不用排 nothing to sort                        | 小整数值域：颜色、年龄、字母 small integer ranges: colors, ages, letters                 |
| 范围桶 Range buckets   | 每个桶管一段值 each covers a range of values                | 插入排序或任意排序 insertion sort or any sort | 均匀分布的数，如 `[0, 1)` 的浮点数 uniformly distributed values, like floats in `[0, 1)` |
| 基数排序 Radix sort    | 每一位做一次稳定的计数排序 a stable counting sort per digit | 不用排 nothing to sort                        | 值域大但位数少的整数或字符串 wide-range integers or strings with few digits              |

> [!note] 名字 Naming
> NeetCode 课程里叫“桶排序 Bucket Sort”的代码（`counts = [0, 0, 0]` 再写回去）严格说是**计数排序**，即每个值一个桶的特例。面试时两个名字都能听懂，但最好说清楚是哪种。
> The code NeetCode calls "Bucket Sort" (`counts = [0, 0, 0]`, then write back) is strictly **counting sort**, the one-bucket-per-value special case. Interviewers understand both names, but say which one you mean.

## 2. 🧠 什么时候用 When to Use

- 🔎 题目信号 Signals in the problem:
  - **值域很小且已知**：只有 0/1/2（[[Sort Colors|75]]）、0 到 100 的分数、26 个字母 **A small, known value range**: only 0/1/2 ([[Sort Colors|75]]), scores from 0 to 100, 26 letters
  - **按频率分桶**：频率最多是 n，开 `n + 1` 个桶，下标就是频率（347、451） **Bucket by frequency**: a frequency is at most n, so `n + 1` buckets indexed by frequency (347, 451)
  - **要求线性时间**，且数据是整数或分布均匀（164 最大间距） **O(n) required instead of O(n log n)**, with integer or evenly spread data (164 Maximum Gap)
  - **数值有上限**：例如 H 指数最多是 n，大于 n 的都放进最后一个桶（274） **Values capped by n**: an H-index is at most n, so anything above n goes into the last bucket (274)
- 🚫 不适合 Poor fits: 值域很大且稀疏（任意 `int` 要 2³² 个计数）、分布未知或很偏、只能比较不能取值的对象 Wide, sparse ranges (any `int` needs 2³² counters), unknown or skewed distributions, and objects you can only compare, not map to an index
- 💡 实际应用 In practice: 基数排序的每一轮、直方图统计、数据库按小范围键分组都是同一个思路。
  Each pass of radix sort, histograms, and databases grouping by a small key range all use the same idea.

## 3. ⚙️ 原理 How It Works

1. **确定值域 Find the range:** 计数式需要 `min` 和 `max`，开 `max - min + 1` 个计数；范围桶通常开 n 个桶。
   Counting style needs `min` and `max` and allocates `max - min + 1` counters; range buckets usually use n buckets.
2. **分桶 Scatter:** 扫一遍，`counts[x - min]++`，或者把 `x` 放进 `buckets[(int) (x * n)]`。
   One pass: `counts[x - min]++`, or put `x` into `buckets[(int) (x * n)]`.
3. **收集 Gather:** 按桶号从小到大写回原数组。
   Write back into the array in bucket order, lowest first.

**为什么更快 Why it's faster:** 比较排序（快排、归并、堆排序）最坏至少要 Ω(n log n) 次比较，因为 n! 种排列要靠两两比较区分。桶排序**不比较**，直接用值当下标，所以这个下界管不到它；代价是它依赖值域或分布。
Comparison sorts (quicksort, merge sort, heapsort) need Ω(n log n) comparisons in the worst case, because comparisons must tell n! orderings apart. Bucket sort **never compares**; it uses the value as an index, so the bound doesn't apply. The price is that it depends on the range or the distribution.

> [!example] 计数式跟踪 Counting-style trace: `[2 0 2 1 1 0]`（[[Sort Colors|75]]）
>
> | 步骤 Step              | `counts`  | `nums`          |
> | ---------------------- | --------- | --------------- |
> | 计数 Count             | `[2 2 2]` | `[2 0 2 1 1 0]` |
> | 写 2 个 0 Write two 0s | `[0 2 2]` | `[0 0 2 1 1 0]` |
> | 写 2 个 1 Write two 1s | `[0 0 2]` | `[0 0 1 1 1 0]` |
> | 写 2 个 2 Write two 2s | `[0 0 0]` | `[0 0 1 1 2 2]` |
>
> 写回时直接覆盖原数组，所有计数之和正好是 n，所以下标不会越界。
> Writing back overwrites the array in place, and the counts add up to exactly n, so the index never runs past the end.

## 4. 💻 模板代码 Code Template

**计数式 Counting style:** 整数，带 `min` 偏移，负数也能用（912 的值在 −5·10⁴ 到 5·10⁴）。
Integers with a `min` offset, so negatives work too (912's values run from −5·10⁴ to 5·10⁴).

```java
public static void countingSort(int[] arr) {
    if (arr.length == 0) {
        return;
    }
    int min = arr[0], max = arr[0];
    for (int x : arr) {
        min = Math.min(min, x);
        max = Math.max(max, x);
    }

    int[] counts = new int[max - min + 1];      // 每个值一个桶 one bucket per value
    for (int x : arr) {
        counts[x - min]++;                      // 值减 min 当下标 value minus min is the index
    }

    int i = 0;
    for (int v = 0; v < counts.length; v++) {
        while (counts[v] > 0) {                 // 写回 counts[v] 个 write back counts[v] copies
            arr[i++] = v + min;
            counts[v]--;
        }
    }
}
```

**范围桶 Range buckets:** `[0, 1)` 的浮点数，n 个桶。
Floats in `[0, 1)` with n buckets.

```java
public static void bucketSort(double[] a) {
    int n = a.length;
    List<List<Double>> buckets = new ArrayList<>();
    for (int b = 0; b < n; b++) {
        buckets.add(new ArrayList<>());
    }

    for (double x : a) {
        buckets.get((int) (x * n)).add(x);      // x < 1，所以下标 < n x < 1, so the index is < n
    }

    int i = 0;
    for (List<Double> bucket : buckets) {
        Collections.sort(bucket);               // 桶很小；稳定排序 small buckets; a stable sort
        for (double x : bucket) {
            a[i++] = x;
        }
    }
}
```

> [!note]- 稳定的计数排序 Stable counting sort: 带数据的记录 records with satellite data
> 上面的写法只写回**值**，适合纯整数。要排的是带其他字段的对象（按 `key` 排）时，要用前缀和算出每个 key 的起始位置，再从左往右放，这样相同 key 保持原来的先后，即稳定。基数排序靠的就是这个性质。
> The version above writes back only **values**, which is fine for plain integers. To sort objects with other fields by `key`, use prefix sums to find where each key starts and place items left to right, so equal keys keep their order, which makes it stable. Radix sort relies on exactly this.
>
> ```java
> // key 在 [0, k) 之间 keys are in [0, k)
> int[] pos = new int[k + 1];
> for (Item it : items) pos[it.key + 1]++;
> for (int v = 0; v < k; v++) pos[v + 1] += pos[v];   // pos[v] = key v 的起始下标 start index of key v
> Item[] out = new Item[items.length];
> for (Item it : items) out[pos[it.key]++] = it;       // 从左往右放才稳定 left to right keeps it stable
> ```

## 5. ⏱️ 复杂度 Complexity

n 是元素个数，k 是值域大小或桶的个数。
n is the number of elements, and k is the range size or number of buckets.

| 变体 Variant                                   | ⏱️ Time                             | 🗄️ Extra space | 稳定 Stable                                             |
| ---------------------------------------------- | ----------------------------------- | -------------- | ------------------------------------------------------- |
| 计数式，覆盖写回 Counting, overwrite           | O(n + k)                            | O(k)           | 纯值无所谓 moot for bare values                         |
| 计数式，前缀和 Counting, prefix sums           | O(n + k)                            | O(n + k)       | ✅                                                      |
| 范围桶，分布均匀 Range buckets, uniform        | 平均 O(n + k) Average O(n + k)      | O(n + k)       | 桶内用稳定排序就稳定 ✅ if each bucket's sort is stable |
| 范围桶，全挤进一个桶 Range buckets, all in one | 插入排序 O(n²) Insertion sort O(n²) | O(n + k)       | 同上 same                                               |

- **值域大小 Range size:** 值域 k = O(n) 时是线性时间；k 远大于 n（比如值域 10⁹）时，光开数组和扫一遍计数就比排序还慢，还可能内存不够。
  With k = O(n) it's linear; with k far above n (say a range of 10⁹), allocating and scanning the counts alone is slower than sorting and may not fit in memory.
- **最坏情况 The worst case:** 范围桶依赖分布均匀；分布很偏时所有元素进同一个桶，退化成桶内排序的复杂度。桶内改用 O(n log n) 的排序可以把最坏压到 O(n log n)。
  Range buckets rely on an even distribution; with skewed data everything lands in one bucket and you get the inner sort's complexity. Using an O(n log n) inner sort caps the worst case at O(n log n).

| 对比 Compare               | 桶 / 计数 Bucket / counting                 | 快排 Quicksort                     | 归并 Merge sort            |
| -------------------------- | ------------------------------------------- | ---------------------------------- | -------------------------- |
| 比较元素 Compares elements | ❌                                          | ✅                                 | ✅                         |
| 时间 Time                  | O(n + k)                                    | 平均 O(n log n) Average O(n log n) | O(n log n)                 |
| 前提 Requires              | 小值域或均匀分布 small range or even spread | 能比较就行 just comparable         | 能比较就行 just comparable |

## 6. ⚠️ 常见坑 Common Pitfalls

- **负数 Negative values:** `counts[x]` 遇到负数直接越界。先求 `min`，用 `x - min` 当下标，写回时加回去。
  `counts[x]` throws on a negative value. Find `min`, index with `x - min`, and add it back when writing.
- **数组大小差一 Off by one on size:** 值域 `[min, max]` 有 `max - min + 1` 个值；少了 `+ 1`，最大值就越界。
  The range `[min, max]` holds `max - min + 1` values; drop the `+ 1` and the max goes out of bounds.
- **桶下标越界 Bucket index overflow:** `(int) (x * n)` 只在 `x < 1` 时小于 n；值可能等于上界时要用 `Math.min(n - 1, …)`，或者按 `(x - min) * n / (max - min + 1)` 算。
  `(int) (x * n)` stays below n only when `x < 1`; if a value can equal the upper bound, clamp with `Math.min(n - 1, …)` or use `(x - min) * n / (max - min + 1)`.
- **覆盖写回会丢数据 Overwriting loses satellite data:** 只写回值的写法适合纯整数；对象要用前缀和的稳定版本，否则其他字段就丢了。
  Writing back bare values is fine for plain integers; objects need the stable prefix-sum version, or their other fields are lost.
- **值域太大 A huge range:** 值域上亿时别用计数，换比较排序或基数排序。
  With a range in the hundreds of millions, skip counting and use a comparison sort or radix sort.
- **忘了重置下标 Forgetting the write index:** 写回用的 `i` 要在所有桶之间共享，不能每个桶从 0 开始。
  The write index `i` is shared across all buckets; don't restart it at 0 for each one.

## 7. ❓ 复习题 Review Questions

**Q1.** 比较排序的下界是 Ω(n log n)，为什么桶排序能做到 O(n)？ Comparison sorts are Ω(n log n); how can bucket sort be O(n)?

> [!success]- 答案 Answer
> 下界只管靠两两比较来排序的算法：n! 种排列至少要 log₂(n!) ≈ n log n 次比较才能区分。桶排序直接用值算下标，一次就定位，不比较，所以不受这个下界约束。代价是需要小值域或均匀分布。
> The bound covers only algorithms that sort by comparing pairs: telling n! orderings apart takes at least log₂(n!) ≈ n log n comparisons. Bucket sort computes an index from the value and places it in one step without comparing, so the bound doesn't apply. The price is needing a small range or an even distribution.

**Q2.** 计数排序和桶排序有什么区别？ What's the difference between counting sort and bucket sort?

> [!success]- 答案 Answer
> 计数排序是每个值一个桶、桶里只存次数的特例，桶内不用排，O(n + k)。一般的桶排序每个桶装一段范围的值，桶内还要排序，平均 O(n + k)，分布很偏时会退化。
> Counting sort is the special case with one bucket per value that stores only a count, so nothing is sorted inside, O(n + k). General bucket sort puts a range of values in each bucket and sorts inside it, O(n + k) on average but worse when the distribution is skewed.

**Q3.** 什么时候不该用计数排序？ When shouldn't you use counting sort?

> [!success]- 答案 Answer
> 值域远大于 n 时（例如任意 32 位整数），计数数组太大，扫描它就比排序还慢；元素只能比较、不能映射成小整数时也不行。这时用快排或归并，整数位数少时用基数排序。
> When the range is far larger than n (any 32-bit integer, say), the count array is huge and scanning it is slower than sorting; it also fails when elements can only be compared, not mapped to a small integer. Use quicksort or merge sort then, or radix sort for integers with few digits.

**Q4.** 怎样让计数排序稳定？为什么基数排序需要这一点？ How do you make counting sort stable, and why does radix sort need it?

> [!success]- 答案 Answer
> 对计数做前缀和，得到每个 key 的起始下标，再从左往右把元素放进输出数组，相同 key 保持原来的先后。基数排序从低位到高位逐位排，必须稳定，否则排高位时会打乱已经按低位排好的顺序。
> Take prefix sums of the counts to get each key's start index, then place elements into the output left to right, so equal keys keep their original order. Radix sort goes digit by digit from the lowest, and each pass must be stable, or sorting a higher digit would scramble the order the lower digits set up.

**Q5.** 范围桶的最坏情况是什么？怎么缓解？ What is the worst case for range buckets, and how do you soften it?

> [!success]- 答案 Answer
> 所有元素落进同一个桶，复杂度变成桶内排序的复杂度，用插入排序就是 O(n²)。缓解方法：根据实际的 `min` / `max` 划分桶，桶内改用 O(n log n) 的排序，或者数据分布不清楚时干脆用比较排序。
> Every element lands in one bucket, so the cost becomes the inner sort's, O(n²) with insertion sort. To soften it, size the buckets from the actual `min` / `max`, use an O(n log n) inner sort, or just use a comparison sort when the distribution is unknown.

## 8. 🧩 经典题 Practice Problems

| 题目 Problem                                 | 练的是什么 What it practices                                                                              |
| -------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| ✅ [[Sort Colors\|75. 颜色分类 Sort Colors]] | 三个计数，写回原数组 three counters, written back in place                                                |
| 912. Sort an Array                           | 计数排序加 `min` 偏移处理负数 counting sort with a `min` offset for negatives                             |
| 347. Top K Frequent Elements                 | 按频率分桶，从高频桶往下取 bucket by frequency and take from the top bucket down                          |
| 451. Sort Characters By Frequency            | 同上，用于字符 the same idea for characters                                                               |
| 1122. Relative Sort Array                    | 值域 0 到 1000，计数后按给定顺序写回 values 0 to 1000; count, then write back in the given order          |
| 274. H-Index                                 | n + 1 个桶，大于 n 的都放最后一个 n + 1 buckets, with everything above n in the last                      |
| 164. Maximum Gap                             | 鸽巢原理分桶，只比较相邻桶的最小最大值 pigeonhole buckets; compare only neighbouring buckets' min and max |

## 9. 🔗 相关 Related

- [[📌 算法总览]]
- 题目 Problem: [[Sort Colors|75. 颜色分类 Sort Colors]]
- 对比 Compare with: [[快速排序 Quick Sort|快速排序 Quick Sort]]（75 也能用三路分区一次扫完 75 also falls to a one-pass three-way partition） · [[归并排序 Merge Sort|归并排序 Merge Sort]]（比较排序，O(n log n) a comparison sort, O(n log n)）
- 桶内排序 Sorting inside a bucket: [[插入排序 Insertion Sort|插入排序 Insertion Sort]]（桶很小时最快 fastest when buckets are tiny）
- 数据结构 Data structures: [[数组 Array|数组 Array]]（计数数组，下标就是值 a count array indexed by value）
- 复杂度 Complexity: [[复杂度分析 Big-O|复杂度分析 Big-O]]（O(n + k)，以及比较排序的下界 and the comparison-sort lower bound）
