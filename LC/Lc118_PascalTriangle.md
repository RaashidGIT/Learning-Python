# 118. Pascal's Triangle

**Difficulty:** Easy | **Topics:** Array, Dynamic Programming

**Link:** https://leetcode.com/problems/pascals-triangle/

---

## Problem Description

Given an integer `numRows`, return the first `numRows` rows of **Pascal's triangle**.

In Pascal's triangle, each number is the **sum of the two numbers directly above it**, and the edges of every row are `1`.

**Example 1**
```
Input: numRows = 5
Output: [[1],[1,1],[1,2,1],[1,3,3,1],[1,4,6,4,1]]
```

**Example 2**
```
Input: numRows = 1
Output: [[1]]
```

**Constraints**
- `1 <= numRows <= 30`

---

## Intuition and Key Insight

Each row is built from the row above it. An inner value at position `j` in the new row is `prev[j - 1] + prev[j]`, and the two edge values are `1`.

Your solution uses a neat trick: pad the previous row with a `0` on each side, so that **every** position (including the edges) follows the same rule "sum of two neighbors above", with no special cases:

```
prev    =    [1, 2, 1]
padded  = [0, 1, 2, 1, 0]
new row = [0+1, 1+2, 2+1, 1+0] = [1, 3, 3, 1]
```

**Pattern to recognize:** "each row or state depends on the previous one" → build iteratively from the previous row (a simple DP).

---

## Approaches

### 1. Combinatorics (Binomial Coefficients)

Entry `j` of row `i` (0-indexed) equals `C(i, j)`.

```python
from math import comb

class Solution:
    def generate(self, numRows: int) -> List[List[int]]:
        return [[comb(i, j) for j in range(i + 1)] for i in range(numRows)]
```

- **Time:** O(n³) if `comb` is computed from scratch each time, since each call costs up to O(n) multiplications
- **Space:** O(n²) for the output
- **Verdict:** One line and mathematically clean. Interviewers usually want the additive construction, so mention this as an observation.

### 2. Standard Row-by-Row Construction

```python
class Solution:
    def generate(self, numRows: int) -> List[List[int]]:
        res = []
        for i in range(numRows):
            row = [1] * (i + 1)                     # edges are 1
            for j in range(1, i):
                row[j] = res[i - 1][j - 1] + res[i - 1][j]
            res.append(row)
        return res
```

- **Time:** O(n²), since there are about n²/2 entries and each costs O(1)
- **Space:** O(n²) for the output
- **Verdict:** The most common answer. Fill the row with 1s so the edges are already correct, then compute only the inner values.

### 3. Zero-Padding Trick (Your Solution)

```python
class Solution:
    def generate(self, numRows: int) -> list[list[int]]:
        res = [[1]]

        for i in range(numRows - 1):
            temp = [0] + res[-1] + [0]              # pad so edges need no special case
            row = []
            for j in range(len(res[-1]) + 1):
                row.append(temp[j] + temp[j + 1])   # sum of the two neighbors above
            res.append(row)
        return res
```

- **Time:** O(n²)
- **Space:** O(n²) for the output, plus O(n) for the temporary padded row
- **Verdict:** Optimal in time, since the output itself has O(n²) entries. It removes all edge-case branching, which is the main appeal.

### 4. Pairwise Sum with `zip`

```python
class Solution:
    def generate(self, numRows: int) -> List[List[int]]:
        res = [[1]]
        for _ in range(numRows - 1):
            prev = res[-1]
            res.append([a + b for a, b in zip([0] + prev, prev + [0])])
        return res
```

- **Time:** O(n²)
- **Space:** O(n²)
- **Verdict:** The same padding idea written as a comprehension, which is the most compact Pythonic form.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| Binomial coefficients | O(n³) naive | O(n²) | Mathematical view |
| Row by row, edges prefilled | O(n²) | O(n²) | Most common |
| **Zero-padding (yours)** | **O(n²)** | **O(n²)** | **Optimal, no edge cases** |
| `zip` comprehension | O(n²) | O(n²) | Most compact |

*The output has n(n + 1) / 2 entries, so O(n²) is optimal.*

---

## Walkthrough (Your Solution)

`numRows = 5`, starting with `res = [[1]]`, and the loop runs 4 times.

| Iteration | Previous row | Padded `temp` | New row |
|---|---|---|---|
| 1 | [1] | [0,1,0] | [0+1, 1+0] = [1,1] |
| 2 | [1,1] | [0,1,1,0] | [1,2,1] |
| 3 | [1,2,1] | [0,1,2,1,0] | [1,3,3,1] |
| 4 | [1,3,3,1] | [0,1,3,3,1,0] | [1,4,6,4,1] |

Result: `[[1],[1,1],[1,2,1],[1,3,3,1],[1,4,6,4,1]]`.

---

## Why It Works

A new row has exactly one more entry than the previous row. With zeros on both sides of the previous row, new entry `j` sits between padded positions `j` and `j + 1`, so it is `prev[j - 1] + prev[j]`, where any out-of-range neighbor counts as `0`. At the left edge that gives `0 + 1 = 1`, and at the right edge `1 + 0 = 1`, which are exactly the required edge values.

**Why `len(res[-1]) + 1` iterations:** the new row is one longer than the previous one, and `temp` has length `len(prev) + 2`, so `temp[j + 1]` is always in range.

**Why the loop runs `numRows - 1` times:** the first row is already in `res`.

---

## Edge Cases and Pitfalls

- **`numRows = 1`:** the loop runs 0 times and returns `[[1]]`.
- **`numRows = 2`:** one iteration, giving `[[1],[1,1]]`.
- **Aliasing:** `res[-1]` is read but never modified, so no row is shared or corrupted. Writing `row = res[-1]` and editing it would be a bug.
- **Building rows with `[[1] * k] * n`:** repeating a list reference makes every row the same object. Create each row separately.
- **Off-by-one in the loop count:** `range(numRows)` would produce one row too many.
- **Row indexing:** with the combinatorial view, row `i` is 0-indexed and has `i + 1` entries.
- **Overflow:** none in Python. For `numRows = 30`, the largest value is `C(29, 14) = 77,558,760`, which fits in a 32-bit int.
- **Style note:** your code is correct and clean. There is trailing whitespace after `return res`, and `list[list[int]]` needs Python 3.9+ (LeetCode's template uses `List[List[int]]`).

---

## Interview Follow-Ups

- **"Return only row k (LC 119)?"** Keep one row and update it in place from right to left, giving O(k) space.
- **"Can you compute a single entry directly?"** Use `C(i, j)`, computed iteratively as `C(i, j) = C(i, j - 1) x (i - j + 1) / j`, in O(j) time.
- **"What is the sum of row i?"** `2^i`, since each entry splits into two in the next row.
- **"Why is the triangle symmetric?"** `C(i, j) = C(i, i - j)`.
- **"What if the numbers get large?"** Use modular arithmetic, or big integers in languages without them.
- **"Can you do better than O(n²)?"** Not when returning the whole triangle, because the output itself has that many entries.

---

## Related Problems

- **119. Pascal's Triangle II:** a single row in O(k) space
- **120. Triangle:** minimum path sum down a triangle (DP)
- **62. Unique Paths:** the answer is a binomial coefficient
- **70. Climbing Stairs:** a row-to-row recurrence in 1D
- **509. Fibonacci Number:** appears as sums of the triangle's diagonals
- **96. Unique Binary Search Trees:** Catalan numbers, also from binomials
- **338. Counting Bits:** building each answer from earlier ones
- **1175. Prime Arrangements:** combinatorial counting

---
