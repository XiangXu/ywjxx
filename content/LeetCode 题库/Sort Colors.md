---
title: "75. 颜色分类 Sort Colors"
aliases:
  - 颜色分类
  - LeetCode 75
  - 荷兰国旗 Dutch National Flag
tags:
  - LeetCode
  - Interview-Prep
  - Sorting
  - Counting
  - Array
  - Medium
difficulty: Medium
pattern: "Sorting / Counting (Bucket) Sort"
link: https://leetcode.com/problems/sort-colors/
status: 🟡 review
created: 2026-12-16
publish: true
last-reviewed: 2026-12-16
---

# 🎨 75. 颜色分类 Sort Colors

> [!abstract] TL;DR
> 值只有 0、1、2 三种，所以不用比较：先数出每种颜色有几个，再按 0、1、2 的顺序写回原数组。这就是每个值一个桶的桶排序（计数排序）。进阶要求一次扫描时，用荷兰国旗三指针。
> There are only three values, 0, 1 and 2, so skip comparisons: count each color, then write them back in order 0, 1, 2. That's bucket sort with one bucket per value (counting sort). For the one-pass follow-up, use the Dutch national flag's three pointers. ⏱️ O(n) · 🗄️ O(1)

## 1. 📋 题目 Problem

数组 `nums` 有 n 个元素，每个元素代表一种颜色：0 红、1 白、2 蓝。原地排序，让相同颜色挨在一起，顺序是红、白、蓝。不能用内置排序函数。
`nums` has n elements, each a color: 0 is red, 1 is white, 2 is blue. Sort it in place so equal colors are grouped in the order red, white, blue. Built-in sort functions are not allowed.

| 输入 Input  | 输出 Output |
| ----------- | ----------- |
| `[1,0,1,2]` | `[0,1,1,2]` |
| `[2,1,0]`   | `[0,1,2]`   |

约束 Constraints: 1 ≤ `nums.length` ≤ 300, `nums[i]` ∈ {0, 1, 2}.

## 2. 💡 思路 Intuition

- **关键观察 Key insight:** 只有三种值，而且相同的值之间没有区别，所以不用知道谁原来在哪，只要知道每种有几个，就能直接写出答案。
  There are only three values, and equal values are indistinguishable, so you don't need to know where anything started; knowing how many of each there are is enough to write the answer.
- **套路 Pattern:** 计数排序（每个值一个桶的桶排序）：值本身就是计数数组的下标。
  Counting sort (bucket sort with one bucket per value): the value itself is the index into the count array.

## 3. 🐢 暴力解 Brute Force

自己写一个比较排序，例如插入排序 O(n²)，或者快排 / 归并 O(n log n)。n ≤ 300 时都能过，但都没用上“只有三种值”这个条件。
Hand-write a comparison sort, such as insertion sort at O(n²), or quicksort / merge sort at O(n log n). With n ≤ 300 any of them passes, but none uses the fact that there are only three values.

## 4. 🚀 最优解 Optimal Solution

我的解法 (My solution, Java):

```java
class Solution {
    public void sortColors(int[] nums) {
        int[] counts = new int[3];              // counts[c] = 颜色 c 的个数 how many of color c
        for (int num : nums) {
            counts[num] += 1;                   // 值就是下标 the value is the index
        }

        int index = 0;                          // 下一个写入位置 next slot to write
        for (int i = 0; i < counts.length; i++) {
            while (counts[i] > 0) {             // 写 counts[i] 个 i write counts[i] copies of i
                nums[index] = i;
                counts[i]--;
                index++;
            }
        }
    }
}
```

- ⏱️ Time: O(n)，两遍：一遍计数，一遍写回（写回的循环总共只执行 n 次）
  O(n) in two passes: one to count, one to write back (the write loop runs n times in total)
- 🗄️ Space: O(1)，计数数组固定 3 个，和 n 无关
  O(1): the count array always has 3 slots, whatever n is

> [!example] 走一遍 Trace: `[1,0,1,2]`
>
> | 步骤 Step             | `counts`  | `index` | `nums`      |
> | --------------------- | --------- | ------- | ----------- |
> | 计数后 After counting | `[1 2 1]` | 0       | `[1 0 1 2]` |
> | 写 0 Write 0          | `[0 2 1]` | 1       | `[0 0 1 2]` |
> | 写 1 Write 1          | `[0 1 1]` | 2       | `[0 1 1 2]` |
> | 写 1 Write 1          | `[0 0 1]` | 3       | `[0 1 1 2]` |
> | 写 2 Write 2          | `[0 0 0]` | 4       | `[0 1 1 2]` |
>
> 计数之和正好是 n，所以 `index` 最后等于 n，不会越界。
> The counts add up to exactly n, so `index` ends at n and never goes out of bounds.

> [!note] 其他写法 Alternatives
> **荷兰国旗，一次扫描 Dutch national flag, one pass:** 题目的进阶要求只扫一遍、O(1) 空间。用三个指针把数组分成四段：`[0, lo)` 是 0，`[lo, i)` 是 1，`[i, hi]` 还没看，`(hi, n)` 是 2。这其实就是快排的三路分区，基准是 1。
> The follow-up asks for one pass and O(1) space. Three pointers split the array into four zones: `[0, lo)` holds 0s, `[lo, i)` 1s, `[i, hi]` is unseen, and `(hi, n)` holds 2s. It's quicksort's three-way partition with 1 as the pivot.
>
> ```java
> public void sortColors(int[] nums) {
>     int lo = 0, i = 0, hi = nums.length - 1;
>     while (i <= hi) {
>         if (nums[i] == 0) {
>             swap(nums, lo++, i++);    // 换来的一定是 1，可以前进 the swapped-in value is a 1, so advance
>         } else if (nums[i] == 2) {
>             swap(nums, i, hi--);      // 换来的还没看过，i 不动 the swapped-in value is unseen; keep i
>         } else {
>             i++;
>         }
>     }
> }
>
> private void swap(int[] a, int x, int y) {
>     int t = a[x]; a[x] = a[y]; a[y] = t;
> }
> ```
>
> **用 `Arrays.fill` 写回 Write back with `Arrays.fill`:** `Arrays.fill(nums, index, index + counts[i], i); index += counts[i];` 可以代替里面的 `while`。它只是填充，不是排序函数，但面试时先问一下能不能用。
> `Arrays.fill(nums, index, index + counts[i], i); index += counts[i];` can replace the inner `while`. It fills rather than sorts, but ask the interviewer before using it.

## 5. ⚠️ 易错点 Edge Cases & Pitfalls

- [x] 值就是下标 Value as index: `counts[num]` 只在值域是 0 到 2 时安全，值域一变（负数、更大的值）就越界，要按 `max - min + 1` 开数组并减 `min` → `counts[num]` is safe only because values are 0 to 2; with negatives or larger values it overflows, so size the array `max - min + 1` and subtract `min`
- [x] 覆盖写回 Overwriting: 这题的元素是纯整数，覆盖没问题；如果每个颜色还带着别的数据，写回只剩颜色，要用稳定的前缀和版本 → plain integers make overwriting safe; if each color carried other data, writing back would keep only the color, so you'd need the stable prefix-sum version
- [x] 只有一种颜色 One color only: 例如 `[2,2,2]`，`counts = [0,0,3]`，前两个 `while` 不执行，结果不变 → e.g. `[2,2,2]` gives `counts = [0,0,3]`; the first two `while` loops don't run and the array is unchanged
- [x] 不能用内置排序 No built-in sort: `Arrays.sort(nums)` 能过测试，但违反题意，面试里会被问到 → `Arrays.sort(nums)` passes the tests but breaks the rules, and an interviewer will notice
- [x] 三指针别多走 Don't over-advance: 荷兰国旗写法里和 `hi` 交换后 `i` 不能 `++`，换来的数还没检查；循环条件是 `i <= hi`，不是 `i < hi` → in the Dutch flag version, don't increment `i` after swapping with `hi`, since that value is unchecked; the loop runs while `i <= hi`, not `i < hi`
- [x] 两遍还是一遍 Two passes vs one: 计数法是 O(n) 但扫两遍；如果面试官追问一遍，就换荷兰国旗 → counting is O(n) but makes two passes; if the interviewer asks for one, switch to the Dutch flag

## 6. 🔁 进阶 Follow-ups

| 题目 Problem                                                   | 和本题的关系 Connection                                                                                |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| [[LeetCode 题库/Quick Sort\|快速排序题 Quick Sort (NeetCode)]] | 荷兰国旗就是三路分区，基准取 1 the Dutch flag is a three-way partition with pivot 1                    |
| 912. Sort an Array                                             | 同样的计数，但值域有负数，要加 `min` 偏移 the same counting, but with negatives, so add a `min` offset |
| 347. Top K Frequent Elements                                   | 按频率分桶的桶排序 bucket sort with frequency as the bucket                                            |
| 905. Sort Array By Parity                                      | 只有两种类别，两指针一次分区 only two classes; one partition with two pointers                         |
| 1122. Relative Sort Array                                      | 计数后按给定的顺序写回 count, then write back in a given order                                         |

## 7. ❓ 复习题 Review Questions

**Q1.** 为什么这个解法是 O(n)，不受比较排序 O(n log n) 下界的限制？ Why is this O(n) when comparison sorts need O(n log n)?

> [!success]- 答案 Answer
> 它从不比较两个元素，而是直接把值当下标去计数。O(n log n) 的下界只适用于靠比较排序的算法；值域固定为 3，所以计数和写回都是线性的。
> It never compares two elements; it uses each value directly as an index to count. The O(n log n) bound only applies to comparison-based sorts, and with a fixed range of 3, counting and writing back are both linear.

**Q2.** 荷兰国旗写法里，为什么和 `lo` 交换后 `i` 可以前进，和 `hi` 交换后却不行？ In the Dutch flag version, why can `i` advance after swapping with `lo` but not after swapping with `hi`?

> [!success]- 答案 Answer
> `lo` 永远不超过 `i`，`[lo, i)` 里全是 1，所以从 `lo` 换过来的一定是 1（或者 `lo == i` 时就是它自己的 0），已经处理过。`hi` 那边是还没看过的区域，换过来的值可能是 0、1、2，必须在原地再检查一次。
> `lo` never passes `i`, and `[lo, i)` holds only 1s, so the value swapped in from `lo` is a 1 (or the 0 itself when `lo == i`), already handled. The `hi` side is unseen, so the value swapped in could be 0, 1 or 2 and has to be checked again where it is.

**Q3.** 如果每个元素是 `(color, name)` 这样的对象，计数法还能用吗？ Would counting still work if each element were a `(color, name)` object?

> [!success]- 答案 Answer
> 只写回颜色的写法不行，名字会丢。要用稳定的计数排序：对计数做前缀和求出每种颜色的起始位置，再从左往右把对象放进新数组，相同颜色保持原来的顺序。荷兰国旗写法能直接交换对象，但它不稳定。
> Not the version that writes back only colors: the names would be lost. Use the stable counting sort: prefix-sum the counts to get each color's start index, then place objects into a new array left to right, keeping equal colors in their original order. The Dutch flag version can swap objects directly, but it isn't stable.

**Q4.** 计数法和荷兰国旗各有什么优缺点？ What are the trade-offs between counting and the Dutch flag?

> [!success]- 答案 Answer
> 计数法最好写、不容易错，颜色种类多了也能直接扩展，但要扫两遍，而且只适合纯值。荷兰国旗一遍完成、能交换带数据的对象，但只适合分成三段，指针细节更容易写错，也不稳定。
> Counting is the simplest and hardest to get wrong, and it extends to more colors directly, but it takes two passes and only fits bare values. The Dutch flag finishes in one pass and can swap objects carrying data, but it only splits into three groups, its pointer details are easier to get wrong, and it isn't stable.

## 8. 🔗 相关题目 Related

- [[📌 LeetCode 总览]]
- 🧠 概念 Concepts: [[桶排序 Bucket Sort|桶排序 Bucket Sort]]（每个值一个桶的计数排序 counting sort, one bucket per value） · [[数组 Array|数组 Array]]（计数数组，下标就是值 a count array indexed by value） · [[快速排序 Quick Sort|快速排序 Quick Sort]]（荷兰国旗是三路分区 the Dutch flag is a three-way partition） · [[双指针 Two Pointers|双指针 Two Pointers]]（荷兰国旗的三指针 the Dutch flag's three pointers） · [[复杂度分析 Big-O|复杂度分析 Big-O]]（不比较，所以能 O(n) no comparisons, so O(n) is possible）
- 上一题 Previous: [[LeetCode 题库/Quick Sort|快速排序题 Quick Sort (NeetCode)]]（三路分区的出处 where the three-way partition comes from）
- 下一题 Next: [[Guess Number Higher or Lower|374. 猜数字大小 Guess Number Higher or Lower]]（第一道二分查找题 the first binary search problem）

## 9. 🔁 复习记录 Review Log

| 📅 Date    | ⏱️ Time spent | ✅ Solved alone? | 📝 Notes                                                                                                                         |
| ---------- | ------------- | ---------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| 2026-12-16 |               | ✅               | 只有三种值就先计数再写回；进阶一遍扫描用荷兰国旗 With only three values, count then write back; for one pass, use the Dutch flag |
