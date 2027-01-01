---
title: "374. 猜数字大小 Guess Number Higher or Lower"
aliases:
  - 猜数字大小
  - LeetCode 374
tags:
  - LeetCode
  - Interview-Prep
  - Binary-Search
  - Easy
difficulty: Easy
pattern: "Binary Search (on a range)"
link: https://leetcode.com/problems/guess-number-higher-or-lower/
status: 🟡 review
created: 2027-01-01
publish: true
last-reviewed: 2027-01-01
---

# 🎯 374. 猜数字大小 Guess Number Higher or Lower

> [!abstract] TL;DR
> 没有数组，直接对 1 到 n 的**值域**二分：猜中间，按 `guess(mid)` 的反馈丢掉一半。两个坑：返回值说的是**答案**在哪边（`1` 表示往大猜），以及 n 可以到 2³¹ − 1，中点要防溢出。
> There's no array; binary search the **range** 1 to n directly: guess the middle and discard half based on `guess(mid)`. Two traps: the return value says where the **pick** is (`1` means go higher), and n can reach 2³¹ − 1, so the midpoint must not overflow. ⏱️ O(log n) · 🗄️ O(1)

## 1. 📋 题目 Problem

系统从 1 到 n 中选了一个数 `pick`，你要把它猜出来。每次调用给定的接口 `int guess(int num)`，它会告诉你猜得怎么样：
The system picks a number `pick` from 1 to n, and you have to find it. Each call to the given API `int guess(int num)` tells you how your guess did:

| `guess(num)` | 含义 Meaning                        | 下一步 Next       |
| ------------ | ----------------------------------- | ----------------- |
| `0`          | 猜中了 correct, `num == pick`       | 返回 return `num` |
| `-1`         | 猜大了 guess too high, `num > pick` | 往小猜 go lower   |
| `1`          | 猜小了 guess too low, `num < pick`  | 往大猜 go higher  |

| 输入 Input            | 输出 Output |
| --------------------- | ----------- |
| `n = 5`, `pick = 3`   | `3`         |
| `n = 15`, `pick = 10` | `10`        |
| `n = 1`, `pick = 1`   | `1`         |

约束 Constraints: 1 ≤ `pick` ≤ `n` ≤ 2³¹ − 1.

## 2. 💡 思路 Intuition

- **关键观察 Key insight:** 反馈是单调的：比 `pick` 小的数都返回 `1`，比它大的都返回 `-1`。所以猜一次中间，就能排除一半。
  The feedback is monotonic: every number below `pick` returns `1` and every number above returns `-1`. So one guess in the middle rules out half.
- **套路 Pattern:** 值域二分，用准确值模板（`low <= high`），把 `guess` 当黑盒。
  Binary search on a range with the exact-value template (`low <= high`), treating `guess` as a black box.

## 3. 🐢 暴力解 Brute Force

从 1 开始逐个调用 `guess`，直到返回 `0`。最坏要调用 n 次，n 约 21 亿时会超时。
Call `guess` on 1, 2, 3… until it returns `0`. The worst case is n calls, which times out when n is about 2.1 billion.

- ⏱️ Time: O(n) · 🗄️ Space: O(1)

## 4. 🚀 最优解 Optimal Solution

我的解法 (My solution, Java):

```java
public class Solution extends GuessGame {
    public int guessNumber(int n) {
        int low = 1;
        int high = n;
        while (low <= high) {                   // 只剩一个数时也要猜 still guess the last one
            int mid = low + (high - low) / 2;   // 防溢出 avoids overflow
            int res = guess(mid);               // 每轮只调用一次 one call per round
            if (res > 0) {                      // 猜小了，往大找 too low, go higher
                low = mid + 1;
            } else if (res < 0) {               // 猜大了，往小找 too high, go lower
                high = mid - 1;
            } else {
                return mid;
            }
        }

        return -1;                              // 题目保证有解，到不了这里 never reached: pick is in [1, n]
    }
}
```

- ⏱️ Time: O(log n)，n 取最大值时也最多猜 31 次
  O(log n): at most 31 guesses even for the largest n
- 🗄️ Space: O(1)，只用几个变量
  O(1): just a few variables

> [!example] 走一遍 Trace: `n = 15`, `pick = 10`
>
> | 轮次 Round | `low` | `high` | `mid` | `guess(mid)`                             | 下一步 Next |
> | ---------- | ----- | ------ | ----- | ---------------------------------------- | ----------- |
> | 1          | 1     | 15     | 8     | 猜小了，返回 `1` Too low, returns `1`    | `low = 9`   |
> | 2          | 9     | 15     | 12    | 猜大了，返回 `-1` Too high, returns `-1` | `high = 11` |
> | 3          | 9     | 11     | 10    | 猜中，返回 `0` Correct, returns `0`      | `return 10` |

> [!note] 其他写法 Alternatives
> **边界写法 Boundary version:** 找第一个满足 `guess(x) <= 0` 的数，它就是 `pick`。复杂度相同，循环里不用单独处理猜中的情况，但不会提前结束。
> Find the first number where `guess(x) <= 0`; that number is `pick`. The complexity is the same and the loop needs no separate "correct" branch, but it can't stop early.
>
> ```java
> while (low < high) {
>     int mid = low + (high - low) / 2;
>     if (guess(mid) <= 0) {
>         high = mid;         // mid 可能就是答案 mid may be the answer
>     } else {
>         low = mid + 1;
>     }
> }
> return low;
> ```

## 5. ⚠️ 易错点 Edge Cases & Pitfalls

- [x] 返回值方向 Return value direction: `-1` 表示**猜大了**，不是“答案更大”；写反了就会往错的一边找 → `-1` means **your guess** is too high, not that the pick is higher; flip it and you search the wrong side
- [x] 整数溢出 Integer overflow: `(low + high) / 2` 在 n 接近 2³¹ − 1 时会变成负数，结果可能是死循环 → `(low + high) / 2` can turn negative when n is near 2³¹ − 1, and the loop may never end
- [x] 只有一个数 Single number: `n = 1` 时 `low == high`，循环条件必须是 `<=`，否则一次都不猜就返回 `-1` → with `n = 1`, `low == high`, so the loop needs `<=`, or it returns `-1` without guessing
- [x] 从 1 开始 Start at 1: 这里猜的是数值，不是数组下标，所以 `low = 1`、`high = n` → you're guessing values, not array indexes, so use `low = 1` and `high = n`
- [x] 只调用一次 Call once: 把 `guess(mid)` 存进变量，接口可能很慢或者限制次数 → store `guess(mid)` in a variable, since an API may be slow or rate-limited

## 6. 🔁 进阶 Follow-ups

| 题目 Problem                                                     | 和本题的关系 Connection                                                                               |
| ---------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| 704. Binary Search                                               | 同一个模板，换成有序数组 the same template on a sorted array                                          |
| [[First Bad Version\|278. 第一个错误的版本 First Bad Version]]   | 接口只回答是或否，要用边界模板 the API only says yes or no, so use the boundary template              |
| 69. Sqrt(x)                                                      | 自己写判断，拿平方去比较 write the check yourself by comparing squares                                |
| [[Koko Eating Bananas\|875. 爱吃香蕉的珂珂 Koko Eating Bananas]] | 对答案二分，判断函数要自己写 search on the answer with your own check                                 |
| 375. Guess Number Higher or Lower II                             | 名字像，但要最小化最坏花费，是动态规划 similar name, but it minimizes the worst-case cost, so it's DP |

## 7. ❓ 复习题 Review Questions

**Q1.** 没有数组，为什么还能二分？ Why does binary search work here without an array?

> [!success]- 答案 Answer
> 二分需要的是有界的范围和单调的反馈，不是数组。1 到 n 本身就是有序的，`guess` 又能告诉我们答案在哪一边，所以每次都能安全地丢掉一半。
> Binary search needs a bounded range and monotonic feedback, not an array. The numbers 1 to n are already in order, and `guess` tells you which side the pick is on, so you can safely drop half each time.

**Q2.** 为什么 `low = mid + 1` 而不是 `low = mid`？ Why `low = mid + 1` instead of `low = mid`?

> [!success]- 答案 Answer
> `guess(mid)` 返回 `1` 说明 `mid` 不是答案，可以排除。如果写 `low = mid`，当范围只剩两个数时 `mid` 会一直等于 `low`，范围不再缩小，就死循环了。
> When `guess(mid)` returns `1`, `mid` is not the answer and can go. With `low = mid`, once only two numbers remain, `mid` equals `low`, the range stops shrinking and the loop never ends.

**Q3.** 每次分成三段（三分查找）会更快吗？ Would splitting into three parts (ternary search) be faster?

> [!success]- 答案 Answer
> 不会。轮数少了，但每轮最多要调用两次 `guess`，最坏约 2 · log₃ n ≈ 1.26 · log₂ n 次，反而更多。大 O 都是对数级。
> No. There are fewer rounds, but each needs up to two `guess` calls, about 2 · log₃ n ≈ 1.26 · log₂ n in the worst case, which is more. Both are still logarithmic.

## 8. 🔗 相关题目 Related

- [[📌 LeetCode 总览]]
- 🧠 概念 Concepts: [[二分查找 Binary Search|二分查找 Binary Search]]（值域二分，准确值模板 searching a range with the exact-value template） · [[复杂度分析 Big-O|复杂度分析 Big-O]]（每次丢一半，对数时间 discard half each step, logarithmic time）
- 上一题 Previous: [[Sort Colors|75. 颜色分类 Sort Colors]]
- 下一题 Next: [[First Bad Version|278. 第一个错误的版本 First Bad Version]]（接口只说是或否，找边界 a yes/no API, so search for the boundary）

## 9. 🔁 复习记录 Review Log

| 📅 Date    | ⏱️ Time spent | ✅ Solved alone? | 📝 Notes                                                                                                           |
| ---------- | ------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------ |
| 2027-01-01 |               | ✅               | 返回值说的是答案在哪边，中点要防溢出 The return value says where the pick is, and the midpoint must avoid overflow |
