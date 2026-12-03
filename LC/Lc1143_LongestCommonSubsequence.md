# 1143. Longest Common Subsequence

**Difficulty:** Medium | **Topics:** String, Dynamic Programming

**Link:** https://leetcode.com/problems/longest-common-subsequence/

---

## Problem Description

Given two strings `text1` and `text2`, return the **length of their longest common subsequence**. If there is no common subsequence, return `0`.

A **subsequence** is a new string generated from the original string with some characters (possibly none) deleted, without changing the relative order of the remaining characters. For example, `"ace"` is a subsequence of `"abcde"`.

A **common subsequence** of two strings is a subsequence that is common to both strings.

**Example 1**
```
Input: text1 = "abcde", text2 = "ace"
Output: 3
Explanation: The longest common subsequence is "ace" and its length is 3.
```

**Example 2**
```
Input: text1 = "abc", text2 = "abc"
Output: 3
```

**Example 3**
```
Input: text1 = "abc", text2 = "def"
Output: 0
```

**Constraints**
- `1 <= text1.length, text2.length <= 1000`
- `text1` and `text2` consist of only lowercase English characters.

---

## Intuition and Key Insight

Compare the strings one character at a time, using two indices `i` (in `text1`) and `j` (in `text2`). Define `LCS(i, j)` as the answer for the suffixes `text1[i:]` and `text2[j:]`.

- **Characters match** (`text1[i] == text2[j]`): they can both be part of the subsequence, so take them and continue with the rest of both strings: `1 + LCS(i + 1, j + 1)`.
- **Characters differ:** at least one of them is not used, so try skipping one from either string and take the better: `max(LCS(i + 1, j), LCS(i, j + 1))`.

Base case: if either suffix is empty, the answer is `0`.

Your solution fills this table bottom-up, from the ends of both strings toward the start, with an extra row and column of zeros representing the empty suffixes.

**Pattern to recognize:** "two sequences, match or skip" → 2D DP indexed by a position in each (Edit Distance, LCS, Distinct Subsequences).

---

## Approaches

### 1. Brute Force: Plain Recursion

```python
class Solution:
    def longestCommonSubsequence(self, text1: str, text2: str) -> int:
        def dfs(i: int, j: int) -> int:
            if i == len(text1) or j == len(text2):
                return 0
            if text1[i] == text2[j]:
                return 1 + dfs(i + 1, j + 1)
            return max(dfs(i + 1, j), dfs(i, j + 1))

        return dfs(0, 0)
```

- **Time:** O(2^(m + n)), since the same `(i, j)` pairs are recomputed many times
- **Space:** O(m + n) for the recursion depth
- **Verdict:** Correct but exponential. Mention it, then add memoization.

### 2. Top-Down DP (Memoization)

```python
from functools import cache

class Solution:
    def longestCommonSubsequence(self, text1: str, text2: str) -> int:
        @cache
        def dfs(i: int, j: int) -> int:
            if i == len(text1) or j == len(text2):
                return 0
            if text1[i] == text2[j]:
                return 1 + dfs(i + 1, j + 1)
            return max(dfs(i + 1, j), dfs(i, j + 1))

        return dfs(0, 0)
```

- **Time:** O(m x n)
- **Space:** O(m x n) for the cache, plus recursion depth up to m + n (about 2000, which can exceed Python's default recursion limit of 1000)
- **Verdict:** Each pair is solved once, but the recursion depth is a real risk in Python. Prefer the bottom-up table.

### 3. Bottom-Up DP, Full 2D Table (Your Solution)

<img width="841/2" height="680/2" alt="image" src="https://github.com/user-attachments/assets/926799bd-12ef-44ba-8653-21d316c07bd4" />

```python
class Solution:
    def longestCommonSubsequence(self, text1: str, text2: str) -> int:
        # extra row and column of zeros for the empty-suffix base case
        dp = [[0 for j in range(len(text2) + 1)] for i in range(len(text1) + 1)]

        for i in range(len(text1) - 1, -1, -1):
            for j in range(len(text2) - 1, -1, -1):
                if text1[i] == text2[j]:
                    dp[i][j] = 1 + dp[i + 1][j + 1]             # use both characters
                else:
                    dp[i][j] = max(dp[i][j + 1], dp[i + 1][j])  # skip one character

        return dp[0][0]
```

- **Time:** O(m x n)
- **Space:** O(m x n)
- **Verdict:** Optimal time and the expected interview answer. No recursion, so no depth issue.

### 4. Bottom-Up DP, Two Rows (Space Optimized)

```python
class Solution:
    def longestCommonSubsequence(self, text1: str, text2: str) -> int:
        if len(text1) < len(text2):
            text1, text2 = text2, text1             # keep the row length as the shorter string
        n = len(text2)
        prev = [0] * (n + 1)

        for i in range(len(text1) - 1, -1, -1):
            cur = [0] * (n + 1)
            for j in range(n - 1, -1, -1):
                if text1[i] == text2[j]:
                    cur[j] = 1 + prev[j + 1]
                else:
                    cur[j] = max(cur[j + 1], prev[j])
            prev = cur
        return prev[0]
```

- **Time:** O(m x n)
- **Space:** O(min(m, n))
- **Verdict:** Each row depends only on the row below it, so two rows are enough. Swapping so the shorter string indexes the row minimizes memory. This is the usual "can you reduce space?" answer, with the tradeoff that you can no longer reconstruct the subsequence itself.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| Recursion | O(2^(m+n)) | O(m + n) | TLE |
| Memoization | O(m x n) | O(m x n) | Recursion depth risk in Python |
| **2D table (yours)** | **O(m x n)** | **O(m x n)** | **Optimal time, standard** |
| **Two rows** | **O(m x n)** | **O(min(m, n))** | **Optimal space** |

*m = len(text1), n = len(text2).*

---

## Walkthrough (Your Solution)

`text1 = "abcde"`, `text2 = "ace"`. The table is 6 x 4, with the last row and column all zeros. Fill from the bottom-right.

Final table (rows `i = 0..5` for `a b c d e _`, columns `j = 0..3` for `a c e _`):

| | a (j=0) | c (j=1) | e (j=2) | _ (j=3) |
|---|---|---|---|---|
| **a** (i=0) | **3** | 2 | 1 | 0 |
| **b** (i=1) | 2 | 2 | 1 | 0 |
| **c** (i=2) | 2 | 2 | 1 | 0 |
| **d** (i=3) | 1 | 1 | 1 | 0 |
| **e** (i=4) | 1 | 1 | 1 | 0 |
| **_** (i=5) | 0 | 0 | 0 | 0 |

Sample cells:
- `dp[4][2]`: `e == e`, so `1 + dp[5][3] = 1`.
- `dp[2][1]`: `c == c`, so `1 + dp[3][2] = 1 + 1 = 2`.
- `dp[0][0]`: `a == a`, so `1 + dp[1][1] = 1 + 2 = 3`.

Result: `dp[0][0] = 3`.

---

## Why It Works

`dp[i][j]` is the LCS length of the suffixes starting at `i` and `j`. Every cell depends only on cells with larger indices (`dp[i+1][j+1]`, `dp[i][j+1]`, `dp[i+1][j]`), and iterating `i` and `j` downward guarantees those are already filled.

**Why matching characters can be taken greedily:** if `text1[i] == text2[j]`, some optimal solution uses both, because matching them never hurts. Any optimal solution that skips one of them can be rearranged to use the pair without losing length. So `1 + dp[i+1][j+1]` is correct, with no need to also consider the skip options.

**Why the extra row and column:** they represent an empty suffix, which has LCS 0 with anything. That avoids bounds checks on `i + 1` and `j + 1`.

---

## Edge Cases and Pitfalls

- **No common characters** (`"abc"`, `"def"`): all cells are 0, the answer is `0`.
- **Identical strings:** the answer is the full length.
- **One string is a subsequence of the other** (`"abcde"`, `"ace"`): the answer is the shorter length.
- **Subsequence vs substring:** subsequence characters need not be contiguous. Longest Common *Substring* resets to 0 on a mismatch instead of taking a max.
- **Table dimensions:** it must be `(m + 1) x (n + 1)`. An `m x n` table forces bounds checks and is a common source of `IndexError`.
- **Row sharing bug:** `[[0] * (n + 1)] * (m + 1)` repeats one list reference, so all rows alias each other. Your list comprehension avoids this.
- **Mixing up the loop direction:** with the suffix formulation the loops must go downward. With the prefix formulation (`dp[i][j]` for the first `i` and `j` characters) they go upward. Don't mix the two.
- **Style note:** your code is correct and clean. The `i` and `j` in the comprehension are unused, so `_` is conventional, and the `[0] * (len(text2) + 1)` form is more compact: `[[0] * (len(text2) + 1) for _ in range(len(text1) + 1)]`. There is also trailing whitespace at the end of the file.

---

## Interview Follow-Ups

- **"Return the subsequence itself, not just its length?"** Walk the full table from `(0, 0)`: on a match, add the character and move diagonally, otherwise move toward the larger neighbor. This needs the full 2D table (not the two-row version).
- **"Can you reduce space?"** Yes, two rows give O(min(m, n)), at the cost of reconstruction. Hirschberg's algorithm recovers the subsequence in O(min(m, n)) space.
- **"What about three strings?"** Extend to a 3D table, O(m x n x p).
- **"Longest common substring instead?"** Reset to 0 on a mismatch and track the global maximum.
- **"Minimum deletions to make two strings equal?"** `m + n - 2 x LCS` (LC 583).
- **"Shortest common supersequence?"** `m + n - LCS`, with reconstruction (LC 1092).
- **"Longest palindromic subsequence?"** LCS of a string with its reverse (LC 516).
- **"Can you do better than O(m x n)?"** Not in general for arbitrary strings, which is believed to be essentially optimal.

---

## Related Problems

- **583. Delete Operation for Two Strings:** `m + n - 2 x LCS`
- **712. Minimum ASCII Delete Sum for Two Strings:** weighted variant
- **1092. Shortest Common Supersequence:** LCS plus reconstruction
- **516. Longest Palindromic Subsequence:** LCS with the reversed string
- **72. Edit Distance:** the same two-index DP with three operations
- **115. Distinct Subsequences:** counting matches, a similar table
- **300. Longest Increasing Subsequence:** another classic subsequence DP
- **718. Maximum Length of Repeated Subarray:** the substring version
- **97. Interleaving String:** two-index DP over prefixes

---
