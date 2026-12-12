# Day 29 — Matrix problems
📅 2026-12-12 · Topic: Matrix problems · Level: Beginner

## The idea in plain words
A **matrix** is a grid: a list of rows, where each row is a list. You reach a cell with `matrix[row][col]`.
In a 3×3 grid, `matrix[0][2]` is the top-right cell and `matrix[2][0]` is the bottom-left.

Many matrix problems are about **moving cells to new positions** (rotate, flip, spiral) or **looking at neighbours** (up, down, left, right).
The trick is to write down where one cell goes, find the pattern, and then split a hard move into a few easy moves.

Two easy moves you should know:

| Move | What it does | Cell `(r, c)` goes to |
|---|---|---|
| Transpose | flips over the main diagonal (rows become columns) | `(c, r)` |
| Reverse each row | mirrors left ↔ right | `(r, n-1-c)` |
| **Both, in that order** | **rotates 90° clockwise** | `(c, n-1-r)` |

## Problem: Rotate Image (LeetCode #48)
Given an `n × n` matrix, rotate it 90° clockwise **in place** (change the same grid, don't build a new one).

Example:
```
1 2 3        7 4 1
4 5 6   →    8 5 2
7 8 9        9 6 3
```

**Brute force** — make a new empty `n × n` grid and copy each cell: `new[c][n-1-r] = matrix[r][c]`, then copy it back. Easy to understand, O(n²) time, but it uses **O(n²) extra space** — not allowed when the problem says "in place".

**Better** — do it in two simple in-place steps: **transpose**, then **reverse every row**. Both steps just swap cells inside the same grid → O(n²) time, **O(1) extra space**.

```python
def rotate(matrix):
    n = len(matrix)

    # Step 1: transpose -> swap matrix[i][j] with matrix[j][i]
    for i in range(n):
        for j in range(i + 1, n):        # only above the diagonal, so each pair swaps once
            matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]

    # Step 2: reverse every row
    for row in matrix:
        row.reverse()

    return matrix                        # LeetCode returns nothing; we return it to print


print(rotate([[1, 2, 3], [4, 5, 6], [7, 8, 9]]))  # [[7, 4, 1], [8, 5, 2], [9, 6, 3]]
print(rotate([[1, 2], [3, 4]]))                   # [[3, 1], [4, 2]]
print(rotate([[5]]))                              # [[5]]
```

## Dry run: `[[1,2,3],[4,5,6],[7,8,9]]`

**Step 1 — transpose** (swap only pairs above the diagonal):

| Swap | Cells | Grid after |
|---|---|---|
| (0,1) ↔ (1,0) | 2 ↔ 4 | [[1,4,3],[2,5,6],[7,8,9]] |
| (0,2) ↔ (2,0) | 3 ↔ 7 | [[1,4,7],[2,5,6],[3,8,9]] |
| (1,2) ↔ (2,1) | 6 ↔ 8 | [[1,4,7],[2,5,8],[3,6,9]] |

**Step 2 — reverse each row:**

| Row | Before | After |
|---|---|---|
| 0 | [1, 4, 7] | [7, 4, 1] |
| 1 | [2, 5, 8] | [8, 5, 2] |
| 2 | [3, 6, 9] | [9, 6, 3] |

Result: `[[7, 4, 1], [8, 5, 2], [9, 6, 3]]` ✅

## Complexity
- Time: O(n²) — every cell is touched a constant number of times
- Space: O(1) — only swaps inside the same grid

## Key takeaway
For a tricky matrix move, track where **one cell** `(r, c)` ends up, then break the move into simple steps like transpose and row-reverse. Rotate clockwise = transpose + reverse rows. (Counter-clockwise = transpose + reverse columns.) When transposing in place, loop only over `j > i`, or every pair gets swapped twice and nothing changes.

## My notes
<!-- Write 1–2 lines in your own words here -->
