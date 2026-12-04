# 323. Number of Connected Components in an Undirected Graph

**Difficulty:** Medium | **Topics:** Depth-First Search, Breadth-First Search, Union Find, Graph

**Link:** https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/ (Premium problem)

---

## Problem Description

You have a graph of `n` nodes labeled from `0` to `n - 1`. You are given an integer `n` and an array `edges` where `edges[i] = [a_i, b_i]` indicates an undirected edge between nodes `a_i` and `b_i`.

Return the **number of connected components** in the graph.

**Example 1**
```
Input: n = 5, edges = [[0,1],[1,2],[3,4]]
Output: 2
Explanation: {0,1,2} and {3,4} are the two components.
```

**Example 2**
```
Input: n = 5, edges = [[0,1],[1,2],[2,3],[3,4]]
Output: 1
```

**Constraints**
- `1 <= n <= 2000`
- `1 <= edges.length <= 5000`
- `edges[i].length == 2`
- `0 <= a_i <= b_i < n`
- `a_i != b_i`
- There are no repeated edges.

---

## Intuition and Key Insight

A connected component is a group of nodes that can all reach each other. Two standard ways to count them:

- **Traversal:** loop over all nodes, and each time you find an unvisited one, flood-fill its whole component with DFS or BFS and add 1.
- **Union Find:** start with `n` components (every node alone). Each edge that joins two nodes in **different** components merges them, so subtract 1. Edges inside the same component change nothing. What remains is the answer.

Your solution is the Union Find version, with union by size and path compression. Counting merges is neat because `union` returns `1` on a real merge and `0` otherwise, so `n - (number of merges)` is the answer directly.

**Pattern to recognize:** "count groups, or merge items into groups" → Union Find, or flood fill when the graph is static.

---

## Approaches

### 1. DFS with an Adjacency List

```python
class Solution:
    def countComponents(self, n: int, edges: List[List[int]]) -> int:
        adj = [[] for _ in range(n)]
        for a, b in edges:
            adj[a].append(b)
            adj[b].append(a)                # undirected: add both directions

        visited = [False] * n

        def dfs(node):
            visited[node] = True
            for nei in adj[node]:
                if not visited[nei]:
                    dfs(nei)

        count = 0
        for i in range(n):
            if not visited[i]:
                dfs(i)                      # flood-fill the whole component
                count += 1
        return count
```

- **Time:** O(V + E)
- **Space:** O(V + E) for the adjacency list, plus O(V) recursion depth
- **Verdict:** Simple and correct. With n up to 2000 the recursion depth (at most 2000) can exceed Python's default limit of about 1000 on a long path graph, so prefer BFS or Union Find in Python.

### 2. BFS with an Adjacency List

```python
from collections import deque

class Solution:
    def countComponents(self, n: int, edges: List[List[int]]) -> int:
        adj = [[] for _ in range(n)]
        for a, b in edges:
            adj[a].append(b)
            adj[b].append(a)

        visited = [False] * n
        count = 0
        for i in range(n):
            if visited[i]:
                continue
            count += 1
            visited[i] = True
            q = deque([i])
            while q:
                node = q.popleft()
                for nei in adj[node]:
                    if not visited[nei]:
                        visited[nei] = True     # mark on enqueue
                        q.append(nei)
        return count
```

- **Time:** O(V + E)
- **Space:** O(V + E)
- **Verdict:** Same cost as DFS with no recursion limit issue.

### 3. Union Find with Union by Size and Path Compression (Your Solution, Optimal)

```python
class Solution:
    def countComponents(self, n: int, edges: List[List[int]]) -> int:
        par = [i for i in range(n)]         # each node starts as its own parent
        rank = [1] * n                      # size of each tree (used as the rank)

        def find(n1):
            res = n1
            while res != par[res]:
                par[res] = par[par[res]]    # path compression (halving)
                res = par[res]
            return res

        def union(n1, n2):
            p1, p2 = find(n1), find(n2)
            if p1 == p2:
                return 0                    # already connected, no merge
            if rank[p2] > rank[p1]:
                par[p1] = p2                # attach the smaller tree under the larger
                rank[p2] += rank[p1]
            else:
                par[p2] = p1
                rank[p1] += rank[p2]
            return 1                        # two components became one

        res = n
        for n1, n2 in edges:
            res -= union(n1, n2)
        return res
```

- **Time:** O(V + E x alpha(V)), where alpha is the inverse Ackermann function (effectively constant)
- **Space:** O(V)
- **Verdict:** Optimal, and the best choice if edges arrive over time (a stream). No adjacency list is needed.

### 4. Union Find, Counting Roots at the End

```python
class Solution:
    def countComponents(self, n: int, edges: List[List[int]]) -> int:
        par = list(range(n))

        def find(x):
            while x != par[x]:
                par[x] = par[par[x]]
                x = par[x]
            return x

        for a, b in edges:
            par[find(a)] = find(b)

        return len({find(i) for i in range(n)})     # number of distinct roots
```

- **Time:** O(V + E x log V) without union by size, close to linear in practice
- **Space:** O(V)
- **Verdict:** Shorter, and counting distinct roots avoids tracking merges. Skipping union by size loses the near-constant guarantee but is fine here.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| DFS | O(V + E) | O(V + E) | Recursion depth risk in Python |
| BFS | O(V + E) | O(V + E) | No recursion |
| **Union Find, size + compression (yours)** | **O(V + E alpha(V))** | **O(V)** | **Optimal, works for streams** |
| Union Find, count roots | O(V + E log V) | O(V) | Shortest code |

---

## Walkthrough (Your Solution)

`n = 5`, `edges = [[0,1],[1,2],[3,4]]`. Start with `res = 5`, `par = [0,1,2,3,4]`, `rank = [1,1,1,1,1]`.

| Edge | find(a), find(b) | Merge? | Action | res | par |
|---|---|---|---|---|---|
| [0,1] | 0, 1 | Yes | ranks tie, so `par[1] = 0`, `rank[0] = 2` | 4 | [0,0,2,3,4] |
| [1,2] | 0, 2 | Yes | `rank[2] = 1 < rank[0] = 2`, so `par[2] = 0`, `rank[0] = 3` | 3 | [0,0,0,3,4] |
| [3,4] | 3, 4 | Yes | ranks tie, so `par[4] = 3`, `rank[3] = 2` | 2 | [0,0,0,3,3] |

Result: `2`.

Cycle case, adding the edge `[0,2]` afterward: `find(0) = find(2) = 0`, so `union` returns `0` and `res` stays unchanged.

---

## Why It Works

Every node begins as its own component, so there are `n` of them. An edge between two nodes in different components merges them and lowers the count by exactly 1. An edge between nodes already in the same component (a cycle) adds no new connectivity, so the count stays the same. After all edges, the count is the number of components.

**Path compression** (`par[res] = par[par[res]]`) flattens trees during `find`, and **union by size** keeps trees shallow by attaching the smaller tree under the larger. Together they make each operation near O(1) amortized.

**Why `find` compares with `par[res]`:** a node is a root exactly when it is its own parent.

---

## Edge Cases and Pitfalls

- **No edges:** every node is isolated, so the answer is `n`. The loop doesn't change `res`.
- **Single node** (`n = 1`): answer `1`.
- **Fully connected graph:** answer `1`.
- **Isolated nodes mixed with connected ones:** each isolated node counts as its own component. Starting `res = n` handles this, while a graph traversal that only starts from edge endpoints would miss them.
- **Cycles:** the edge inside an existing component returns `0` from `union`, so it does not reduce the count.
- **Duplicate edges:** the constraints forbid them, but Union Find handles them anyway (the second returns `0`).
- **Method signature mismatch:** the code you pasted is declared as `def convert(self, s: str, numRows: int) -> str`, which is the signature of LC 6 (Zigzag Conversion). The function for this problem is `countComponents(self, n: int, edges: List[List[int]]) -> int`. Without `n` and `edges` as parameters, the body references undefined names.
- **Typo:** `raml[p2] += rank[p1]` should be `rank[p2] += rank[p1]`, otherwise it raises a `NameError` the first time the `rank[p2] > rank[p1]` branch runs.
- **Naming:** the `rank` array here stores **sizes**, not ranks, since it adds `rank[p1]` into `rank[p2]`. That is the "union by size" variant, and it works just as well. In an interview, call it `size` to avoid confusion.
- **Variable reuse:** the final loop variable `n1, n2` shadows nothing problematic, but `res` is reused both as a local in `find` and as the answer in the outer scope. They are in different scopes, which is fine, but distinct names read better.
- **Forgetting both directions** in the adjacency list for the traversal versions: the graph is undirected, so each edge must be added both ways.

---

## Interview Follow-Ups

- **"Is this graph a valid tree?"** Valid Tree (LC 261): it needs exactly `n - 1` edges and a single component, or no edge may return `0` from `union`.
- **"Find the edge that creates a cycle?"** Redundant Connection (LC 684): the first edge whose `union` returns `0`.
- **"What if edges arrive one at a time and you must report the count after each?"** Union Find, because each update is near O(1). Traversal would need a full recount each time.
- **"What if nodes are strings, such as names or emails?"** Map them to ids with a dictionary, or use a dictionary-based parent map (Accounts Merge, LC 721).
- **"Return the size of the largest component?"** Track sizes in `rank`, and take the max over roots.
- **"What if the graph is directed?"** Components become weak or strong connectivity, and strongly connected components need Tarjan's or Kosaraju's algorithm.
- **"Why is the answer `n - (edges that merge)`?"** Each merging edge reduces the count by exactly one, and a spanning forest has `n - components` edges.
- **"Can you do better than O(V + E)?"** No, every edge may matter, so you must read the input.

---

## Related Problems

- **261. Graph Valid Tree:** one component and no cycle
- **684. Redundant Connection:** the edge that closes a cycle
- **547. Number of Provinces:** the same problem on an adjacency matrix
- **200. Number of Islands:** components on a grid
- **721. Accounts Merge:** Union Find over strings
- **990. Satisfiability of Equality Equations:** Union Find with constraints
- **1319. Number of Operations to Make Network Connected:** `components - 1` cables needed
- **305. Number of Islands II:** dynamic land with Union Find
- **128. Longest Consecutive Sequence:** Union Find or hash set grouping

---
