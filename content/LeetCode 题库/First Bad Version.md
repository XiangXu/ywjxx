---
title: "278. 第一个错误的版本 First Bad Version"
aliases:
  - 第一个错误的版本
  - LeetCode 278
tags:
  - LeetCode
  - Interview-Prep
  - Binary-Search
  - Easy
difficulty: Easy
pattern: "Binary Search (boundary)"
link: https://leetcode.com/problems/first-bad-version/
status: 🟡 review
created: 2027-01-01
publish: true
last-reviewed: 2027-01-01
---

# 🐞 278. 第一个错误的版本 First Bad Version

> [!abstract] TL;DR
> 版本排成“好好好坏坏坏”，要找**第一个坏的**，用边界二分：`mid` 是坏的就留着它（`high = mid`），是好的就排除它（`low = mid + 1`），最后 `low == high` 就是答案。
> Versions look like "good good good bad bad bad" and you want the **first bad one**, so use boundary binary search: keep `mid` if it's bad (`high = mid`), drop it if it's good (`low = mid + 1`), and when `low == high` that's the answer. ⏱️ O(log n) · 🗄️ O(1)

## 1. 📋 题目 Problem

版本从 1 到 n，某个版本坏了之后，后面的版本全是坏的，并且至少有一个坏版本。用接口 `isBadVersion(version)` 找出第一个坏版本，调用次数越少越好。
Versions run from 1 to n. Once a version is bad, every later one is bad too, and at least one is bad. Find the first bad version with the API `isBadVersion(version)`, using as few calls as you can.

| 输入 Input          | 输出 Output | 说明 Note                             |
| ------------------- | ----------- | ------------------------------------- |
| `n = 6`, `bad = 4`  | `4`         | 前三个是好的 the first three are good |
| `n = 1`, `bad = 1`  | `1`         | 只有一个版本 only one version         |
| `n = 10`, `bad = 1` | `1`         | 全是坏的 every version is bad         |

约束 Constraints: 1 ≤ `bad` ≤ `n` ≤ 2³¹ − 1.

## 2. 💡 思路 Intuition

- **关键观察 Key insight:** 结果是单调的 `false … false true … true`，问题就是找第一个 `true`。接口只回答“是”或“否”，所以看到坏版本时，还不知道它是不是**第一个**，不能丢掉。
  The results are monotonic, `false … false true … true`, so you're looking for the first `true`. The API only says yes or no, so a bad version might still be the **first** one and can't be discarded.
- **套路 Pattern:** 边界二分：`low < high` 配 `high = mid`。
  Boundary binary search: `low < high` paired with `high = mid`.

## 3. 🐢 暴力解 Brute Force

从版本 1 开始逐个检查，遇到第一个坏的就返回。最坏要调用 n 次，n 很大时会超时。
Check versions one by one from 1 and return the first bad one. The worst case is n calls, which times out for large n.

- ⏱️ Time: O(n) · 🗄️ Space: O(1)

## 4. 🚀 最优解 Optimal Solution

我的解法 (My solution, Java):

```java
public class Solution extends VersionControl {
    public int firstBadVersion(int n) {
        int low = 1;
        int high = n;
        int mid = -1;
        while (low < high) {                    // 剩一个时就是答案 one left means it's the answer
            mid = low + (high - low) / 2;       // 防溢出 avoids overflow
            if (isBadVersion(mid)) {
                high = mid;                     // 可能是第一个坏的，留着 may be the first bad one, keep it
            } else {
                low = mid + 1;                  // 是好的，排除 good, so drop it
            }
        }
        return low;                             // low == high
    }
}
```

- ⏱️ Time: O(log n)，n 取最大值时也最多调用 31 次
  O(log n): at most 31 calls even for the largest n
- 🗄️ Space: O(1)，只用几个变量
  O(1): just a few variables

> [!example] 走一遍 Trace: `n = 6`, `bad = 4`
>
> | 轮次 Round | `low` | `high` | `mid` | `isBadVersion(mid)` | 下一步 Next |
> | ---------- | ----- | ------ | ----- | ------------------- | ----------- |
> | 1          | 1     | 6      | 3     | `false`             | `low = 4`   |
> | 2          | 4     | 6      | 5     | `true`              | `high = 5`  |
> | 3          | 4     | 5      | 4     | `true`              | `high = 4`  |
> | 结束 End   | 4     | 4      |       |                     | `return 4`  |

> [!note] 其他写法 Alternatives
> **小改进 Small cleanup:** `mid` 只在循环里用，可以直接在循环里声明，不需要初始值 `-1`。
> `mid` is only used inside the loop, so declare it there and drop the `-1` initial value.
>
> **记录答案 Record the answer:** 用 `low <= high`，遇到坏版本时先记下来再 `high = mid - 1`，[[Koko Eating Bananas|875]] 就是这种写法。两种都对，选一种写熟。
> Use `low <= high`, and on a bad version save it before `high = mid - 1`, as in [[Koko Eating Bananas|875]]. Both are correct; pick one and practice it.

## 5. ⚠️ 易错点 Edge Cases & Pitfalls

- [x] 丢掉答案 Dropping the answer: 在这个模板里写 `high = mid - 1` 可能会把第一个坏版本排除掉 → writing `high = mid - 1` in this template can throw away the first bad version
- [x] 死循环 Infinite loop: `high = mid` 配 `low <= high` 时，剩一个坏版本后范围不再缩小 → with `high = mid` and `low <= high`, the range stops shrinking once one bad version is left
- [x] 看到坏的就返回 Returning on the first hit: `isBadVersion(mid)` 为真只说明它坏，不说明它是第一个 → a `true` only means `mid` is bad, not that it's the first
- [x] 整数溢出 Integer overflow: n 可以到 2³¹ − 1，不能写 `(low + high) / 2` → n can reach 2³¹ − 1, so avoid `(low + high) / 2`
- [x] 两端的情况 Both ends: 全是坏的返回 1，只有最后一个坏返回 n，都不用特殊处理 → all bad returns 1 and only the last bad returns n, with no special cases

## 6. 🔁 进阶 Follow-ups

| 题目 Problem                                                                   | 和本题的关系 Connection                                                                     |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| [[Guess Number Higher or Lower\|374. 猜数字大小 Guess Number Higher or Lower]] | 接口有三种结果，能提前返回 the API has three outcomes, so you can return early              |
| [[Koko Eating Bananas\|875. 爱吃香蕉的珂珂 Koko Eating Bananas]]               | 同样找第一个可行值，但判断要自己写 also the first value that works, but you write the check |
| 35. Search Insert Position                                                     | 找第一个不小于目标的位置 find the first position not less than the target                   |
| 34. Find First and Last Position                                               | 两次边界二分 two boundary searches                                                          |

> [!tip] 实际应用 In practice
> `git bisect` 用的就是这个思路：在提交历史里二分，找出引入问题的那次提交。
> `git bisect` uses this idea: it binary searches the commit history for the commit that introduced a bug.

## 7. ❓ 复习题 Review Questions

**Q1.** 为什么是 `high = mid`，而不是 `high = mid - 1`？ Why `high = mid` and not `high = mid - 1`?

> [!success]- 答案 Answer
> `mid` 是坏版本时，它可能就是第一个坏的，丢掉就找不到答案了。好版本一定不是答案，所以另一边可以放心写 `mid + 1`。
> When `mid` is bad, it may be the first bad one, and dropping it would lose the answer. A good version is never the answer, so `mid + 1` is safe on the other side.

**Q2.** 循环结束后为什么不用再检查 `low`？ Why don't you need to check `low` after the loop?

> [!success]- 答案 Answer
> 题目保证至少有一个坏版本，而答案始终在 `[low, high]` 里，所以只剩一个时它就是答案。没有这个保证的话，最后要再调用一次 `isBadVersion(low)`。
> The problem guarantees at least one bad version, and the answer always stays inside `[low, high]`, so the last one left is it. Without that guarantee, you'd call `isBadVersion(low)` once more.

**Q3.** 为什么 `high = mid` 不会死循环？ Why doesn't `high = mid` loop forever?

> [!success]- 答案 Answer
> 中点向下取整，只要 `low < high`，就有 `mid < high`，所以每轮范围都会变小。
> The midpoint rounds down, so whenever `low < high` we have `mid < high`, and the range shrinks every round.

## 8. 🔗 相关题目 Related

- [[📌 LeetCode 总览]]
- 🧠 概念 Concepts: [[二分查找 Binary Search|二分查找 Binary Search]]（边界模板 the boundary template） · [[复杂度分析 Big-O|复杂度分析 Big-O]]（对数时间 logarithmic time）
- 上一题 Previous: [[Guess Number Higher or Lower|374. 猜数字大小 Guess Number Higher or Lower]]
- 下一题 Next: [[Koko Eating Bananas|875. 爱吃香蕉的珂珂 Koko Eating Bananas]]（对答案二分，自己写判断 search on the answer with your own check）

## 9. 🔁 复习记录 Review Log

| 📅 Date    | ⏱️ Time spent | ✅ Solved alone? | 📝 Notes                                                                                     |
| ---------- | ------------- | ---------------- | -------------------------------------------------------------------------------------------- |
| 2027-01-01 |               | ✅               | 坏版本可能就是答案，所以要留着 A bad version may be the answer, so keep it with `high = mid` |
