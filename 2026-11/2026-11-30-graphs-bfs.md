# Day 17 — Graphs: BFS
📅 2026-11-30 · Topic: Graphs: BFS · Level: Beginner

## The idea in plain words
A **graph** is just a set of **nodes** (dots) joined by **edges** (lines). A tree (Day 14) is one kind of graph, but graphs can have loops and many paths between two nodes. A grid is a graph too: each cell is a node, joined to its up/down/left/right neighbours.

**BFS (Breadth-First Search)** explores a graph in **rings**, like a ripple when you drop a stone in water:

1. Start at one node and put it in a **queue** (Day 12).
2. Take the front node out, and put all its **not-yet-seen** neighbours at the back.
3. Repeat until the queue is empty.

Because the queue is first-in-first-out, BFS visits everything 1 step away, then everything 2 steps away, and so on. That is why BFS finds the **shortest path** (fewest steps) in a graph where every edge costs the same.

```
      A
     / \
    B   C        BFS from A visits: A → B, C → D, E
     \ / \                          (level 0) (level 1) (level 2)
      D   E
```

The one rule you must not forget: **mark a node as seen when you put it in the queue**, not when you take it out. Otherwise the same node can be added many times (and a graph with a loop can run forever).

| Piece | What it does |
|---|---|
| `deque` | The queue; `popleft()` is O(1) |
| `seen` set (or marking the grid) | Stops us visiting a node twice |
| `for _ in range(len(queue))` | Processes one whole level at a time, so we can count steps |

## Problem: Rotting Oranges (LeetCode #994)
You get a grid where `0` = empty, `1` = fresh orange, `2` = rotten orange. Every minute, any fresh orange next to a rotten one (up/down/left/right) becomes rotten. Return the **minimum number of minutes** until no fresh orange is left, or `-1` if that can never happen.

**Brute force**: simulate minute by minute. Each minute, scan the **whole grid**, find every fresh orange touching a rotten one, rot them all, and repeat until nothing changes. Each minute costs O(rows × cols), and there can be up to O(rows × cols) minutes, so time is **O((rows × cols)²)**.

**Better**: **multi-source BFS**. Put **all** rotten oranges into the queue at the start, since they all spread at the same time. Each BFS level is exactly one minute. We touch each cell only once, so time is **O(rows × cols)**. Keep a count of fresh oranges: if it is not 0 at the end, some orange was unreachable, so return -1.

```python
from collections import deque


def oranges_rotting_brute(grid):
    # Brute force: simulate minute by minute.
    # Each minute, scan the WHOLE grid and rot every fresh orange next to a rotten one.
    grid = [row[:] for row in grid]          # copy so we don't change the input
    rows, cols = len(grid), len(grid[0])
    minutes = 0
    while True:
        to_rot = []
        for r in range(rows):
            for c in range(cols):
                if grid[r][c] == 1:
                    for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                        nr, nc = r + dr, c + dc
                        if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 2:
                            to_rot.append((r, c))
                            break
        if not to_rot:
            break                             # nothing changed this minute
        for r, c in to_rot:
            grid[r][c] = 2
        minutes += 1
    # If any fresh orange is left, it can never rot
    if any(1 in row for row in grid):
        return -1
    return minutes


def oranges_rotting(grid):
    # Better: multi-source BFS. All rotten oranges start in the queue together.
    grid = [row[:] for row in grid]
    rows, cols = len(grid), len(grid[0])
    queue = deque()
    fresh = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 2:
                queue.append((r, c))          # every rotten orange is a starting point
            elif grid[r][c] == 1:
                fresh += 1

    minutes = 0
    while queue and fresh > 0:
        # Everything in the queue right now = one "level" = one minute
        for _ in range(len(queue)):
            r, c = queue.popleft()
            for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                nr, nc = r + dr, c + dc
                if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
                    grid[nr][nc] = 2          # mark it rotten = mark it visited
                    fresh -= 1
                    queue.append((nr, nc))
        minutes += 1

    return minutes if fresh == 0 else -1


print(oranges_rotting([[2, 1, 1], [1, 1, 0], [0, 1, 1]]))        # 4
print(oranges_rotting([[2, 1, 1], [0, 1, 1], [1, 0, 1]]))        # -1
print(oranges_rotting([[0, 2]]))                                 # 0
print(oranges_rotting_brute([[2, 1, 1], [1, 1, 0], [0, 1, 1]]))  # 4
print(oranges_rotting_brute([[2, 1, 1], [0, 1, 1], [1, 0, 1]]))  # -1

# Bonus: plain BFS on an adjacency list (visit order, level by level)
graph = {"A": ["B", "C"], "B": ["D"], "C": ["D", "E"], "D": [], "E": []}
seen = {"A"}
order = []
q = deque(["A"])
while q:
    node = q.popleft()
    order.append(node)
    for nxt in graph[node]:
        if nxt not in seen:
            seen.add(nxt)
            q.append(nxt)
print(order)                                                     # ['A', 'B', 'C', 'D', 'E']
```

## Dry run: `grid = [[2,1,1],[1,1,0],[0,1,1]]`
Start: queue = [(0,0)], fresh = 6.

| Minute | Taken from queue | Newly rotten | fresh left | Queue for next minute |
|---|---|---|---|---|
| 1 | (0,0) | (1,0), (0,1) | 4 | [(1,0), (0,1)] |
| 2 | (1,0), (0,1) | (1,1), (0,2) | 2 | [(1,1), (0,2)] |
| 3 | (1,1), (0,2) | (2,1) | 1 | [(2,1)] |
| 4 | (2,1) | (2,2) | 0 | [(2,2)] |

`fresh` hits 0 after minute 4, so the loop stops and the answer is **4** ✅

In the second example, the orange at (2,0) has no neighbours that can ever rot it, so `fresh` stays at 1 and we return **-1**.

## Complexity
- Brute force (scan the grid every minute): Time O((rows × cols)²), Space O(rows × cols) for the grid copy.
- Multi-source BFS: Time **O(rows × cols)**, Space **O(rows × cols)** for the queue (and the copy).
- Plain BFS on a graph with V nodes and E edges: Time **O(V + E)**, Space **O(V)**.

## Key takeaway
BFS = queue + "seen" marks, and it explores in rings, so it gives the **fewest steps** from the start. Process the queue **one level at a time** (`for _ in range(len(queue))`) when you need to count steps or minutes. When many places spread at once, put **all** of them in the queue at the start (multi-source BFS).

## My notes
<!-- Write 1–2 lines in your own words here -->
