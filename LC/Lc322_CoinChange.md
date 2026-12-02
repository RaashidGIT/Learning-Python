# 322. Coin Change

**Difficulty:** Medium | **Topics:** Array, Dynamic Programming, Breadth-First Search

**Link:** https://leetcode.com/problems/coin-change/

---

## Problem Description

You are given an integer array `coins` representing coins of different denominations and an integer `amount` representing a total amount of money.

Return the **fewest number of coins** needed to make up that amount. If that amount cannot be made up by any combination of the coins, return `-1`.

You may assume you have an **infinite number of each kind of coin**.

**Example 1**
```
Input: coins = [1,2,5], amount = 11
Output: 3
Explanation: 11 = 5 + 5 + 1
```

**Example 2**
```
Input: coins = [2], amount = 3
Output: -1
```

**Example 3**
```
Input: coins = [1], amount = 0
Output: 0
```

**Constraints**
- `1 <= coins.length <= 12`
- `1 <= coins[i] <= 2^31 - 1`
- `0 <= amount <= 10^4`

---

## Intuition and Key Insight

To make amount `a`, the last coin you add is some coin `c`, and before it you had amount `a - c`. So the fewest coins for `a` is one more than the best among all `a - c`:

```
dp[a] = 1 + min(dp[a - c])   for every coin c <= a
```

with `dp[0] = 0`. Build the table from small amounts up, so every `dp[a - c]` is already known.

**Why greedy fails:** taking the largest coin first is not always optimal. With `coins = [1, 3, 4]` and `amount = 6`, greedy gives `4 + 1 + 1` (3 coins), but `3 + 3` uses only 2. That is why this needs DP.

Your solution marks unreachable amounts with `amount + 1`, a value larger than any real answer (the most coins you could ever need is `amount`, using all 1s). That acts as "infinity" without needing `float('inf')`.

**Pattern to recognize:** "minimum number of items to reach a target, with unlimited reuse" → unbounded knapsack style DP over the target amount.

---

## Approaches

### 1. Brute Force: Plain Recursion

```python
class Solution:
    def coinChange(self, coins: List[int], amount: int) -> int:
        def dfs(rem: int) -> int:
            if rem == 0:
                return 0
            if rem < 0:
                return float('inf')
            return 1 + min(dfs(rem - c) for c in coins)

        res = dfs(amount)
        return res if res != float('inf') else -1
```

- **Time:** O(S^n) roughly, where S is the amount and n the number of coins, since the same remainders are recomputed many times
- **Space:** O(S) for the recursion depth
- **Verdict:** Correct but exponential. Mention it, then add memoization.

### 2. Top-Down DP (Memoization)

```python
class Solution:
    def coinChange(self, coins: List[int], amount: int) -> int:
        memo = {}

        def dfs(rem: int) -> int:
            if rem == 0:
                return 0
            if rem < 0:
                return float('inf')
            if rem in memo:
                return memo[rem]
            memo[rem] = 1 + min(dfs(rem - c) for c in coins)
            return memo[rem]

        res = dfs(amount)
        return res if res != float('inf') else -1
```

- **Time:** O(S x n), since each amount is solved once and tries every coin
- **Space:** O(S) for the memo and recursion
- **Verdict:** Fixes the blowup. Recursion depth can reach 10^4 (when a 1-coin exists), which risks Python's recursion limit.

### 3. Bottom-Up DP, Amount Outer Loop (Your Solution, Optimal)

```python
class Solution:
    def coinChange(self, coins: list[int], amount: int) -> int:
        dp = [amount + 1] * (amount + 1)            # amount + 1 acts as "infinity"
        dp[0] = 0                                   # zero coins make amount 0

        for a in range(1, amount + 1):
            for c in coins:
                if a - c >= 0:
                    dp[a] = min(dp[a], 1 + dp[a - c])

        return dp[amount] if dp[amount] != amount + 1 else -1
```

- **Time:** O(S x n), where S is the amount and n is the number of coins
- **Space:** O(S)
- **Verdict:** Optimal for this problem and the expected interview answer.

### 4. Bottom-Up DP, Coin Outer Loop

```python
class Solution:
    def coinChange(self, coins: List[int], amount: int) -> int:
        dp = [float('inf')] * (amount + 1)
        dp[0] = 0
        for c in coins:
            for a in range(c, amount + 1):
                dp[a] = min(dp[a], dp[a - c] + 1)
        return dp[amount] if dp[amount] != float('inf') else -1
```

- **Time:** O(S x n)
- **Space:** O(S)
- **Verdict:** Same result. Looping over coins first is the form used for **counting combinations** (LC 518), so it is worth seeing here. For a minimum, either loop order works.

### 5. BFS (Shortest Path View)

```python
from collections import deque

class Solution:
    def coinChange(self, coins: List[int], amount: int) -> int:
        if amount == 0:
            return 0
        seen = {0}
        queue = deque([0])
        steps = 0
        while queue:
            steps += 1
            for _ in range(len(queue)):
                cur = queue.popleft()
                for c in coins:
                    nxt = cur + c
                    if nxt == amount:
                        return steps
                    if nxt < amount and nxt not in seen:
                        seen.add(nxt)
                        queue.append(nxt)
        return -1
```

- **Time:** O(S x n)
- **Space:** O(S)
- **Verdict:** Treats each amount as a node and each coin as an edge, so the first time you reach `amount` is the minimum number of coins. It can exit early, and it is a good "another way to see it" answer.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| Plain recursion | O(S^n) | O(S) | TLE |
| Memoization | O(S x n) | O(S) | Recursion depth risk |
| **Bottom-up, amount loop (yours)** | **O(S x n)** | **O(S)** | **Optimal, standard** |
| Bottom-up, coin loop | O(S x n) | O(S) | Same result |
| BFS | O(S x n) | O(S) | Early exit, graph view |

*S = amount, n = number of coins.*

---

## Walkthrough (Your Solution)

`coins = [1, 2, 5]`, `amount = 11`. Sentinel value is `12`.

| a | Best coin choice | dp[a] |
|---|---|---|
| 0 | base case | 0 |
| 1 | 1 + dp[0] | 1 |
| 2 | 1 + dp[0] (coin 2) | 1 |
| 3 | 1 + dp[1] or 1 + dp[2] | 2 |
| 4 | 1 + dp[2] | 2 |
| 5 | 1 + dp[0] (coin 5) | 1 |
| 6 | 1 + dp[5] | 2 |
| 7 | 1 + dp[5] (coin 2) | 2 |
| 8 | 1 + dp[6] or 1 + dp[3] | 3 |
| 9 | 1 + dp[7] | 3 |
| 10 | 1 + dp[5] (coin 5) | 2 |
| 11 | 1 + dp[10] | **3** |

Result: `3` (5 + 5 + 1).

Unreachable case, `coins = [2]`, `amount = 3`: `dp[1]` stays `4` (no coin fits), `dp[2] = 1`, and `dp[3]` tries `1 + dp[1] = 5`, which is not less than `4`. So `dp[3] = 4 = amount + 1`, and the function returns `-1`.

---

## Why It Works

`dp[a]` is the minimum coins for exactly `a`. Any optimal solution for `a` ends with some coin `c`, and the rest is an optimal solution for `a - c` (**optimal substructure**). Trying every coin covers every possibility, and processing amounts in increasing order guarantees `dp[a - c]` is final before it is used.

**Why `amount + 1` works as infinity:** the largest sensible answer is `amount` (all 1-coins), so `amount + 1` can never be a real result. Adding 1 to it still gives a value at least `amount + 1`, so unreachable states never look better than reachable ones.

---

## Edge Cases and Pitfalls

- **`amount = 0`:** the answer is `0`. The array has length 1, the loop doesn't run, and `dp[0] = 0` is returned.
- **No solution** (`coins = [2]`, `amount = 3`): return `-1`, which is the purpose of the final sentinel check.
- **Single coin equal to the amount** (`[5]`, `amount = 5`): returns `1`.
- **Coins larger than the amount:** skipped by the `a - c >= 0` check. Coins can be as large as 2^31 - 1, so this guard matters.
- **Greedy trap** (`[1,3,4]`, `amount = 6`): the answer is 2, not 3.
- **Initializing with 0 instead of a large value:** `min` would never improve it, and every answer would be wrong.
- **Using `float('inf')` with `+ 1`:** works in Python (`inf + 1` is `inf`), but in C++ with `INT_MAX` it overflows. Use `amount + 1` as the sentinel.
- **Unsorted coins:** no problem for the DP, since every coin is tried at each amount.
- **Duplicate coins:** harmless.
- **Style note:** your code is correct and clean. There is a trailing space after `dp[a - c])`, and `list[int]` needs Python 3.9+ (LeetCode's template uses `List[int]`).

---

## Interview Follow-Ups

- **"Count the number of ways to make the amount?"** Coin Change II (LC 518). Loop coins on the outside so combinations are not double counted as permutations.
- **"Count ordered sequences instead?"** Combination Sum IV (LC 377), with the amount loop on the outside.
- **"Return the actual coins used?"** Store, for each amount, the coin that gave the best value, then walk back from `amount`.
- **"What if each coin can be used only once?"** 0/1 knapsack, iterating the amount **downward** in the inner loop.
- **"Why doesn't greedy work?"** Give the `[1,3,4]`, 6 counterexample. Greedy works only for special coin systems (like US coins).
- **"Can you reduce time?"** Sort coins and break early when `c > a`, or use BFS with early exit.
- **"What if the amount is huge?"** The table is O(S) memory. For very large amounts with small coins, use a number-theoretic shortcut for large values, which is beyond a typical interview.

---

## Related Problems

- **518. Coin Change II:** count combinations
- **377. Combination Sum IV:** count ordered sequences
- **279. Perfect Squares:** the same DP with square numbers as coins
- **139. Word Break:** reachability DP over prefixes
- **70. Climbing Stairs:** the same recurrence with counting
- **300. Longest Increasing Subsequence:** another classic 1D DP
- **416. Partition Equal Subset Sum:** 0/1 knapsack
- **474. Ones and Zeroes:** 2D knapsack
- **983. Minimum Cost For Tickets:** DP over days

---
