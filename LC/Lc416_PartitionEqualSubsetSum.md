# 416. Partition Equal Subset Sum

**Difficulty:** Medium | **Topics:** Array, Dynamic Programming

**Link:** https://leetcode.com/problems/partition-equal-subset-sum/

---

## Problem Description

Given an integer array `nums`, return `true` if you can partition the array into **two subsets** such that the sum of the elements in both subsets is **equal**, or `false` otherwise.

**Example 1**
```
Input: nums = [1,5,11,5]
Output: true
Explanation: The array can be partitioned as [1, 5, 5] and [11].
```

**Example 2**
```
Input: nums = [1,2,3,5]
Output: false
Explanation: The array cannot be partitioned into equal sum subsets.
```

**Constraints**
- `1 <= nums.length <= 200`
- `1 <= nums[i] <= 100`

---

## Intuition and Key Insight

Two subsets with equal sums means each has sum `total / 2`. So:

1. If `total` is odd, the answer is `False` immediately.
2. Otherwise, the problem becomes: **is there a subset of `nums` that sums to `target = total / 2`?** The other subset is automatically the rest, with the same sum.

That is the **0/1 knapsack / subset sum** problem. For each number you either take it or skip it, and you track which sums are reachable.

Your solution keeps a **set of reachable sums**. For each number, every existing sum `t` produces two new options: `t` (skip) and `t + num` (take).

**Pattern to recognize:** "split into two groups with equal or minimal-difference sums" → subset sum DP with target `total / 2`.

---

## Approaches

### 1. Brute Force: Recursion (Take or Skip)

```python
class Solution:
    def canPartition(self, nums: List[int]) -> bool:
        total = sum(nums)
        if total % 2:
            return False
        target = total // 2

        def dfs(i: int, remaining: int) -> bool:
            if remaining == 0:
                return True
            if i == len(nums) or remaining < 0:
                return False
            return dfs(i + 1, remaining - nums[i]) or dfs(i + 1, remaining)

        return dfs(0, target)
```

- **Time:** O(2^n)
- **Space:** O(n) for the recursion depth
- **Verdict:** Correct but exponential. With n up to 200 it times out. Mention it, then add memoization.

### 2. Top-Down DP (Memoization)

```python
from functools import cache

class Solution:
    def canPartition(self, nums: List[int]) -> bool:
        total = sum(nums)
        if total % 2:
            return False
        target = total // 2

        @cache
        def dfs(i: int, remaining: int) -> bool:
            if remaining == 0:
                return True
            if i == len(nums) or remaining < 0:
                return False
            return dfs(i + 1, remaining - nums[i]) or dfs(i + 1, remaining)

        return dfs(0, target)
```

- **Time:** O(n x target)
- **Space:** O(n x target)
- **Verdict:** Each `(i, remaining)` state is solved once. The recursion depth is at most 200, which is safe.

### 3. Set of Reachable Sums (Your Solution)

<img width="1152/4" height="610/4" alt="image" src="https://github.com/user-attachments/assets/73db1c4a-b9ee-4195-95b8-beb3c4f39460" />


```python
class Solution:
    def canPartition(self, nums: list[int]) -> bool:
        if sum(nums) % 2:
            return False

        dp = set()
        dp.add(0)                                   # the empty subset sums to 0
        target = sum(nums) // 2

        for i in range(len(nums) - 1, -1, -1):
            nextDP = set()
            for t in dp:
                if (t + nums[i]) == target:
                    return True                     # early exit
                nextDP.add(t + nums[i])             # take nums[i]
                nextDP.add(t)                       # skip nums[i]
            dp = nextDP
        return True if target in dp else False
```

- **Time:** O(n x target), since the set holds at most `target + 1` distinct sums
- **Space:** O(target)
- **Verdict:** Correct and clean, with a useful early exit. Sets are sparse, so they can be faster than an array when few sums are reachable. The final `target in dp` check is only reached when the early return never fired, so it effectively only matters for `target == 0` (not possible here since values are at least 1).

### 4. Boolean Array, 0/1 Knapsack (Standard Optimal)

```python
class Solution:
    def canPartition(self, nums: List[int]) -> bool:
        total = sum(nums)
        if total % 2:
            return False
        target = total // 2

        dp = [False] * (target + 1)
        dp[0] = True
        for num in nums:
            for s in range(target, num - 1, -1):    # go downward so each number is used once
                if dp[s - num]:
                    dp[s] = True
            if dp[target]:
                return True
        return dp[target]
```

- **Time:** O(n x target)
- **Space:** O(target)
- **Verdict:** The textbook answer. The inner loop must go **downward** so that `dp[s - num]` still reflects the state before the current number was added. Going upward would reuse the same number multiple times (unbounded knapsack).

### 5. Bitset (Fastest)

```python
class Solution:
    def canPartition(self, nums: List[int]) -> bool:
        total = sum(nums)
        if total % 2:
            return False
        target = total // 2

        bits = 1                                    # bit s set means sum s is reachable
        for num in nums:
            bits |= bits << num
        return (bits >> target) & 1 == 1
```

- **Time:** O(n x target / word size) in effect
- **Space:** O(target) bits
- **Verdict:** Python's big integers act as a bitset, so each number is a single shift and OR. It is a neat trick and very fast, but worth explaining carefully in an interview.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| Recursion | O(2^n) | O(n) | TLE |
| Memoization | O(n x T) | O(n x T) | Each state once |
| **Set of sums (yours)** | **O(n x T)** | **O(T)** | **Correct, early exit** |
| **Boolean array** | **O(n x T)** | **O(T)** | **Standard, downward loop** |
| Bitset | O(n x T / w) | O(T) bits | Fastest |

*T = target = total / 2. With these constraints, T is at most 200 x 100 / 2 = 10,000.*

---

## Walkthrough (Your Solution)

`nums = [1, 5, 11, 5]`, total = 22, `target = 11`. The loop processes numbers from the end.

| Number | `dp` before | New sums | `dp` after |
|---|---|---|---|
| 5 | {0} | 0+5 = 5, keep 0 | {0, 5} |
| 11 | {0, 5} | 0+11 = 11 equals target, **return True** | |

Result: `True`.

Failing case, `nums = [1, 2, 3, 5]`, total = 11 (odd), so it returns `False` immediately.

Another failing case, `nums = [1, 2, 5]`, total = 8, target = 4:

| Number | `dp` before | `dp` after |
|---|---|---|
| 5 | {0} | {0, 5} |
| 2 | {0, 5} | {0, 2, 5, 7} |
| 1 | {0, 2, 5, 7} | {0, 1, 2, 3, 5, 6, 7, 8} |

4 is never reached, so the result is `False`.

---

## Why It Works

`dp` after processing a group of numbers is exactly the set of sums achievable by choosing a subset of them. Adding a new number either leaves each sum unchanged (skip) or increases it by the number (take), which covers every subset exactly once.

**Why only `total / 2` matters:** if some subset sums to `total / 2`, the complement sums to `total - total / 2 = total / 2` as well, so both halves are equal.

**Why the odd check is safe:** two equal integer halves force an even total.

**Why the loop order of the numbers does not matter:** subset sums do not depend on the order in which elements are considered, so your reverse iteration is fine.

---

## Edge Cases and Pitfalls

- **Odd total:** return `False` immediately. This is the cheapest pruning.
- **Single element** (`[1]`): total is odd, so `False`. `[2]` has total 2 and target 1, which is unreachable, so `False`.
- **Two equal elements** (`[3, 3]`): target 3 is reached on the first number, so `True`.
- **One element larger than the target** (`[1, 1, 10]`): that element can never be used. The array version skips it automatically since the loop `range(target, num - 1, -1)` is empty.
- **Upward inner loop in the array version:** reuses numbers and gives wrong `True` answers (for example `[1, 5]`... would wrongly build 2 from 1 + 1 in the upward direction).
- **Computing `sum(nums)` twice:** harmless, but store it once in `total`.
- **Set growth:** the set cannot exceed `target + 1` elements, which is why the complexity bound holds.
- **Forgetting that subsets must be non-empty:** not an issue here, because values are positive and the target is positive, so a subset reaching the target is non-empty. The complement is non-empty as well.
- **Style note:** your code is correct. `True if target in dp else False` can be shortened to `target in dp`, and the unused `i`-based indexing could be `for num in nums`, since order does not matter. `list[int]` needs Python 3.9+ (LeetCode's template uses `List[int]`).

---

## Interview Follow-Ups

- **"Minimum difference between two subset sums?"** Last Stone Weight II (LC 1049) or the classic min-difference problem: compute reachable sums up to `total / 2` and take the largest one reachable.
- **"Partition into k equal subsets?"** LC 698, which needs backtracking with bitmask DP (NP-hard in general).
- **"Count the number of ways to reach the target?"** Target Sum (LC 494) or counting subsets: change the boolean array to counts, with `dp[s] += dp[s - num]`.
- **"Return the actual two subsets?"** Keep a 2D table or parent pointers, then backtrack from the target.
- **"Why not greedy?"** Greedy (largest first) fails: `[4, 4, 3, 3, 3, 3]`-style cases show that taking the largest items first can overshoot.
- **"Can you speed up?"** Use the bitset trick, or sort and prune, or early return when the target is hit.
- **"Is it NP-hard?"** Yes in general (Partition problem), but the DP is pseudo-polynomial in the target, which is fine for small values.

---

## Related Problems

- **494. Target Sum:** counting subsets with a given sum
- **1049. Last Stone Weight II:** minimum difference partition
- **698. Partition to K Equal Sum Subsets:** k-way partition (backtracking)
- **322. Coin Change:** unbounded knapsack, minimizing coins
- **518. Coin Change II:** unbounded knapsack, counting ways
- **474. Ones and Zeroes:** 2D 0/1 knapsack
- **39. Combination Sum:** subset sum with reuse, backtracking
- **78. Subsets:** the underlying take-or-skip structure
- **2035. Partition Array Into Two Arrays to Minimize Sum Difference:** meet in the middle

---
