---
title: "88. 合并两个有序数组 Merge Sorted Array"
aliases:
  - 合并两个有序数组
  - Merge Sorted Array
  - LeetCode 88
tags:
  - LeetCode
  - Interview-Prep
  - Array
  - Two-Pointers
  - Sorting
  - Easy
difficulty: Easy
pattern: "Two Pointers / Merge from the Back"
link: https://leetcode.com/problems/merge-sorted-array/
status: 🟡 review
created: 2026-12-08
publish: true
last-reviewed: 2026-12-08
---

# 🔀 88. 合并两个有序数组 Merge Sorted Array

> [!abstract] TL;DR
> 归并排序的合并步骤，但**从后往前**：`nums1` 的空位在末尾，每次把两边较大的数放到 `k`。写入位置总在 `i` 后面，所以不会覆盖还没比较的数，也不需要额外数组。
> The merge step of merge sort, but **from the back**: `nums1`'s free slots are at the end, so put the larger of the two tails at `k` each time. The write position always stays ahead of `i`, so nothing unread gets overwritten and no extra array is needed. ⏱️ O(m + n) · 🗄️ O(1)

## 1. 📋 题目 Problem

`nums1` 和 `nums2` 都按非递减排好序。`nums1` 长度为 `m + n`，前 `m` 个是有效元素，后 `n` 个是占位的 0；`nums2` 有 `n` 个元素。把 `nums2` 合并进 `nums1`，结果仍有序，原地修改，不返回任何东西。
`nums1` and `nums2` are sorted in non-decreasing order. `nums1` has length `m + n`: the first `m` are real values and the last `n` are placeholder zeros; `nums2` has `n` elements. Merge `nums2` into `nums1` so the result stays sorted, in place, returning nothing.

| 输入 Input | 输出 Output |
| --- | --- |
| `nums1 = [10,20,20,40,0,0], m = 4, nums2 = [1,2], n = 2` | `[1,2,10,20,20,40]` |
| `nums1 = [0,0], m = 0, nums2 = [1,2], n = 2` | `[1,2]` |

约束 Constraints: 0 ≤ `m`, `n` ≤ 200, 1 ≤ `m + n` ≤ 200, `nums1.length == m + n`, `nums2.length == n`, -10⁹ ≤ `nums1[i]`, `nums2[i]` ≤ 10⁹.

## 2. 💡 思路 Intuition

- **关键观察 Key insight:** 从前往后合并会覆盖 `nums1` 里还没比较的数；而 `nums1` 的末尾是空的，从后往前放最大的就不会冲突。
  Merging front to back would overwrite values in `nums1` that haven't been compared yet; the end of `nums1` is empty, so placing the largest values from the back never collides.
- **套路 Pattern:** 双指针（两个输入各一个）加一个写指针，从后往前。
  Two pointers (one per input) plus a write pointer, moving from the back.

## 3. 🐢 暴力解 Brute Force

- **拷贝后排序 Copy then sort:** 把 `nums2` 拷到 `nums1` 末尾再 `Arrays.sort(nums1)`，时间 O((m + n) log(m + n))，没用上两边已有序。
  Copy `nums2` into the tail of `nums1`, then `Arrays.sort(nums1)`. ⏱️ O((m + n) log(m + n)), ignores that both inputs are already sorted.
- **从前往后 Front to back:** 先把 `nums1` 的前 `m` 个复制出来，再正常合并，时间 O(m + n)，但要 O(m) 额外空间。
  Copy the first `m` elements of `nums1` aside, then merge normally. ⏱️ O(m + n) but 🗄️ O(m) extra.

## 4. 🚀 最优解 Optimal Solution

我的解法 (My solution, Java):

```java
class Solution {
    /**
     * 思路：从后往前 merge（merge sort 的 merge 步骤）
     * Idea: merge from the back (the merge step of merge sort)
     *
     * 为什么从后往前 Why from the back:
     * - nums1 的空位在末尾，每次把较大的数放到最后
     *   nums1's free slots are at the end; place the larger value there each time
     * - 写入位置 k 总在 i 后面（k = i + j + 1），不会覆盖还没比较的 nums1 元素
     *   k always stays ahead of i (k = i + j + 1), so unread nums1 values are never overwritten
     * - 不需要额外数组，空间 O(1)
     *   no extra array, O(1) space
     *
     * 时间 O(m + n)，空间 O(1)
     */
    public void merge(int[] nums1, int m, int[] nums2, int n) {
        int i = m - 1;      // nums1 有效部分的末尾 end of nums1's real values
        int j = n - 1;      // nums2 的末尾 end of nums2
        int k = m + n - 1;  // nums1 中要写入的位置 next write position in nums1

        // 只要 nums2 还有数没放，就继续 keep going while nums2 has values left
        // - nums2 先放完（j < 0）：nums1 剩下的本来就在正确位置，不用动
        //   nums2 done first: the rest of nums1 is already in place
        // - nums1 先用完（i < 0）：继续把 nums2 剩下的放进去
        //   nums1 done first: copy the rest of nums2
        while (j >= 0) {
            // i >= 0 必须写在前面 i >= 0 must come first:
            // nums1 可能先用完（如 m = 0，或 nums2 的数都更小），这时 i = -1
            // && 短路，i < 0 时不会执行 nums1[i]，避免越界 (short-circuit avoids nums1[-1])
            // 例：nums1 = [10,20,0,0]，nums2 = [1,2]
            //     放完 20、10 后 i = -1，之后走 else，放 2、1
            if (i >= 0 && nums1[i] >= nums2[j]) {
                nums1[k] = nums1[i];  // 注意是 nums1[i]，不是 nums2[i] (nums1[i], not nums2[i])
                i--;
            } else {
                nums1[k] = nums2[j];
                j--;
            }
            k--;
        }
    }
}
```

- ⏱️ Time: O(m + n)：每轮写入一个位置，最多 `m + n` 轮 one slot is written per round, at most `m + n` rounds
- 🗄️ Space: O(1)：只有三个指针 only three pointers

> [!example] 走一遍 Trace: `nums1 = [10,20,20,40,0,0], m = 4, nums2 = [1,2]`
>
> | `i` | `j` | `k` | 比较 Compare | 写入 Write | `nums1` |
> | --- | --- | --- | --- | --- | --- |
> | 3 | 1 | 5 | `40 >= 2` ✓ | 40 | `[10,20,20,40,0,40]` |
> | 2 | 1 | 4 | `20 >= 2` ✓ | 20 | `[10,20,20,40,20,40]` |
> | 1 | 1 | 3 | `20 >= 2` ✓ | 20 | `[10,20,20,20,20,40]` |
> | 0 | 1 | 2 | `10 >= 2` ✓ | 10 | `[10,20,10,20,20,40]` |
> | -1 | 1 | 1 | `i < 0` | 2 | `[10,2,10,20,20,40]` |
> | -1 | 0 | 0 | `i < 0` | 1 | `[1,2,10,20,20,40]` |
>
> 中间状态里有重复的数是正常的：被覆盖的位置都已经读过了。
> Duplicates in the middle states are fine: every overwritten slot had already been read.

> [!note] 其他写法 Alternatives
> **循环写成 `k >= 0` Loop on `k >= 0`:** 也对，但要在 `j < 0` 时也判断，比 `while (j >= 0)` 多做无用功；`j` 用完时 `nums1` 剩下的已经就位。
> Also correct, but it needs a `j < 0` check too and does useless copies; once `j` runs out, the rest of `nums1` is already in place.

## 5. ⚠️ 易错点 Edge Cases & Pitfalls

- [x] 先判断 `i >= 0` Check `i >= 0` first: 靠 `&&` 短路避免 `nums1[-1]` 越界 → `&&` short-circuits so `nums1[-1]` is never read
- [x] `nums1` 为空 `nums1` is empty (`m = 0`): `i = -1`，一直走 `else`，把 `nums2` 整个拷进去 → `i = -1`, so every round takes the `else` and copies all of `nums2`
- [x] `nums2` 为空 `nums2` is empty (`n = 0`): 循环一次都不执行，`nums1` 不变 → the loop never runs and `nums1` stays as is
- [x] 不用收尾 No cleanup loop: `nums2` 放完时 `nums1` 剩下的本来就在原位 → when `nums2` is done, the rest of `nums1` is already in place
- [x] 下标写错 Index typo: 取 `nums1[i]` 时容易误写成 `nums2[i]` → it's easy to write `nums2[i]` when you mean `nums1[i]`
- [x] 相等时的稳定性 Ties and stability: 从后往前时 `>=` 会把 `nums1` 的相等元素放在后面。对 `int` 没区别；如果要稳定（`nums1` 的在前），从后往前时要用 `>`，让 `nums2` 先放 → from the back, `>=` puts `nums1`'s equal value later. It doesn't matter for `int`s; for a stable merge (`nums1`'s first), use `>` so `nums2`'s value is placed first

## 6. 🔁 进阶 Follow-ups

| 题目 Problem | 和本题的关系 Connection |
| --- | --- |
| [[Merge Two Sorted Lists\|21. 合并两个有序链表 Merge Two Sorted Lists]] | 链表版的合并，改指针就行 the linked-list version, relinking nodes |
| [[LeetCode 题库/Merge Sort\|归并排序题 Merge Sort (NeetCode)]] | 完整的归并排序，合并用的是额外空间 full merge sort, merging through extra space |
| 977. Squares of a Sorted Array | 同样从后往前填最大值 also fills the largest value from the back |
| [[Merge k Sorted Lists\|23. 合并 K 个升序链表 Merge k Sorted Lists]] | 多路合并 k-way merge (Hard) |

## 7. ❓ 复习题 Review Questions

**Q1.** 为什么要从后往前合并？ Why merge from the back?

> [!success]- 答案 Answer
> `nums1` 的空位在末尾。从前往后会把 `nums1` 里还没比较的数覆盖掉；从后往前，写入位置 `k = i + j + 1`，只要 `nums2` 还有数（`j >= 0`），`k` 就在 `i` 后面，不会覆盖未读的数。
> `nums1`'s free space is at the end. Front to back would overwrite unread values in `nums1`; from the back, the write position is `k = i + j + 1`, so as long as `nums2` has values left (`j >= 0`), `k` stays ahead of `i` and never hits an unread value.

**Q2.** 为什么循环条件只看 `j >= 0`？ Why does the loop only check `j >= 0`?

> [!success]- 答案 Answer
> `nums2` 放完后，`nums1` 剩下的元素本来就在最前面、已经有序，不用再动。反过来 `nums1` 先用完时，`i >= 0 &&` 让循环一直取 `nums2`。
> Once `nums2` is placed, the remaining `nums1` values are already at the front and sorted, so nothing moves. If `nums1` runs out first, `i >= 0 &&` makes the loop keep taking from `nums2`.

**Q3.** 和归并排序的合并有什么不同？ How does this differ from merge sort's merge?

> [!success]- 答案 Answer
> 归并排序从前往后合并进临时数组，要 O(n) 额外空间；这里目标数组末尾正好有 `n` 个空位，从后往前就能原地合并，O(1) 空间。
> Merge sort merges front to back into a buffer with O(n) extra space; here the target already has `n` free slots at its end, so merging from the back works in place with O(1) space.

## 8. 🔗 相关题目 Related

- [[📌 LeetCode 总览]]
- 🧠 概念 Concepts: [[双指针 Two Pointers|双指针 Two Pointers]]（两个输入各一个指针，从后往前 one pointer per input, from the back） · [[归并排序 Merge Sort|归并排序 Merge Sort]]（本题就是合并那一步 this is its merge step） · [[数组 Array|数组 Array]]（原地写入，利用末尾空位 in-place writes into the free tail） · [[复杂度分析 Big-O|复杂度分析 Big-O]]（用已有序省掉排序：O(m + n) 而不是 O((m + n) log(m + n)) Sorted input saves the sort: O(m + n) instead of O((m + n) log(m + n))）
- 上一题 Previous: [[LeetCode 题库/Merge Sort|归并排序题 Merge Sort (NeetCode)]]（完整的归并排序 full merge sort）
- 下一题 Next: [[Merge k Sorted Lists|23. 合并 K 个升序链表 Merge k Sorted Lists]]（k 路合并，像归并排序一样两两合并 a k-way merge, pairing lists like merge sort）

## 9. 🔁 复习记录 Review Log

| 📅 Date | ⏱️ Time spent | ✅ Solved alone? | 📝 Notes |
| --- | --- | --- | --- |
| 2026-12-08 |  | ✅ | 从后往前放大的，`i >= 0` 写在前面 Fill the larger from the back; put `i >= 0` first |
