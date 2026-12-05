# 207. Course Schedule

**Difficulty:** Medium | **Topics:** Depth-First Search, Breadth-First Search, Graph, Topological Sort

**Link:** https://leetcode.com/problems/course-schedule/

---

## Problem Description

There are a total of `numCourses` courses you have to take, labeled from `0` to `numCourses - 1`. You are given an array `prerequisites` where `prerequisites[i] = [a_i, b_i]` indicates that you **must** take course `b_i` first if you want to take course `a_i`.

For example, the pair `[0, 1]` means: to take course 0 you have to first take course 1.

Return `true` if you can finish all courses. Otherwise, return `false`.

**Example 1**
```
Input: numCourses = 2, prerequisites = [[1,0]]
Output: true
Explanation: To take course 1 you should have finished course 0. So it is possible.
```

**Example 2**
```
Input: numCourses = 2, prerequisites = [[1,0],[0,1]]
Output: false
Explanation: To take course 1 you should have finished course 0, and to take course 0 you should
also have finished course 1. So it is impossible.
```

**Constraints**
- `1 <= numCourses <= 2000`
- `0 <= prerequisites.length <= 5000`
- `prerequisites[i].length == 2`
- `0 <= a_i, b_i < numCourses`
- All the pairs `prerequisites[i]` are **unique**.

---

## Intuition and Key Insight

Model courses as a **directed graph**: an edge `b -> a` means "b must come before a". You can finish all courses **if and only if the graph has no cycle** (it is a DAG). A cycle means a set of courses each waiting on another in the loop, so none can ever start.

So the problem is **cycle detection in a directed graph**. Two standard ways:

- **DFS with a "currently on the path" marker:** if DFS reaches a node already on the current path, there is a cycle. Nodes fully explored without finding a cycle are safe and need not be revisited.
- **Kahn's algorithm (BFS topological sort):** repeatedly remove nodes with no remaining prerequisites. If every node gets removed, there was no cycle.

Your solution is the DFS approach. `visitSet` holds the courses on the **current DFS path**, and clearing `preMap[crs] = []` after a successful check is a memoization trick that marks the course as "known to be completable".

**Pattern to recognize:** "can tasks with dependencies all be completed / is there a valid ordering" → cycle detection or topological sort.

---

## Approaches

### 1. DFS with Path Set (Your Solution)

```python
class Solution:
    def canFinish(self, numCourses: int, prerequisites: list[list[int]]) -> bool:
        # map each course to its prerequisite list
        preMap = {i: [] for i in range(numCourses)}
        for crs, pre in prerequisites:
            preMap[crs].append(pre)

        # visitSet = all courses along the current DFS path
        visitSet = set()

        def dfs(crs):
            if crs in visitSet:
                return False                    # back on the current path: cycle
            if preMap[crs] == []:
                return True                     # no prerequisites left: completable

            visitSet.add(crs)
            for pre in preMap[crs]:
                if not dfs(pre):
                    return False
            visitSet.remove(crs)                # leaving the path
            preMap[crs] = []                    # memoize: this course is known to be safe
            return True

        for crs in range(numCourses):
            if not dfs(crs):
                return False
        return True
```

- **Time:** O(V + E), since each node is fully explored at most once (after that its prerequisite list is emptied, so later visits return immediately)
- **Space:** O(V + E) for the map, plus O(V) for the path and recursion depth
- **Verdict:** Optimal and the classic interview answer. Python's recursion limit (about 1000) can be hit on a chain of up to 2000 courses, so raise it or prefer Kahn's algorithm in Python.

### 2. DFS with Three States (Color Marking)

```python
class Solution:
    def canFinish(self, numCourses: int, prerequisites: List[List[int]]) -> bool:
        adj = [[] for _ in range(numCourses)]
        for crs, pre in prerequisites:
            adj[crs].append(pre)

        # 0 = unvisited, 1 = on the current path, 2 = fully processed and safe
        state = [0] * numCourses

        def has_cycle(node):
            if state[node] == 1:
                return True
            if state[node] == 2:
                return False
            state[node] = 1
            for nei in adj[node]:
                if has_cycle(nei):
                    return True
            state[node] = 2
            return False

        return not any(has_cycle(i) for i in range(numCourses))
```

- **Time:** O(V + E)
- **Space:** O(V + E)
- **Verdict:** The textbook white/gray/black DFS. Same idea as yours, with the memo kept in a state array instead of by emptying lists. It does not mutate the input structure.

### 3. Kahn's Algorithm (BFS Topological Sort)

```python
from collections import deque

class Solution:
    def canFinish(self, numCourses: int, prerequisites: List[List[int]]) -> bool:
        adj = [[] for _ in range(numCourses)]
        indegree = [0] * numCourses
        for crs, pre in prerequisites:
            adj[pre].append(crs)                # edge pre -> crs
            indegree[crs] += 1

        q = deque(i for i in range(numCourses) if indegree[i] == 0)
        taken = 0
        while q:
            node = q.popleft()
            taken += 1
            for nxt in adj[node]:
                indegree[nxt] -= 1
                if indegree[nxt] == 0:          # all prerequisites done
                    q.append(nxt)
        return taken == numCourses
```

- **Time:** O(V + E)
- **Space:** O(V + E)
- **Verdict:** No recursion, so no depth issue. It also produces a valid course order as a by-product (the order nodes are dequeued), which is exactly Course Schedule II (LC 210). If a cycle exists, the nodes on it never reach in-degree 0, so `taken < numCourses`.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| **DFS + path set (yours)** | **O(V + E)** | **O(V + E)** | **Optimal, classic** |
| DFS, three colors | O(V + E) | O(V + E) | Textbook form |
| Kahn's BFS | O(V + E) | O(V + E) | No recursion, gives an ordering |

*V = numCourses, E = len(prerequisites).*

---

## Walkthrough (Your Solution)

`numCourses = 4`, `prerequisites = [[1,0],[2,1],[3,2]]`, so `preMap = {0: [], 1: [0], 2: [1], 3: [2]}`.

| Call | visitSet | Action | Result |
|---|---|---|---|
| dfs(0) | {} | `preMap[0] == []` | True |
| dfs(1) | {} | add 1, call dfs(0) which returns True, remove 1, `preMap[1] = []` | True |
| dfs(2) | {} | add 2, call dfs(1) which returns True immediately (list now empty), `preMap[2] = []` | True |
| dfs(3) | {} | add 3, call dfs(2) which returns True immediately, `preMap[3] = []` | True |

Returns `True`.

Cycle case, `[[1,0],[0,1]]`, so `preMap = {0: [1], 1: [0]}`:

| Call | visitSet | Action |
|---|---|---|
| dfs(0) | {} | add 0, call dfs(1) |
| dfs(1) | {0} | add 1, call dfs(0) |
| dfs(0) | {0, 1} | `0 in visitSet`, return **False** |

The `False` propagates up, and `canFinish` returns `False`.

---

## Why It Works

**Cycle detection:** `visitSet` contains exactly the nodes on the current recursion path. Reaching a node that is already on the path means a chain of prerequisites leads back to itself, which is a cycle.

**Why remove from `visitSet` on the way out:** after a node is fully explored, it is no longer on the current path. Reaching it again via a different route (a diamond shape, not a cycle) must not be flagged.

**Why `preMap[crs] = []` is safe:** once `dfs(crs)` returns `True`, every prerequisite chain below it is acyclic. Emptying its list makes later visits hit the `preMap[crs] == []` base case and return instantly, so each node's subtree is explored once. That is what makes it O(V + E) rather than exponential.

**Why the outer loop over all courses:** the graph may be disconnected, so DFS has to start from every node.

---

## Edge Cases and Pitfalls

- **No prerequisites:** every course is independent, so `True`.
- **Single course:** `True`.
- **Self-loop** (`[[0,0]]`): a course requires itself, so `dfs(0)` adds 0 and then calls `dfs(0)`, which finds it in `visitSet` and returns `False`. Correct, even though the constraints rule out `a_i == b_i` in some versions.
- **Disconnected graph with a cycle in one part:** found because the outer loop starts DFS from every node.
- **Diamond dependency** (`0 -> 1, 0 -> 2, 1 -> 3, 2 -> 3`): not a cycle. Removing nodes from `visitSet` on exit keeps this from being flagged.
- **Forgetting to remove from `visitSet`:** a diamond is wrongly reported as a cycle.
- **Forgetting the memoization:** the answer stays correct, but time can blow up exponentially on graphs with many overlapping paths.
- **Edge direction:** `[a, b]` means `b` before `a`. Your map stores `preMap[a].append(b)` ("a needs b"), and the reverse edge direction for Kahn's must be `b -> a`. Mixing these up is the most common bug.
- **Recursion depth:** a chain of 2000 courses recurses about 2000 deep, which exceeds Python's default limit of 1000. LeetCode usually allows it, but `sys.setrecursionlimit` or Kahn's algorithm is safer.
- **Mutating `preMap`:** it is your own structure, not the input, so clearing lists is fine.
- **Style note:** your code is correct and the comments are good. `{ i:[] for ...}` has stray spaces, and `list[list[int]]` needs Python 3.9+ (LeetCode's template uses `List[List[int]]`).

---

## Interview Follow-Ups

- **"Return a valid order of courses?"** Course Schedule II (LC 210): Kahn's algorithm's dequeue order, or DFS post-order reversed.
- **"Which courses are in the cycle?"** Courses never removed by Kahn's algorithm (they have nonzero in-degree at the end), or track the path in DFS when the cycle is found.
- **"Minimum number of semesters to finish all courses?"** Parallel Courses (LC 1136): Kahn's algorithm level by level, counting levels.
- **"Why is the DFS O(V + E) and not exponential?"** Memoization: a node is fully explored once, then marked safe.
- **"DFS or BFS in an interview?"** Kahn's is iterative and gives an ordering for free. DFS is shorter to write and shows cycle detection directly.
- **"What if edges arrive over time?"** Incremental cycle detection, which is more advanced (online topological order maintenance).
- **"Is the graph a DAG?"** That is exactly the question here.
- **"Can you do better than O(V + E)?"** No, every edge may matter.

---

## Related Problems

- **210. Course Schedule II:** return the actual order
- **1136. Parallel Courses:** minimum semesters
- **802. Find Eventual Safe States:** nodes that cannot reach a cycle
- **269. Alien Dictionary:** topological sort over letters
- **329. Longest Increasing Path in a Matrix:** DFS with memoization on a DAG
- **684. Redundant Connection:** cycle detection in an undirected graph
- **261. Graph Valid Tree:** acyclic and connected
- **323. Number of Connected Components in an Undirected Graph:** Union Find or DFS
- **1462. Course Schedule IV:** reachability queries on prerequisites

---
