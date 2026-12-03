# 62. Unique Paths

**Difficulty:** Medium | **Topics:** Math, Dynamic Programming, Combinatorics

**Link:** https://leetcode.com/problems/unique-paths/

---

## Problem Description

There is a robot on an `m x n` grid. The robot starts at the **top-left** corner (`grid[0][0]`) and wants to reach the **bottom-right** corner (`grid[m - 1][n - 1]`). The robot can only move **right** or **down** at any point in time.

Given the two integers `m` and `n`, return the **number of possible unique paths** the robot can take to reach the bottom-right corner.

**Example 1**
```
Input: m = 3, n = 7
Output: 28
```

**Example 2**
```
Input: m = 3, n = 2
Output: 3
Explanation: From the top-left corner, there are a total of 3 ways to reach the bottom-right corner:
1. Right -> Down -> Down
2. Down -> Down -> Right
3. Down -> Right -> Down
```

**Constraints**
- `1 <= m, n <= 100`
- The answer will be less than or equal to `2 * 10^9`.

---

## Intuition and Key Insight

To reach a cell, the robot's last move came from the cell **above** or the cell to the **left**. So:

```
paths(i, j) = paths(i - 1, j) + paths(i, j - 1)
```

The first row and first column each have exactly 1 path (all rights, or all downs). This is the same recurrence as Pascal's triangle, which hints at a closed form.

Each row depends only on the row above it, so you only need to keep **one row** at a time. Your solution does exactly this: `row` is the previous row, `newRow` is the current one, and the right-to-left fill uses `newRow[j + 1]` (the cell to the "left" in the mirrored sense) and `row[j]` (the cell above).

**Combinatorial view:** every path has exactly `m - 1` downs and `n - 1` rights, in any order, so the answer is `C(m + n - 2, m - 1)`.

**Pattern to recognize:** "count paths in a grid with limited moves" → 2D DP, compressible to 1D, or a binomial coefficient.

---

## Approaches

### 1. Brute Force: Recursion

```python
class Solution:
    def uniquePaths(self, m: int, n: int) -> int:
        def dfs(i: int, j: int) -> int:
            if i == m - 1 or j == n - 1:
                return 1                            # only one straight path remains
            return dfs(i + 1, j) + dfs(i, j + 1)

        return dfs(0, 0)
```

- **Time:** O(2^(m + n)), since the same cells are recomputed many times
- **Space:** O(m + n) for the recursion depth
- **Verdict:** Correct but exponential, so it times out on larger grids. Mention it, then add memoization.

### 2. Top-Down DP (Memoization)

```python
class Solution:
    def uniquePaths(self, m: int, n: int) -> int:
        memo = {}

        def dfs(i: int, j: int) -> int:
            if i == m - 1 or j == n - 1:
                return 1
            if (i, j) not in memo:
                memo[(i, j)] = dfs(i + 1, j) + dfs(i, j + 1)
            return memo[(i, j)]

        return dfs(0, 0)
```

- **Time:** O(m x n)
- **Space:** O(m x n)
- **Verdict:** Each cell is solved once. Recursion depth is at most about 200, which is safe.

### 3. Bottom-Up DP, Full 2D Table

```python
class Solution:
    def uniquePaths(self, m: int, n: int) -> int:
        dp = [[1] * n for _ in range(m)]            # first row and column are all 1
        for i in range(1, m):
            for j in range(1, n):
                dp[i][j] = dp[i - 1][j] + dp[i][j - 1]
        return dp[m - 1][n - 1]
```

- **Time:** O(m x n)
- **Space:** O(m x n)
- **Verdict:** The clearest version, and the stepping stone to the space-optimized one.

### 4. Rolling Row (Your Solution)

```python
class Solution:
    def uniquePaths(self, m: int, n: int) -> int:
        row = [1] * n                               # the previous row (starts as row 0)

        for i in range(m - 1):
            newRow = [1] * n                        # last column is always 1
            for j in range(n - 2, -1, -1):          # fill right to left
                newRow[j] = newRow[j + 1] + row[j]  # (cell on the right) + (cell above)
            row = newRow
        return row[0]
```

<img width="1210" height="668" alt="image" src="https://github.com/user-attachments/assets/466176b0-eab2-4159-a3bb-e7c1e95516fc" />


- **Time:** O(m x n)
- **Space:** O(n)
- **Verdict:** Optimal for the DP family, and your complexity comments are correct. Your version mirrors the grid, so the "start" is effectively at the right end and the answer ends up in `row[0]`. By symmetry the count is the same.

### 5. Single Array, In Place (Cleanest O(n))

```python
class Solution:
    def uniquePaths(self, m: int, n: int) -> int:
        dp = [1] * n
        for _ in range(1, m):
            for j in range(1, n):
                dp[j] += dp[j - 1]                  # dp[j] is "above", dp[j - 1] is "left"
        return dp[-1]
```

- **Time:** O(m x n)
- **Space:** O(n)
- **Verdict:** Same idea with no second list. Updating in place works because `dp[j]` still holds the value from the row above when it is read. Using `min(m, n)` as the array length reduces space further.

### 6. Combinatorics (Optimal, O(min(m, n)))

```python
from math import comb

class Solution:
    def uniquePaths(self, m: int, n: int) -> int:
        return comb(m + n - 2, m - 1)
```

Manual version without `math.comb`:

```python
class Solution:
    def uniquePaths(self, m: int, n: int) -> int:
        k = min(m - 1, n - 1)
        total = m + n - 2
        res = 1
        for i in range(1, k + 1):
            res = res * (total - k + i) // i        # multiply first, then divide: always exact
        return res
```

- **Time:** O(min(m, n))
- **Space:** O(1)
- **Verdict:** The fastest approach. Each path is a sequence of `m + n - 2` moves where you choose which `m - 1` are downs. The running product stays an exact integer at every step because after `i` steps `res` equals `C(total - k + i, i)`.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| Recursion | O(2^(m+n)) | O(m + n) | TLE |
| Memoization | O(m x n) | O(m x n) | Each cell once |
| 2D table | O(m x n) | O(m x n) | Clearest |
| **Rolling row (yours)** | **O(m x n)** | **O(n)** | **Optimal DP** |
| Single array in place | O(m x n) | O(n) | Cleanest O(n) |
| **Combinatorics** | **O(min(m, n))** | **O(1)** | **Optimal overall** |

---

## Walkthrough (Your Solution)

`m = 3`, `n = 3`. Start with `row = [1, 1, 1]`, and the loop runs `m - 1 = 2` times.

**Iteration 1:** `newRow = [1, 1, 1]`, fill from `j = 1` down to `0`

| j | newRow[j + 1] | row[j] | newRow[j] |
|---|---|---|---|
| 1 | 1 | 1 | 2 |
| 0 | 2 | 1 | 3 |

`row = [3, 2, 1]`

**Iteration 2:** `newRow = [1, 1, 1]`

| j | newRow[j + 1] | row[j] | newRow[j] |
|---|---|---|---|
| 1 | 1 | 2 | 3 |
| 0 | 3 | 3 | 6 |

`row = [6, 3, 1]`

Return `row[0] = 6`, which matches `C(4, 2) = 6`.

---

## Why It Works

**Rolling row:** each cell's count is the sum of the cell above and the neighbor beside it in the same row. Since only the previous row is needed, two arrays suffice. In your version the beside-neighbor is the one to the right, because you fill right to left, and the last column is seeded with `1` (only one way along the edge).

**Why the answer is in `row[0]`:** the mirrored grid places the target at index 0, so the final value there is the total number of paths.

**Combinatorics:** a path is a string of `m + n - 2` moves, of which exactly `m - 1` are "down". Choosing their positions gives `C(m + n - 2, m - 1)`, and each choice is a distinct path.

---

## Edge Cases and Pitfalls

- **`m = 1` or `n = 1`:** exactly 1 path. With `m = 1` your loop runs 0 times and returns `row[0] = 1`. With `n = 1`, the inner loop `range(-1, -1, -1)` is empty, so `row` stays `[1]` and returns 1.
- **`m = 1, n = 1`:** 1 path (already at the goal).
- **Initializing `newRow` with 0 instead of 1:** loses the last-column base case, giving wrong answers.
- **Off-by-one on the outer loop:** it must run `m - 1` times, since the first row is the initial `row`.
- **Mixing up `m` and `n`:** `m` is rows, `n` is columns. The answer is symmetric, `C(m + n - 2, m - 1) = C(m + n - 2, n - 1)`, so swapped arguments still give the right number, but the loop shapes change.
- **Division before multiplication** in the manual binomial truncates and gives wrong values.
- **Overflow:** none in Python. The answer is at most 2 x 10^9, which just fits in a signed 32-bit int in other languages, but intermediate products in the combinatorial version do not, so use 64-bit there.
- **Style note:** your code is correct and clean. The complexity comments are accurate. `newRow` and `row` are clear names, and the code could swap in `[1] * n` once and reuse it, but it is fine as is.

---

## Interview Follow-Ups

- **"What if there are obstacles?"** Unique Paths II (LC 63): set `dp = 0` on blocked cells.
- **"What if you can also move diagonally?"** Add `dp[i-1][j-1]` to the recurrence (Delannoy numbers).
- **"Minimum cost path instead of count?"** Minimum Path Sum (LC 64), with `min` instead of `+`.
- **"Return one actual path?"** Backtrack through the DP table, or build the string of `D` and `R` moves.
- **"Count paths with k turns?"** Add a state for direction and turn count.
- **"What if the grid is huge, with the answer modulo a prime?"** Use the binomial formula with factorials and modular inverses.
- **"Can you reduce space further?"** Yes, use `min(m, n)` as the array length, or the O(1) combinatorial formula.

---

## Related Problems

- **63. Unique Paths II:** with obstacles
- **64. Minimum Path Sum:** minimize cost instead of counting
- **120. Triangle:** DP down a triangle
- **118. Pascal's Triangle:** the same recurrence
- **70. Climbing Stairs:** a 1D version of path counting
- **174. Dungeon Game:** DP from the bottom-right corner
- **221. Maximal Square:** 2D DP on a grid
- **741. Cherry Pickup:** two simultaneous paths
- **980. Unique Paths III:** backtracking over all cells

---
