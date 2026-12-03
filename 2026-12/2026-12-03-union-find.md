# Day 20 — Union-Find
📅 2026-12-03 · Topic: Union-Find · Level: Beginner

## The idea in plain words
Imagine a school where students form friend groups. Each group picks one **leader**. To check "are Asha and Ravi in the same group?", you just ask each of them "who is your leader?". Same leader → same group.

**Union-Find** (also called **Disjoint Set Union**, DSU) is a tiny data structure that does exactly two things, very fast:

1. **find(x)**: who is the leader of x's group?
2. **union(a, b)**: merge a's group and b's group into one.

We store it in one list: `parent[x]` = the person x points to. A leader points to **itself**. To find a leader, keep following `parent` until you reach someone who points to themselves.

```
Start:  1   2   3   4        everyone is their own leader
union(1, 2), union(2, 3), union(3, 4):

        1                    parent[2] = 1, parent[3] = 1, parent[4] = 1
      / | \                  find(4) → 1,  find(2) → 1  → same group!
     2  3  4
```

Two small tricks keep the trees flat so `find` is almost instant:

| Trick | What it does |
|---|---|
| **Path compression** | After `find(x)` walks up to the leader, point x **directly** at the leader. Next time it's one step. |
| **Union by size** | When merging, attach the **smaller** group under the leader of the **bigger** group, so trees stay short. |
| `union` returns `False` | Both were already in the same group. In a graph, this means the new edge makes a **cycle**. |

With both tricks, each operation is "almost O(1)" (technically O(α(n)), where α grows so slowly it is below 5 for any real input).

## Problem: Redundant Connection (LeetCode #684)
A graph started as a **tree** with nodes `1..n` (connected, no cycles). Then **one extra edge** was added. You get the list of `n` edges. Return the edge that can be removed so the graph is a tree again. If there are several answers, return the one that appears **last** in the input.

**Brute force**: add edges one by one. Before adding edge `(u, v)`, run a DFS (Day 18) on the edges added so far to check if `v` is already reachable from `u`. If yes, this edge closes a cycle, so it's the answer. Each DFS can cost O(n), and we do it for up to n edges: **O(n²)**.

**Better**: **Union-Find**. Add edges one by one with `union(u, v)`. The first time `u` and `v` already have the **same leader**, they were connected before, so this edge is the extra one. Each union is almost O(1), so the total is **O(n · α(n))**, basically O(n).

Why is the first cycle edge also the "last one in the input" answer? There is exactly one cycle. Every edge before it was safe to add, and the edge that **closes** the cycle is the last cycle edge we see.

```python
def find_redundant_brute(edges):
    # Brute force: before adding each edge (u, v), run a DFS on the edges
    # added so far. If v is already reachable from u, this edge makes a cycle.
    graph = {}

    def reachable(start, target, seen):
        if start == target:
            return True
        seen.add(start)
        for nxt in graph.get(start, []):
            if nxt not in seen and reachable(nxt, target, seen):
                return True
        return False

    for u, v in edges:
        if u in graph and v in graph and reachable(u, v, set()):
            return [u, v]                     # u and v were already connected
        graph.setdefault(u, []).append(v)
        graph.setdefault(v, []).append(u)
    return []


class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))          # at the start, everyone is their own leader
        self.size = [1] * n                   # how many people are in each leader's group

    def find(self, x):
        # Walk up to the leader. Path compression: point x straight at the
        # leader so the next lookup is instant.
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, a, b):
        # Merge the groups of a and b. Returns False if they were already
        # in the same group (nothing to merge).
        ra, rb = self.find(a), self.find(b)
        if ra == rb:
            return False
        if self.size[ra] < self.size[rb]:     # union by size: small group joins big group
            ra, rb = rb, ra
        self.parent[rb] = ra
        self.size[ra] += self.size[rb]
        return True


def find_redundant(edges):
    # Better: Union-Find. Add edges one by one. If both ends already have
    # the same leader, they were connected before, so this edge is extra.
    uf = UnionFind(len(edges) + 1)            # nodes are numbered 1..n
    for u, v in edges:
        if not uf.union(u, v):
            return [u, v]
    return []


edges = [[1, 2], [1, 3], [2, 3]]
print(find_redundant(edges))                                   # [2, 3]
print(find_redundant([[1, 2], [2, 3], [3, 4], [1, 4], [1, 5]]))  # [1, 4]
print(find_redundant_brute(edges))                             # [2, 3]
print(find_redundant_brute([[1, 2], [2, 3], [3, 4], [1, 4], [1, 5]]))  # [1, 4]
```

## Dry run: `find_redundant([[1, 2], [2, 3], [3, 4], [1, 4], [1, 5]])`
Start: `parent = [0, 1, 2, 3, 4, 5]` (index 0 unused), every size = 1.

| Step | Edge | find(u) | find(v) | Same leader? | Action | parent[1..5] after |
|---|---|---|---|---|---|---|
| 1 | (1, 2) | 1 | 2 | No | 2 joins 1, size[1] = 2 | [1, 1, 3, 4, 5] |
| 2 | (2, 3) | 1 | 3 | No | 3 joins 1 (bigger group), size[1] = 3 | [1, 1, 1, 4, 5] |
| 3 | (3, 4) | 1 | 4 | No | 4 joins 1, size[1] = 4 | [1, 1, 1, 1, 5] |
| 4 | (1, 4) | 1 | 1 | **Yes** ❌ | 1 and 4 already connected → cycle | — |

Answer: **[1, 4]** ✅ (the edge `(1, 5)` is never reached, and it's fine: it just hangs a leaf off node 1.)

## Complexity
- Brute force (DFS before each edge): Time **O(n²)**, Space **O(n)** for the graph and the `seen` set.
- Union-Find with path compression + union by size: Time **O(n · α(n))** ≈ O(n), Space **O(n)** for `parent` and `size`.

## Key takeaway
When a problem keeps asking "are these two things connected?" while **connections are being added**, think **Union-Find**: `find` gives each item's group leader, `union` merges two groups, and `union` failing means you just found a **cycle**. It also counts groups easily (start with `n` groups, subtract 1 on every successful union), which solves "Number of Provinces" (LeetCode #547) and "Number of Connected Components" (LeetCode #323).

## My notes
<!-- Write 1–2 lines in your own words here -->
