# 994. Rotting Oranges

**Difficulty:** Medium | **Topics:** Array, Breadth-First Search, Matrix

**Link:** https://leetcode.com/problems/rotting-oranges/

---

## Problem Description

You are given an `m x n` grid where each cell can have one of three values:
- `0` representing an empty cell,
- `1` representing a fresh orange, or
- `2` representing a rotten orange.

Every minute, any fresh orange that is **4-directionally adjacent** to a rotten orange becomes rotten.

Return the **minimum number of minutes** that must elapse until no cell has a fresh orange. If this is impossible, return `-1`.

**Example 1**
```
Input: grid = [[2,1,1],[1,1,0],[0,1,1]]
Output: 4
```

**Example 2**
```
Input: grid = [[2,1,1],[0,1,1],[1,0,1]]
Output: -1
Explanation: The orange in the bottom left corner (row 2, column 0) is never rotten,
because rotting only happens 4-directionally.
```

**Example 3**
```
Input: grid = [[0,2]]
Output: 0
Explanation: Since there are already no fresh oranges at minute 0, the answer is just 0.
```

**Constraints**
- `m == grid.length`
- `n == grid[i].length`
- `1 <= m, n <= 10`
- `grid[i][j]` is `0`, `1`, or `2`

---

## Intuition and Key Insight

Rot spreads outward one step per minute from **every rotten orange at the same time**. That is exactly **multi-source BFS**: put all initially rotten oranges in the queue at once, then process the queue **level by level**. Each level is one minute.

Track the number of fresh oranges. Each time one rots, decrement the counter. When the BFS ends, any fresh orange left is unreachable, so the answer is `-1`. Otherwise the number of levels processed is the answer.

**Pattern to recognize:** "spreading from many sources simultaneously, count time or distance" → multi-source BFS with level-by-level processing.

---

## Approaches

### 1. Simulation (Brute Force)

```python
class Solution:
    def orangesRotting(self, grid: List[List[int]]) -> int:
        rows, cols = len(grid), len(grid[0])
        minutes = 0
        while True:
            to_rot = []
            for r in range(rows):
                for c in range(cols):
                    if grid[r][c] == 1:
                        for dr, dc in ((1,0),(-1,0),(0,1),(0,-1)):
                            nr, nc = r + dr, c + dc
                            if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 2:
                                to_rot.append((r, c))
                                break
            if not to_rot:
                break
            for r, c in to_rot:
                grid[r][c] = 2
            minutes += 1

        for row in grid:
            if 1 in row:
                return -1
        return minutes
```

- **Time:** O((m x n)²) worst case, since each minute rescans the whole grid and there can be up to m x n minutes
- **Space:** O(m x n) for the per-minute list
- **Verdict:** Intuitive and fine for a 10 x 10 grid, but wasteful. Mention it as the baseline.

### 2. Multi-Source BFS (Your Solution, Optimal)

```python
from collections import deque

class Solution:
    def orangesRotting(self, grid: list[list[int]]) -> int:
        q = deque()
        time, fresh = 0, 0

        ROWS, COLS = len(grid), len(grid[0])
        for r in range(ROWS):
            for c in range(COLS):
                if grid[r][c] == 1:
                    fresh += 1                      # count fresh oranges
                if grid[r][c] == 2:
                    q.append([r, c])                # all rotten oranges are sources

        directions = [[0, 1], [0, -1], [1, 0], [-1, 0]]
        while q and fresh > 0:
            for i in range(len(q)):                 # process exactly one minute (one level)
                r, c = q.popleft()
                for dr, dc in directions:
                    row, col = dr + r, dc + c
                    # skip if out of bounds or not fresh
                    if (row < 0 or row == len(grid) or
                        col < 0 or col == len(grid[0]) or
                        grid[row][col] != 1):
                        continue
                    grid[row][col] = 2              # rot it (also marks it visited)
                    q.append([row, col])
                    fresh -= 1
            time += 1
        return time if fresh == 0 else -1
```

- **Time:** O(m x n), since each cell is enqueued at most once
- **Space:** O(m x n) for the queue in the worst case
- **Verdict:** Optimal and the expected interview answer. Marking cells rotten in the grid doubles as the visited set.

### 3. Multi-Source BFS with Timestamps

```python
from collections import deque

class Solution:
    def orangesRotting(self, grid: List[List[int]]) -> int:
        rows, cols = len(grid), len(grid[0])
        q = deque()
        fresh = 0
        for r in range(rows):
            for c in range(cols):
                if grid[r][c] == 2:
                    q.append((r, c, 0))             # (row, col, minute it rotted)
                elif grid[r][c] == 1:
                    fresh += 1

        minutes = 0
        while q:
            r, c, t = q.popleft()
            minutes = max(minutes, t)
            for dr, dc in ((1,0),(-1,0),(0,1),(0,-1)):
                nr, nc = r + dr, c + dc
                if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
                    grid[nr][nc] = 2
                    fresh -= 1
                    q.append((nr, nc, t + 1))
        return minutes if fresh == 0 else -1
```

- **Time:** O(m x n)
- **Space:** O(m x n)
- **Verdict:** Stores each orange's rot time in the queue, so there is no level loop. Slightly more memory, and some people find it easier to reason about.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| Simulation | O((m x n)²) | O(m x n) | Baseline |
| **Multi-source BFS, levels (yours)** | **O(m x n)** | **O(m x n)** | **Optimal, standard** |
| Multi-source BFS, timestamps | O(m x n) | O(m x n) | Same, no level loop |

---

## Walkthrough (Your Solution)

`grid = [[2,1,1],[1,1,0],[0,1,1]]`. Initially `fresh = 6`, `q = [(0,0)]`, `time = 0`.

| Minute | Queue processed | Newly rotten | fresh after |
|---|---|---|---|
| 1 | (0,0) | (0,1), (1,0) | 4 |
| 2 | (0,1), (1,0) | (0,2), (1,1) | 2 |
| 3 | (0,2), (1,1) | (2,1) | 1 |
| 4 | (2,1) | (2,2) | 0 |

`fresh == 0`, so the answer is `4`.

Unreachable case, `[[2,1,1],[0,1,1],[1,0,1]]`: the orange at (2,0) has no rotten neighbor path, so the queue empties with `fresh = 1` and the result is `-1`.

---

## Why It Works

BFS from all sources at once visits every cell in order of its **shortest distance to any rotten orange**. Each level corresponds to one minute, so the level at which a fresh orange is reached is the minute it rots. The last level that rots something is the total time.

**Why `while q and fresh > 0`:** the loop stops as soon as no fresh oranges remain. This avoids counting an extra, useless minute for the final level (whose neighbors are all already rotten or empty).

**Why `for i in range(len(q))`:** `len(q)` is evaluated once, before the loop, so it processes exactly the current level even though new cells are appended during it.

**Why check `fresh` at the end:** oranges walled off by empty cells are never reached, so they remain fresh.

---

## Edge Cases and Pitfalls

- **No fresh oranges** (`[[0,2]]` or `[[0]]`): answer `0`. The `fresh > 0` condition skips the loop entirely.
- **Fresh oranges but no rotten ones** (`[[1]]`): the queue is empty, `fresh = 1`, so the answer is `-1`.
- **Isolated fresh orange:** blocked by empty cells, so `-1`.
- **Counting an extra minute:** a loop like `while q:` with `time += 1` per level would overcount by one, since the last level rots nothing. Your `fresh > 0` guard (or the timestamp version) avoids it.
- **Computing `len(q)` inside the loop:** `for i in range(len(q))` is fine because `range` evaluates it once. A `while len(q) > 0` loop inside would mix levels.
- **Mutating the input:** the grid is modified in place. Copy first if you need the original.
- **Missing import:** `deque` needs `from collections import deque`. LeetCode adds it, but add it elsewhere.
- **Style note:** your code is correct. The loop variable `i` is unused (`_` is conventional), `len(grid)` and `len(grid[0])` could reuse `ROWS` and `COLS`, and `list[list[int]]` needs Python 3.9+ (LeetCode's template uses `List[List[int]]`).

---

## Interview Follow-Ups

- **"Why BFS and not DFS?"** BFS explores in order of distance, so levels equal minutes. DFS does not give shortest times.
- **"What if rot spreads diagonally too?"** Add the four diagonal directions.
- **"Return the minute each orange rots?"** Store the time in a matrix, as in the timestamp version.
- **"What if some oranges rot at different start times?"** Use Dijkstra with a priority queue.
- **"What if the grid is huge?"** BFS is already linear. Process frontier by frontier and avoid storing extra per-cell data.
- **"Walls and gates style variants?"** Multi-source BFS from the gates (LC 286).
- **"Can you do better than O(m x n)?"** No, every cell has to be read.

---

## Related Problems

- **286. Walls and Gates:** multi-source BFS from gates
- **542. 01 Matrix:** multi-source BFS for distance to nearest 0
- **1091. Shortest Path in Binary Matrix:** single-source BFS on a grid
- **200. Number of Islands:** flood fill components
- **417. Pacific Atlantic Water Flow:** multi-source flood fill
- **1162. As Far from Land as Possible:** multi-source BFS
- **752. Open the Lock:** BFS over states
- **127. Word Ladder:** BFS shortest transformation
- **733. Flood Fill:** basic grid fill

---
