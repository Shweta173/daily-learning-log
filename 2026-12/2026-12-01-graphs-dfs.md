# Day 18 — Graphs: DFS
📅 2026-12-01 · Topic: Graphs: DFS · Level: Beginner

## The idea in plain words
Yesterday (Day 17) we explored a graph in **rings** with BFS. **DFS (Depth-First Search)** explores it like walking through a **maze**: keep going down one path as far as you can, and only when you hit a dead end, **walk back** (backtrack) and try the next path.

1. Start at a node and mark it as **seen**.
2. Pick one not-yet-seen neighbour and go there, then do the same thing from there.
3. When a node has no unseen neighbours left, go back to the node you came from.

DFS is naturally written with **recursion** (Day 9): "visit me, then visit each of my neighbours". The call stack remembers the way back for us. You can also write it with your own **stack** (Day 11) instead of recursion.

```
      A
     / \
    B   C        DFS from A visits: A → B → D → C → E
     \ / \       (goes deep down A-B-D first, then backs up to try C)
      D   E
```

DFS does **not** give the shortest path (BFS does). But it is perfect when you just need to **reach everything that is connected**: counting groups, checking if a path exists, finding cycles.

| Piece | What it does |
|---|---|
| Recursive `dfs(node)` | Visit a node, then call `dfs` on each unseen neighbour |
| `seen` set (or marking the grid) | Stops us visiting a node twice (and looping forever) |
| Explicit stack (`list` with `append`/`pop`) | Same idea without recursion; safe for very big inputs |

| | BFS | DFS |
|---|---|---|
| Uses | Queue | Stack / recursion |
| Explores | Ring by ring | One path deep, then back up |
| Best for | Shortest path (fewest steps) | "Is it connected?", counting groups, cycles |

## Problem: Number of Islands (LeetCode #200)
You get a grid of `"1"` (land) and `"0"` (water). An **island** is a group of land cells joined up/down/left/right. Count the islands.

**Brute force**: for every land cell, figure out "which island is it in?" by comparing it with all the land cells already labelled. A simple way: give every land cell its own label, then keep scanning the whole grid and merging labels of touching land cells until nothing changes. Each pass is O(rows × cols), and in the worst case (a long snake-shaped island) you need O(rows × cols) passes, so time is **O((rows × cols)²)**.

**Better**: **DFS flood fill**. Scan the grid. When you find a land cell you haven't seen, that's a **new island**: add 1 to the count, then run DFS from it to "sink" (mark) every land cell connected to it. Those cells will never be counted again. Each cell is visited once, so time is **O(rows × cols)**.

```python
def num_islands_brute(grid):
    # Brute force: give every land cell its own label,
    # then keep merging labels of touching cells until nothing changes.
    rows, cols = len(grid), len(grid[0])
    label = [[0] * cols for _ in range(rows)]
    next_label = 1
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == "1":
                label[r][c] = next_label
                next_label += 1
    changed = True
    while changed:                            # one full pass over the grid each time
        changed = False
        for r in range(rows):
            for c in range(cols):
                if label[r][c] == 0:
                    continue
                for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                    nr, nc = r + dr, c + dc
                    if 0 <= nr < rows and 0 <= nc < cols and label[nr][nc] != 0:
                        smaller = min(label[r][c], label[nr][nc])
                        if label[r][c] != smaller or label[nr][nc] != smaller:
                            label[r][c] = label[nr][nc] = smaller
                            changed = True
    # Each island ends up with one shared label; count the different labels
    return len({label[r][c] for r in range(rows) for c in range(cols) if label[r][c] != 0})


def num_islands(grid):
    # Better: DFS flood fill. Every time we find unseen land, it's a new island,
    # and DFS marks the whole island so we never count it again.
    grid = [row[:] for row in grid]           # copy so we don't change the input
    rows, cols = len(grid), len(grid[0])

    def dfs(r, c):
        # Stop if we're off the grid or on water / already-visited land
        if r < 0 or r >= rows or c < 0 or c >= cols or grid[r][c] != "1":
            return
        grid[r][c] = "#"                      # mark visited ("sink" the land)
        dfs(r + 1, c)                         # go deep in every direction
        dfs(r - 1, c)
        dfs(r, c + 1)
        dfs(r, c - 1)

    count = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == "1":             # unseen land = a brand-new island
                count += 1
                dfs(r, c)                     # sink the whole island
    return count


def num_islands_stack(grid):
    # Same DFS, but with our own stack instead of recursion
    # (no "maximum recursion depth" error on huge grids).
    grid = [row[:] for row in grid]
    rows, cols = len(grid), len(grid[0])
    count = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] != "1":
                continue
            count += 1
            grid[r][c] = "#"
            stack = [(r, c)]
            while stack:
                cr, cc = stack.pop()          # pop from the END = go deep first
                for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                    nr, nc = cr + dr, cc + dc
                    if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == "1":
                        grid[nr][nc] = "#"
                        stack.append((nr, nc))
    return count


grid1 = [
    ["1", "1", "0", "0", "0"],
    ["1", "1", "0", "0", "0"],
    ["0", "0", "1", "0", "0"],
    ["0", "0", "0", "1", "1"],
]
grid2 = [
    ["1", "1", "1"],
    ["0", "1", "0"],
    ["1", "1", "1"],
]
print(num_islands(grid1))                     # 3
print(num_islands(grid2))                     # 1
print(num_islands([["0", "0"]]))              # 0
print(num_islands_stack(grid1))               # 3
print(num_islands_brute(grid1))               # 3
print(num_islands_brute(grid2))               # 1

# Bonus: plain recursive DFS on an adjacency list (visit order)
graph = {"A": ["B", "C"], "B": ["D"], "C": ["D", "E"], "D": [], "E": []}
seen = set()
order = []


def visit(node):
    seen.add(node)
    order.append(node)
    for nxt in graph[node]:
        if nxt not in seen:
            visit(nxt)


visit("A")
print(order)                                  # ['A', 'B', 'D', 'C', 'E']
```

## Dry run: `num_islands(grid1)`
```
row 0:  1 1 0 0 0
row 1:  1 1 0 0 0
row 2:  0 0 1 0 0
row 3:  0 0 0 1 1
```

| Scan reaches | Cell is | Action | Cells sunk by DFS | count |
|---|---|---|---|---|
| (0,0) | land "1" | new island → DFS | (0,0) → (1,0) → (1,1) → (0,1) | 1 |
| (0,1), (1,0), (1,1) | "#" | already sunk, skip | — | 1 |
| (2,2) | land "1" | new island → DFS | (2,2) (no land neighbours) | 2 |
| (3,3) | land "1" | new island → DFS | (3,3) → (3,4) | 3 |
| (3,4) | "#" | already sunk, skip | — | 3 |

Every other cell is water, so the answer is **3** ✅

Notice how the first DFS went **deep**: from (0,0) it went down to (1,0), then right to (1,1), then up to (0,1), before backing all the way out.

## Complexity
- Brute force (merge labels pass after pass): Time O((rows × cols)²), Space O(rows × cols) for the labels.
- DFS flood fill: Time **O(rows × cols)** (each cell is sunk once), Space **O(rows × cols)** in the worst case for the recursion / stack (a grid that is all land).
- Plain DFS on a graph with V nodes and E edges: Time **O(V + E)**, Space **O(V)**.

## Key takeaway
DFS = "visit me, mark me, then go deep into each unseen neighbour". Use it when you need to **reach everything connected**, not the shortest path. The pattern "scan every cell; when you find an unvisited one, count it and DFS to mark its whole group" counts **connected components** (islands, friend circles, regions) in O(rows × cols). For very large inputs, swap recursion for an explicit stack.

## My notes
<!-- Write 1–2 lines in your own words here -->
