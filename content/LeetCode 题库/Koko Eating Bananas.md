---
title: "875. 爱吃香蕉的珂珂 Koko Eating Bananas"
aliases:
  - 爱吃香蕉的珂珂
  - LeetCode 875
tags:
  - LeetCode
  - Interview-Prep
  - Binary-Search
  - Array
  - Medium
difficulty: Medium
pattern: "Binary Search on the Answer"
link: https://leetcode.com/problems/koko-eating-bananas/
status: 🟡 review
created: 2027-01-01
publish: true
last-reviewed: 2027-01-01
---

# 🍌 875. 爱吃香蕉的珂珂 Koko Eating Bananas

> [!abstract] TL;DR
> **对答案二分**：速度越快，用时越少，所以在 1 到最大堆之间二分速度，每次算一遍总小时数。来得及就记下这个速度，再试更慢的；来不及就加快。
> **Binary search on the answer:** a faster speed never takes more hours, so search speeds from 1 to the largest pile and add up the hours each time. If it fits, save that speed and try slower; if not, go faster. ⏱️ O(m · log max) · 🗄️ O(1)

## 1. 📋 题目 Problem

`piles[i]` 是第 i 堆香蕉的数量，你有 `h` 小时。选一个速度 `k`，每小时挑一堆吃 `k` 根；这堆不够 `k` 根就吃完它，但这个小时不能再吃别的堆。返回能在 `h` 小时内吃完的最小 `k`。
`piles[i]` is the number of bananas in pile i, and you have `h` hours. Pick a speed `k`: each hour, choose one pile and eat `k` bananas from it, or finish it if fewer remain, but you can't start another pile in that hour. Return the smallest `k` that finishes everything within `h` hours.

| 输入 Input                      | 输出 Output | 说明 Note                                                                   |
| ------------------------------- | ----------- | --------------------------------------------------------------------------- |
| `piles = [1,4,3,2]`, `h = 9`    | `2`         | 速度 2 要 6 小时，速度 1 要 10 小时 Speed 2 takes 6 hours, speed 1 takes 10 |
| `piles = [25,10,23,4]`, `h = 4` | `25`        | 每堆只有一小时，要看最大堆 one hour per pile, so the largest pile decides   |

约束 Constraints: 1 ≤ `piles.length` ≤ 10⁴, `piles.length` ≤ `h` ≤ 10⁹, 1 ≤ `piles[i]` ≤ 10⁹.

## 2. 💡 思路 Intuition

- **关键观察 Key insight:** 一堆要吃的小时数是数量除以速度，再向上取整。速度变快，总时间只会减少或不变，所以“来得及吗”是单调的 `false … false true … true`，要找第一个 `true`。
  A pile takes its size divided by the speed, rounded up, in hours. A faster speed only lowers the total or leaves it the same, so "does it fit?" is monotonic, `false … false true … true`, and you want the first `true`.
- **搜索范围 Search range:** 最慢是 1。最快到最大堆就够了：每堆刚好一小时，而题目保证小时数不少于堆数，所以这个速度一定来得及。
  The slowest speed is 1. The largest pile is fast enough: every pile then takes exactly one hour, and there are at least as many hours as piles, so that speed always works.
- **套路 Pattern:** 对答案二分：二分的是速度，不是数组，所以 `piles` 不用排序。
  Binary search on the answer: you search speeds, not the array, so `piles` doesn't need sorting.

## 3. 🐢 暴力解 Brute Force

从速度 1 开始逐个试，第一个来得及的就是答案。最大堆是 10⁹ 时，要试的速度太多，会超时。
Try speeds from 1 upward; the first one that fits is the answer. With piles up to 10⁹, there are too many speeds to try and it times out.

- ⏱️ Time: O(m · max) · 🗄️ Space: O(1)

## 4. 🚀 最优解 Optimal Solution

我的解法 (My solution, Java):

```java
class Solution {
    public int minEatingSpeed(int[] piles, int h) {
        int low = 1;
        int high = Arrays.stream(piles).max().getAsInt();
        int eatRate = high;                         // 最大堆的速度一定可行 this speed always works
        while (low <= high) {
            int mid = low + (high - low) / 2;       // 试这个速度 try this speed
            long timeToEat = 0;                     // 总和可能超过 int the sum can exceed int
            for (int pile : piles) {
                timeToEat += Math.ceil((double) pile / mid);   // 每堆向上取整 round up per pile
            }
            if (timeToEat <= h) {
                eatRate = mid;                      // 来得及：记下，再试更慢的 fits: save it, try slower
                high = mid - 1;
            } else {
                low = mid + 1;                      // 来不及：加快 too slow: speed up
            }
        }

        return eatRate;
    }
}
```

m 是堆数，max 是最大堆的数量。
m is the number of piles, and max is the largest pile.

- ⏱️ Time: O(m · log max)，最多试 30 个速度，每个扫一遍数组
  O(m · log max): at most 30 speeds, each scanning the array once
- 🗄️ Space: O(1)，只用几个变量
  O(1): just a few variables

> [!example] 走一遍 Trace: `piles = [1,4,3,2]`, `h = 9`
>
> | 轮次 Round | `low` | `high` | `mid` | 小时数 Hours       | 结果 Result                            |
> | ---------- | ----- | ------ | ----- | ------------------ | -------------------------------------- |
> | 1          | 1     | 4      | 2     | 1 + 2 + 2 + 1 = 6  | 来得及 fits: `eatRate = 2`, `high = 1` |
> | 2          | 1     | 1      | 1     | 1 + 4 + 3 + 2 = 10 | 来不及 too slow: `low = 2`             |
> | 结束 End   | 2     | 1      |       |                    | `return 2`                             |

> [!note] 其他写法 Alternatives
> **整数向上取整 Integer ceiling:** 不用浮点数，面试里更稳妥。你的 `double` 写法在本题范围内是精确的，但数值接近或超过 2⁵³ 时就可能出错。
> Avoiding floating point is the safer habit in interviews. The `double` version is exact within this problem's limits, but can go wrong for values around 2⁵³ and above.
>
> ```java
> timeToEat += (pile - 1) / mid + 1;      // pile >= 1
> ```
>
> **边界模板 Boundary template:** 用 `low < high` 配 `high = mid`，循环后返回 `low`，不需要 `eatRate`，和 [[First Bad Version|278]] 一样。
> Use `low < high` with `high = mid` and return `low` after the loop; there's no need for `eatRate`, just as in [[First Bad Version|278]].

## 5. ⚠️ 易错点 Edge Cases & Pitfalls

- [x] 先整除再取整 Integer division before the ceiling: `Math.ceil(pile / mid)` 里的除法已经向下取整了，必须先转成 `double` → in `Math.ceil(pile / mid)` the division has already rounded down, so cast to `double` first
- [x] 总时间溢出 Hours overflow: 总和最多约 10¹³，要用 `long`；用 `int` 配整数取整可能变成负数，误判成来得及 → the sum can reach about 10¹³, so use `long`; with `int` and the integer ceiling it can turn negative and look like it fits
- [x] 先求和再除 Dividing the total: 不能用总数除以速度，因为一小时只能吃一堆，每堆要单独取整 → don't divide the total by the speed; each hour covers only one pile, so round up per pile
- [x] 从 0 开始 Starting at 0: `low = 0` 时，`mid` 可能是 0：整数除法会抛异常，`double` 除法得到无穷大。速度 0 本来就没意义，从 1 开始 → with `low = 0`, `mid` can be 0: integer division throws and `double` division gives infinity. A speed of 0 makes no sense anyway, so start at 1
- [x] 找到就返回 Returning too early: 来得及不代表最慢，要继续往小找 → a speed that fits may not be the slowest one, so keep searching lower

## 6. 🔁 进阶 Follow-ups

| 题目 Problem                                                   | 和本题的关系 Connection                                                                  |
| -------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| [[First Bad Version\|278. 第一个错误的版本 First Bad Version]] | 同样找第一个 `true`，判断由接口给出 Also finds the first `true`, but the check is given  |
| 1011. Capacity To Ship Packages Within D Days                  | 二分载重，包裹顺序不能变 search the capacity; the package order is fixed                 |
| 410. Split Array Largest Sum                                   | 和 1011 几乎一样，二分最大的段和 nearly the same as 1011: search the largest segment sum |
| 1283. Find the Smallest Divisor Given a Threshold              | 换了个故事的同一道题 the same problem with a different story                             |

## 7. ❓ 复习题 Review Questions

**Q1.** 为什么可以对速度二分？ Why can you binary search the speed?

> [!success]- 答案 Answer
> 因为单调：某个速度来得及，更快的也一定来得及；某个速度来不及，更慢的也一定来不及。所以试一次就能排除一半。
> Because it's monotonic: if a speed fits, every faster one fits; if it doesn't, every slower one fails too. So each try rules out half.

**Q2.** 为什么上限是最大堆，不用更大？ Why is the largest pile a big enough upper bound?

> [!success]- 答案 Answer
> 一小时只能吃一堆，速度达到最大堆后，每堆都是一小时，再快也不会更省时间。
> You can eat from only one pile per hour. At the largest pile's size, every pile already takes one hour, so going faster saves nothing.

**Q3.** 为什么这里能写 `high = mid - 1`，而 [[First Bad Version|278]] 不行？ Why is `high = mid - 1` fine here but not in [[First Bad Version|278]]?

> [!success]- 答案 Answer
> 这里先把可行的 `mid` 存进了 `eatRate`，所以丢掉它也不会丢失答案。第 278 题没有另外保存，只能把它留在范围里。
> Here the working `mid` is saved in `eatRate` first, so dropping it from the range loses nothing. The 278 solution saves nothing, so it must keep `mid` in the range.

**Q4.** 怎样套用到别的“最小可行值”题？ How do you reuse this for other "minimum X that works" problems?

> [!success]- 答案 Answer
> 三步：定出答案的上下限；写一个判断函数，检查某个候选值行不行；确认单调，再套用找第一个可行值的模板。
> Three steps: set the lower and upper bounds of the answer; write a check for one candidate; confirm it's monotonic, then apply the first-value-that-works template.

## 8. 🔗 相关题目 Related

- [[📌 LeetCode 总览]]
- 🧠 概念 Concepts: [[二分查找 Binary Search|二分查找 Binary Search]]（对答案二分 search on the answer） · [[数组 Array|数组 Array]]（扫描求最大值和总小时数 scans for the max and the total hours） · [[复杂度分析 Big-O|复杂度分析 Big-O]]（判断代价乘对数 cost of a check times a logarithm）
- 上一题 Previous: [[First Bad Version|278. 第一个错误的版本 First Bad Version]]

## 9. 🔁 复习记录 Review Log

| 📅 Date    | ⏱️ Time spent | ✅ Solved alone? | 📝 Notes                                                                                             |
| ---------- | ------------- | ---------------- | ---------------------------------------------------------------------------------------------------- |
| 2027-01-01 |               | ✅               | 二分的是速度；每堆单独向上取整，总和用长整型 Search the speed; round up per pile and sum in a `long` |
