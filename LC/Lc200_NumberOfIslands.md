# 200. Number of Islands

**Difficulty:** Medium | **Topics:** Array, Depth-First Search, Breadth-First Search, Union Find, Matrix

**Link:** https://leetcode.com/problems/number-of-islands/

---

## Problem Description

Given an `m x n` 2D binary grid `grid` which represents a map of `'1'`s (land) and `'0'`s (water), return the **number of islands**.

An island is surrounded by water and is formed by connecting adjacent lands **horizontally or vertically**. You may assume all four edges of the grid are surrounded by water.

**Example 1**
```
Input: grid = [
  ["1","1","1","1","0"],
  ["1","1","0","1","0"],
  ["1","1","0","0","0"],
  ["0","0","0","0","0"]
]
Output: 1
```

**Example 2**
```
Input: grid = [
  ["1","1","0","0","0"],
  ["1","1","0","0","0"],
  ["0","0","1","0","0"],
  ["0","0","0","1","1"]
]
Output: 3
```

**Constraints**
- `m == grid.length`
- `n == grid[i].length`
- `1 <= m, n <= 300`
- `grid[i][j]` is `'0'` or `'1'`

---

## Intuition and Key Insight

An island is a **connected component** of land cells. Scan every cell. When you find a land cell you have not visited, you have found a new island. Then flood-fill (BFS or DFS) from it to mark every cell of that island as visited, so it is never counted again. The number of times you start a flood-fill is the answer.

**Pattern to recognize:** "count connected regions in a grid or graph" → flood fill (BFS/DFS) or Union Find.

---

## Approaches

### 1. DFS, Modifying the Grid (Sink the Island)

```python
class Solution:
    def numIslands(self, grid: List[List[str]]) -> int:
        rows, cols = len(grid), len(grid[0])

        def dfs(r, c):
            if r < 0 or c < 0 or r >= rows or c >= cols or grid[r][c] != "1":
                return
            grid[r][c] = "0"                        # mark visited by sinking the land
            dfs(r + 1, c)
            dfs(r - 1, c)
            dfs(r, c + 1)
            dfs(r, c - 1)

        islands = 0
        for r in range(rows):
            for c in range(cols):
                if grid[r][c] == "1":
                    dfs(r, c)
                    islands += 1
        return islands
```

- **Time:** O(m x n), since each cell is visited a constant number of times
- **Space:** O(m x n) worst case for the recursion stack (a snake-shaped island of 90,000 cells exceeds Python's default recursion limit of 1000)
- **Verdict:** Shortest code, no visited set. The recursion depth is a real risk in Python, and it mutates the input.

### 2. BFS with a Visited Set (Your Solution)

```python
import collections

class Solution:
    def numIslands(self, grid: List[List[str]]) -> int:
        if not grid:
            return 0

        rows, cols = len(grid), len(grid[0])
        visit = set()
        islands = 0

        def bfs(r, c):
            q = collections.deque()
            visit.add((r, c))
            q.append((r, c))
            while q:
                row, col = q.popleft()
                directions = [[1, 0], [-1, 0], [0, 1], [0, -1]]
                for dr, dc in directions:
                    r, c = row + dr, col + dc
                    if (r in range(rows) and
                        c in range(cols) and
                        grid[r][c] == "1" and
                        (r, c) not in visit):
                        q.append((r, c))
                        visit.add((r, c))

        for r in range(rows):
            for c in range(cols):
                if grid[r][c] == "1" and (r, c) not in visit:
                    bfs(r, c)
                    islands += 1
        return islands
```

- **Time:** O(m x n)
- **Space:** O(m x n) for the visited set, and the queue holds at most O(min(m, n)) cells at once
- **Verdict:** Optimal and the safest in Python: no recursion, and the input is not modified. Cells are marked visited when **enqueued**, so no cell is queued twice.

### 3. BFS, Modifying the Grid

```python
from collections import deque

class Solution:
    def numIslands(self, grid: List[List[str]]) -> int:
        rows, cols = len(grid), len(grid[0])
        islands = 0

        for r in range(rows):
            for c in range(cols):
                if grid[r][c] == "1":
                    islands += 1
                    grid[r][c] = "0"
                    q = deque([(r, c)])
                    while q:
                        x, y = q.popleft()
                        for nx, ny in ((x+1, y), (x-1, y), (x, y+1), (x, y-1)):
                            if 0 <= nx < rows and 0 <= ny < cols and grid[nx][ny] == "1":
                                grid[nx][ny] = "0"
                                q.append((nx, ny))
        return islands
```

- **Time:** O(m x n)
- **Space:** O(min(m, n)) for the queue, with no visited set
- **Verdict:** Saves the memory of the visited set by sinking land as it is discovered. The tradeoff is that the input grid is destroyed.

### 4. Union Find (Disjoint Set Union)

```python
class Solution:
    def numIslands(self, grid: List[List[str]]) -> int:
        rows, cols = len(grid), len(grid[0])
        parent = list(range(rows * cols))
        count = sum(grid[r][c] == "1" for r in range(rows) for c in range(cols))

        def find(x):
            while parent[x] != x:
                parent[x] = parent[parent[x]]       # path compression
                x = parent[x]
            return x

        def union(a, b):
            nonlocal count
            ra, rb = find(a), find(b)
            if ra != rb:
                parent[ra] = rb
                count -= 1                          # two islands merged into one

        for r in range(rows):
            for c in range(cols):
                if grid[r][c] == "1":
                    if r + 1 < rows and grid[r + 1][c] == "1":
                        union(r * cols + c, (r + 1) * cols + c)
                    if c + 1 < cols and grid[r][c + 1] == "1":
                        union(r * cols + c, r * cols + c + 1)
        return count
```

- **Time:** O(m x n x alpha(m x n)), effectively linear
- **Space:** O(m x n)
- **Verdict:** Start with every land cell as its own island, and subtract one for every successful merge. Slower in practice than BFS here, but it is the right tool for the follow-up where land is added over time (LC 305).

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| DFS, sink land | O(m x n) | O(m x n) stack | Shortest code, recursion depth risk |
| **BFS + visited set (yours)** | **O(m x n)** | **O(m x n)** | **Optimal, no recursion, input preserved** |
| BFS, sink land | O(m x n) | O(min(m, n)) | Least memory, mutates input |
| Union Find | O(m x n x alpha) | O(m x n) | Best for dynamic land additions |

---

## Walkthrough (Your Solution)

```
grid = [
  ["1","1","0","0","0"],
  ["1","1","0","0","0"],
  ["0","0","1","0","0"],
  ["0","0","0","1","1"]
]
```

| Scan cell | Land and unvisited? | Action | islands |
|---|---|---|---|
| (0,0) | Yes | BFS visits (0,0), (1,0), (0,1), (1,1) | 1 |
| (0,1), (1,0), (1,1) | Land, but visited | skip | 1 |
| (2,2) | Yes | BFS visits (2,2) only | 2 |
| (3,3) | Yes | BFS visits (3,3), (3,4) | 3 |
| (3,4) | Land, but visited | skip | 3 |

Result: `3`.

---

## Why It Works

Each BFS starting from an unvisited land cell reaches **exactly** the cells of its connected component, and marks all of them visited. So later scans never start a second BFS inside the same island, and every island is started exactly once. Counting BFS starts therefore counts islands.

**Why mark on enqueue, not on dequeue:** if you mark a cell only when it is popped, the same cell can be pushed by several neighbors before it is processed, bloating the queue (and wasting time).

---

## Edge Cases and Pitfalls

- **All water:** no BFS ever starts, so the answer is `0`.
- **All land:** one island, `1`.
- **Single cell** (`[["1"]]`): `1`. `[["0"]]`: `0`.
- **Characters, not ints:** cells are the strings `"1"` and `"0"`. Comparing with the integer `1` is always false.
- **Diagonals do not connect:** only the four directions count.
- **Shadowed variables in your BFS:** inside `bfs(r, c)` you reassign `r, c = row + dr, col + dc`, overwriting the function's own parameters. It works because the starting values were already consumed before the loop, but it is fragile. Use `nr, nc` for the neighbor coordinates.
- **Indentation of the scan loops:** in your pasted code the `for r` loop is indented one level deeper than the other statements. It must be at the same level as `def bfs` inside the method, or `islands` and `bfs` would be unreachable from the outside. Check this when you paste.
- **`r in range(rows)`** works and is O(1) in Python 3, but `0 <= r < rows` is more idiomatic and faster.
- **Rebuilding `directions` inside the loop:** it is recreated for every dequeued cell. Define it once, outside the loop.
- **`List` and `collections` imports:** LeetCode provides them, but outside it you need `from typing import List` and `import collections`.
- **Empty grid check:** the constraints guarantee at least one cell, but `if not grid` is a good defensive habit.
- **DFS recursion limit:** a 300 x 300 snake-shaped island can reach about 90,000 frames deep, so use BFS or an explicit stack in Python.

---

## Interview Follow-Ups

- **"Can you avoid the extra visited set?"** Sink land to `"0"` as you visit it (approach 3), if modifying the input is allowed.
- **"What if land cells are added one at a time?"** Number of Islands II (LC 305), using Union Find to maintain the count in near O(1) per update.
- **"Include diagonal connections?"** Add the four diagonal directions.
- **"Largest island?"** Max Area of Island (LC 695), returning the size of each flood fill.
- **"Count distinct island shapes?"** LC 694, recording each island's path signature or normalized coordinates.
- **"What if the grid is too large for memory?"** Process row by row with Union Find, keeping only the previous row's labels.
- **"Wraparound grid (a torus)?"** Use modulo arithmetic for neighbors.
- **"Can you do better than O(m x n)?"** No, every cell must be read.

---

## Related Problems

- **695. Max Area of Island:** flood fill returning sizes
- **305. Number of Islands II:** dynamic land, Union Find
- **463. Island Perimeter:** counting edges
- **694. Number of Distinct Islands:** shape signatures
- **130. Surrounded Regions:** flood fill from the borders
- **417. Pacific Atlantic Water Flow:** multi-source flood fill
- **733. Flood Fill:** the basic fill operation
- **994. Rotting Oranges:** multi-source BFS on a grid
- **323. Number of Connected Components in an Undirected Graph:** the same idea on a graph

---
