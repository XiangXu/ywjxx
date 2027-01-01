---
title: "二分查找 Binary Search"
aliases:
  - 二分查找
  - 二分搜索
  - 值域二分 Binary Search on a Range
  - 答案二分 Binary Search on the Answer
  - Search Range
tags:
  - DSA
  - Algorithms
  - Binary-Search
  - Interview-Prep
created: 2027-01-01
publish: true
---

# 🔍 二分查找 Binary Search

> [!abstract] TL;DR
> 每次猜**中间**，根据反馈丢掉一半，所以只要 O(log n) 次。它**不一定需要数组**：只要答案在一段有界的整数里，并且每次猜完能知道“太大、太小还是正好”，就能直接对**值域**二分。
> Guess the **middle** and use the feedback to discard half, so it takes only O(log n) guesses. It **doesn't need an array**: if the answer lies in a bounded range of integers and each guess tells you "too big, too small or correct", you can binary search the **range of values** itself.

## 1. 🎯 核心概念 Overview

**猜数字 Guess the number:** 朋友在 1 到 100 里想一个数，每次告诉你猜大了、猜小了还是猜中了。每次都猜中间，最多 7 次就能猜中。
A friend picks a number from 1 to 100 and says whether each guess is too big, too small or correct. Always guess the middle and you need at most 7 guesses.

| 类型 Type                     | 搜索空间 Search space                    | 怎么判断 How you check a guess                              | 例子 Example                                                     |
| ----------------------------- | ---------------------------------------- | ----------------------------------------------------------- | ---------------------------------------------------------------- |
| 数组二分 Search an array      | 有序数组的下标 indices of a sorted array | 比较 `nums[mid]` 和目标 compare `nums[mid]` with the target | 704. Binary Search                                               |
| 值域二分 Search a range       | 一段整数 a range of integers             | 调用给定的函数或算式 call a given API or evaluate a formula | [[Guess Number Higher or Lower\|374. 猜数字大小 Guess Number]]   |
| 答案二分 Search on the answer | 所有可能的答案 every possible answer     | 自己写可行性检查 write your own feasibility check           | [[Koko Eating Bananas\|875. 爱吃香蕉的珂珂 Koko Eating Bananas]] |

> [!important] 真正的前提 The real requirement
> 关键是**单调性**：猜一次就能确定答案在哪一边。有序数组只是最常见的单调例子。
> What matters is **monotonicity**: one guess must tell you which side the answer is on. A sorted array is just the most common monotonic case.

## 2. 🧠 什么时候用 When to Use

- 🔎 题目信号 Signals in the problem:
  - **给了判断函数 A checking API is given:** 例如 `guess(n)`、`isBadVersion(n)`，把它当黑盒用。
    For example `guess(n)` or `isBadVersion(n)`; treat it as a black box.
  - **求最值 Smallest or largest value that works:** 例如“最小速度”“最小载重”，某个值可行时，更大的值也都可行（求最大值时方向相反）。
    For example "minimum speed" or "minimum capacity", where once a value works, every larger value works too (the reverse when you want the largest).
  - **范围很大 A huge range:** 上限是 10⁹ 左右时，逐个试太慢，二分只要约 30 次。
    With a limit around 10⁹, trying every value is too slow, while binary search needs about 30 checks.
- 🚫 不适合 Poor fits: 反馈不单调，或者链表这类不能随机访问的结构。
  Feedback that isn't monotonic, or structures without random access, such as linked lists.

## 3. ⚙️ 原理 How It Works

1. **定范围 Set the range:** `low` 和 `high` 必须把所有可能的答案都包进来。
   `low` and `high` must cover every possible answer.
2. **猜中间 Guess the middle:** 计算 `mid`，调用一次判断函数。
   Compute `mid` and call the check once.
3. **缩小范围 Narrow the range:** 太大就 `high = mid - 1`，太小就 `low = mid + 1`，正好就返回。
   Too big: `high = mid - 1`. Too small: `low = mid + 1`. Correct: return it.
4. **结束 Stop:** 当 `low > high` 时范围已空，说明答案不在里面。
   When `low > high` the range is empty, so the answer isn't in it.

> [!example] 跟踪 Trace: `[1, 15]`, `target = 10`
>
> | 轮次 Round | `low` | `high` | `mid` | 反馈 Feedback  | 下一步 Next |
> | ---------- | ----- | ------ | ----- | -------------- | ----------- |
> | 1          | 1     | 15     | 8     | 太小 too small | `low = 9`   |
> | 2          | 9     | 15     | 12    | 太大 too big   | `high = 11` |
> | 3          | 9     | 11     | 10    | 猜中 correct   | `return 10` |

## 4. 💻 模板代码 Code Template

### 4.1 在有序数组里找 Search a sorted array

像查字典一样：翻到中间，再决定往前还是往后翻。找到就返回下标，找不到返回 `-1`。
It's like looking up a word in a dictionary: open the middle, then go left or right. Return the index if found, or `-1` if not.

```java
static int binarySearch(int[] arr, int target) {
    int left = 0, right = arr.length - 1;       // 两端都包含 both ends inclusive
    while (left <= right) {
        int mid = left + (right - left) / 2;    // 偶数个时取偏左的 lower middle when even
        if (arr[mid] < target) {
            left = mid + 1;                     // 去右半边 go right
        } else if (arr[mid] > target) {
            right = mid - 1;                    // 去左半边 go left
        } else {
            return mid;
        }
    }
    return -1;                                  // left > right：不存在 not found
}
```

> [!example] 跟踪 Trace: `arr = [1,2,3,4,5,6,7,8]`
>
> | 目标 Target | 每轮的范围 → 中点 Each round: range → `mid`        | 结果 Result                               |
> | ----------- | -------------------------------------------------- | ----------------------------------------- |
> | `5`         | `[0,7]` → 3, `[4,7]` → 5, `[4,4]` → 4              | 找到 found: `4`                           |
> | `9`         | `[0,7]` → 3, `[4,7]` → 5, `[6,7]` → 6, `[7,7]` → 7 | 不存在 not found: `left = 8`, `right = 7` |

> [!tip] 找不到时 When it's not found
> 循环结束后，`left` 正好是目标应该插入的位置（35. Search Insert Position）。Java 自带的 `Arrays.binarySearch` 找不到时返回 `-(插入位置) - 1`，不是固定的 `-1`。
> After the loop, `left` is exactly where the target would be inserted (35. Search Insert Position). Java's built-in `Arrays.binarySearch` returns `-(insertion point) - 1` when the target is missing, not always `-1`.

### 4.2 在值域里找准确值 Find the exact value in a range

```java
// 1: n 太大 too big, -1: n 太小 too small, 0: 正好 correct
static int isCorrect(int n) {
    return Integer.compare(n, 10);          // 示例答案是 10 the hidden answer here is 10
}

static int binarySearch(int low, int high) {
    while (low <= high) {                   // 只剩一个值时也要检查 still check the last value
        int mid = low + (high - low) / 2;   // 避免 low + high 溢出 avoids overflow in low + high
        int result = isCorrect(mid);        // 每轮只调用一次 call it once per round

        if (result > 0) {
            high = mid - 1;
        } else if (result < 0) {
            low = mid + 1;
        } else {
            return mid;
        }
    }
    return -1;                              // 不在范围内 not in the range
}
```

### 4.3 找边界 Find the boundary

很多题的反馈只有“行”或“不行”，要找**第一个可行的值**。这时 `mid` 可行也不能丢掉，因为它可能就是答案。
Many problems only answer "works" or "doesn't", and you want the **first value that works**. When `mid` works you can't discard it, because it may be the answer.

```java
// false false false true true → 返回第一个 true return the first true
// 前提 requires: [low, high] 里至少有一个 true at least one true in [low, high]
static int firstTrue(int low, int high, IntPredicate works) {
    while (low < high) {
        int mid = low + (high - low) / 2;
        if (works.test(mid)) {
            high = mid;                     // mid 可能是答案，留着 mid may be the answer, keep it
        } else {
            low = mid + 1;                  // mid 不行，排除 mid fails, drop it
        }
    }
    return low;                             // low == high
}
```

> [!example]- 答案二分 Search on the answer: [[Koko Eating Bananas|875. 爱吃香蕉的珂珂 Koko Eating Bananas]]
> 速度越快，用的小时越少，所以“能在 `h` 小时内吃完”是单调的。在 1 到最大堆之间找第一个可行的速度。
> A faster speed never takes more hours, so "finishes within `h` hours" is monotonic. Find the first speed that works between 1 and the largest pile.
>
> ```java
> int minEatingSpeed(int[] piles, int h) {
>     int max = Arrays.stream(piles).max().getAsInt();
>     return firstTrue(1, max, speed -> {
>         long hours = 0;                                // 用 long 防溢出 long avoids overflow
>         for (int p : piles) {
>             hours += (p - 1) / speed + 1;              // 向上取整 ceiling division, p >= 1
>         }
>         return hours <= h;
>     });
> }
> ```

| 模板 Template              | 循环条件 Loop | 丢弃方式 Updates                             | 返回 Returns                         |
| -------------------------- | ------------- | -------------------------------------------- | ------------------------------------ |
| 准确值 Exact value         | `low <= high` | `high = mid - 1`, `low = mid + 1`            | 在循环里返回 inside the loop         |
| 边界 Boundary              | `low < high`  | `high = mid`, `low = mid + 1`                | 循环结束后返回 after the loop: `low` |
| 记录答案 Record the answer | `low <= high` | `ans = mid; high = mid - 1`, `low = mid + 1` | 循环结束后返回 after the loop: `ans` |

记录答案是边界写法的另一种形式（[[Koko Eating Bananas|875. 爱吃香蕉的珂珂 Koko Eating Bananas]] 用的就是它）：可行的值先存起来，就可以放心排除。
Recording the answer is another form of the boundary search, used in [[Koko Eating Bananas|875. 爱吃香蕉的珂珂 Koko Eating Bananas]]: once a working value is saved, it's safe to drop it from the range.

## 5. ⏱️ 复杂度 Complexity

n 是搜索空间的大小，即 `high - low + 1`；C 是判断一次的代价。
n is the size of the search space, `high - low + 1`, and C is the cost of one check.

| 情况 Case                          | ⏱️ Time        | 🗄️ Extra space                              |
| ---------------------------------- | -------------- | ------------------------------------------- |
| 判断是常数时间 Constant-time check | O(log n)       | O(1)                                        |
| 一般情况 General case              | O(C · log n)   | 判断函数所需的空间 whatever the check needs |
| 875（共 m 堆 m piles）             | O(m · log max) | O(1)                                        |

- **为什么是对数 Why it's logarithmic:** 每次至少去掉一半，最多猜 ⌊log₂ n⌋ + 1 次。范围 15 最多 4 次，100 最多 7 次，10⁹ 最多 30 次。
  Each guess removes at least half, so you need at most ⌊log₂ n⌋ + 1 guesses: 4 for a range of 15, 7 for 100 and 30 for 10⁹.
- **递归写法 Recursive version:** 时间相同，但递归栈要占对数级空间。
  The time is the same, but the recursion stack takes O(log n) space.

## 6. ⚠️ 常见坑 Common Pitfalls

- **整数溢出 Integer overflow:** `(low + high) / 2` 在上限接近 2³¹ − 1 时会溢出（[[Guess Number Higher or Lower|374]] 就会），改用 `low + (high - low) / 2`。
  `(low + high) / 2` overflows when the limit is near 2³¹ − 1 (as in [[Guess Number Higher or Lower|374]]); use `low + (high - low) / 2`.
- **返回值含义相反 Flipped return values:** 先看清接口。力扣 374 的 `guess(num)` 在猜**大**了时返回 `-1`，和本文的 `isCorrect` 正好相反。
  Read the API first. In LeetCode 374, `guess(num)` returns `-1` when your guess is too **big**, the opposite of `isCorrect` here.
- **死循环 Infinite loops:** `high = mid` 要配 `low < high`；如果写 `low = mid`，中点必须向上取整，即 `low + (high - low + 1) / 2`。
  Pair `high = mid` with `low < high`. If you write `low = mid`, round the midpoint up: `low + (high - low + 1) / 2`.
- **漏掉最后一个值 Missing the last value:** 找准确值时写成 `low < high`，只剩一个候选时就不检查了。
  In the exact-value template, `low < high` stops before checking the final candidate.
- **范围定错 Wrong bounds:** 答案不在 `[low, high]` 里就找不到；边界模板还会返回一个错误的值，而不是 `-1`。
  If the answer lies outside `[low, high]` you can't find it, and the boundary template returns a wrong value instead of `-1`.
- **判断函数里溢出 Overflow inside the check:** 例如 69 题的 `mid * mid`，先转成 `long`。
  For example `mid * mid` in problem 69: cast to `long` first.
- **重复元素 Duplicates:** 有重复时，准确值模板返回的不一定是第一个。要找第一个或最后一个，用边界模板（34）。
  With duplicates, the exact-value template may not return the first match. To find the first or last one, use the boundary template (34).
- **数组没排序 Unsorted array:** 结果不可靠。只查一次时，直接线性扫描 O(n) 比先排序更划算。
  The result is unreliable. For a single lookup, an O(n) scan beats sorting first.

> [!warning] 对原文的更正 Clarifications to the lesson text
>
> - **溢出 Overflow:** 原文用 `(low + high) / 2`，小范围没问题，大范围会溢出，这里已改。
>   The lesson uses `(low + high) / 2`, which is fine for small ranges but overflows on large ones, so it's changed here.
> - **重复调用 Repeated calls:** 原文每轮最多调用两次 `isCorrect(mid)`。判断可能很贵，存下结果只调用一次。
>   The lesson calls `isCorrect(mid)` up to twice per round. The check may be expensive, so store the result and call it once.
> - **复杂度 Complexity:** 原文的 O(log n) 假设判断是常数时间，否则要乘上判断的代价。
>   The lesson's O(log n) assumes a constant-time check; otherwise multiply by the cost of the check.
> - **和归并排序的类比 The merge sort comparison:** 数组课说两者的工作很像，其实只是对半拆的**层数**一样。二分每层只看一个元素，所以是 O(log n)；归并每层要处理全部元素，所以是 O(n log n)。
>   The array lesson says the work is very similar, but only the **number of halvings** matches. Binary search looks at one element per level, giving O(log n); merge sort processes every element per level, giving O(n log n).
> - **值域也有目标 A range still has a target:** 数组课说值域二分没有明确的目标，其实目标存在，只是藏在判断函数后面。
>   The array lesson says a range search has no specific target. There is one; it's just hidden behind the check.

## 7. ❓ 复习题 Review Questions

**Q1.** 没有数组也能二分吗？前提是什么？ Can you binary search without an array, and what does it require?

> [!success]- 答案 Answer
> 能。需要一个有界的搜索空间，以及单调的反馈：猜一次就能排除一半，并且不会误删答案。
> Yes. You need a bounded search space and monotonic feedback: each guess must rule out half without ever discarding the answer.

**Q2.** 为什么写 `low + (high - low) / 2`？ Why write `low + (high - low) / 2`?

> [!success]- 答案 Answer
> 两个数都很大时，相加会超过 `int` 上限变成负数。先减再加，在非负范围里不会溢出。如果范围从很小的负数到很大的正数，减法也可能溢出，这时用 `long`。
> When both are large, their sum exceeds the `int` limit and turns negative. Subtracting first can't overflow for non-negative bounds. If the range runs from a very negative to a very positive number, the subtraction can overflow too, so use `long`.

**Q3.** 什么时候用 `high = mid`，什么时候用 `high = mid - 1`？ When do you use `high = mid`, and when `high = mid - 1`?

> [!success]- 答案 Answer
> 看 `mid` 还可不可能是答案。找准确值时，猜大了就说明它不是答案，可以丢掉，用 `mid - 1`。找第一个可行值时，可行的 `mid` 可能就是答案，必须留着，用 `mid`。
> Ask whether `mid` could still be the answer. In an exact search, a guess that is too big is not the answer, so drop it with `mid - 1`. When looking for the first value that works, a working `mid` may be the answer, so keep it with `mid`.

**Q4.** 怎么看出一道题可以“对答案二分”？ How do you spot a "binary search on the answer" problem?

> [!success]- 答案 Answer
> 题目求最小或最大的可行值；给定一个候选值，检查它是否可行很容易；并且可行性单调，从某个值开始全都可行（或全都不可行）。
> It asks for the smallest or largest value that works, checking one candidate is easy, and feasibility is monotonic: from some value on, everything works (or everything fails).

**Q5.** 为什么数组二分的循环条件是 `left <= right`？ Why does the array version loop while `left <= right`?

> [!success]- 答案 Answer
> 两端都包含在范围里，所以 `left == right` 时还剩一个元素没检查。写成 `<` 会漏掉它，例如在 `[5]` 里找 5 会错误地返回 `-1`。
> Both ends are inclusive, so when `left == right` one element is still unchecked. With `<` you'd skip it: searching for 5 in `[5]` would wrongly return `-1`.

## 8. 🧩 经典题 Practice Problems

| 题目 Problem                                                                      | 练的是什么 What it practices                                                                                 | 难度 Difficulty |
| --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | --------------- |
| 704. Binary Search                                                                | 有序数组上的准确值模板 the exact-value template on a sorted array                                            | Easy            |
| ✅ [[Guess Number Higher or Lower\|374. 猜数字大小 Guess Number Higher or Lower]] | 和本课的猜数字一样，注意返回值和溢出 the guessing game from this lesson; mind the return values and overflow | Easy            |
| ✅ [[First Bad Version\|278. 第一个错误的版本 First Bad Version]]                 | 边界模板 the boundary template                                                                               | Easy            |
| 35. Search Insert Position                                                        | 找不到时返回 `left` Return `left` when it's missing                                                          | Easy            |
| 34. Find First and Last Position                                                  | 有重复元素，两次边界二分 duplicates, so two boundary searches                                                | Medium          |
| 69. Sqrt(x)                                                                       | 找最后一个可行值 find the last value that works                                                              | Easy            |
| ✅ [[Koko Eating Bananas\|875. 爱吃香蕉的珂珂 Koko Eating Bananas]]               | 答案二分 search on the answer                                                                                | Medium          |
| 1011. Capacity To Ship Packages Within D Days                                     | 答案二分，下限是最重的包裹 search on the answer; the lower bound is the heaviest package                     | Medium          |

## 9. 🔗 相关 Related

- [[📌 算法总览]]
- 数据结构 Data structures: [[数组 Array|数组 Array]]（有序数组支持随机访问 sorted arrays with random access）
- 对比 Compare with: [[双指针 Two Pointers|双指针 Two Pointers]]（相向指针每次排除一个，二分每次排除一半 opposite pointers drop one candidate per step, binary search drops half）
- 递归写法 Recursive version: [[递归 Recursion|递归 Recursion]]
- 复杂度 Complexity: [[复杂度分析 Big-O|复杂度分析 Big-O]]（对数时间的标准例子 the textbook logarithmic example）
