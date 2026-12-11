# Day 28 — Intervals
📅 2026-12-11 · Topic: Intervals · Level: Beginner

## The idea in plain words
An **interval** is a range with a start and an end, like a meeting from 1 to 3 → `[1, 3]`.
Interval problems ask things like "which ranges overlap?" or "squash overlapping ranges into one".

The big trick: **sort the intervals by start time first.** Once they are in order, you only ever need to compare an interval with the **one just before it** — no need to compare every pair.

Two sorted intervals `[a, b]` and `[c, d]` (with `a <= c`) **overlap** when the next one starts before the previous one ends:

| Previous | Next | `c <= b`? | Overlap? | Merged |
|---|---|---|---|---|
| [1, 3] | [2, 6] | 2 <= 3 ✅ | yes | [1, 6] |
| [1, 4] | [4, 5] | 4 <= 4 ✅ | yes (they touch) | [1, 5] |
| [1, 10] | [2, 3] | 2 <= 10 ✅ | yes (fully inside) | [1, 10] |
| [1, 3] | [5, 7] | 5 <= 3 ❌ | no | keep both |

Watch the third row: the merged end is `max(b, d)`, not just `d` — a short interval inside a long one must not shrink it.

## Problem: Merge Intervals (LeetCode #56)
Given a list of intervals, merge all overlapping ones and return the list of non-overlapping intervals that cover the same ranges.

Example: `[[1,3],[2,6],[8,10],[15,18]]` → `[[1,6],[8,10],[15,18]]`

**Brute force** — keep comparing every pair of intervals; whenever two overlap, merge them and start scanning again. Each pass is O(n²), and you may need many passes → O(n³) in the worst case. Messy and slow.

**Better** — sort by start, then walk once. Keep a `merged` list. For each interval: if it overlaps the **last** interval in `merged`, stretch that last one's end; otherwise append it as a new block → O(n log n) for the sort, O(n) for the walk.

```python
def merge(intervals):
    if not intervals:
        return []

    intervals.sort(key=lambda x: x[0])   # sort by start time
    merged = [intervals[0]]              # first interval starts the answer

    for start, end in intervals[1:]:
        last = merged[-1]                # the most recent merged block
        if start <= last[1]:             # overlaps (or touches) the last block
            last[1] = max(last[1], end)  # stretch the end; max handles "fully inside"
        else:
            merged.append([start, end])  # gap -> begin a new block

    return merged


print(merge([[1, 3], [2, 6], [8, 10], [15, 18]]))  # [[1, 6], [8, 10], [15, 18]]
print(merge([[1, 4], [4, 5]]))                     # [[1, 5]]
print(merge([[1, 10], [2, 3], [4, 5]]))            # [[1, 10]]
print(merge([[5, 7], [1, 3]]))                     # [[1, 3], [5, 7]]
```

## Dry run: `[[1,3],[2,6],[8,10],[15,18]]`
(already sorted by start)

| Interval | Last block in `merged` | `start <= last end`? | Action | `merged` after |
|---|---|---|---|---|
| [1, 3] | — | — | start the list | [[1,3]] |
| [2, 6] | [1, 3] | 2 <= 3 ✅ | end = max(3, 6) = 6 | [[1,6]] |
| [8, 10] | [1, 6] | 8 <= 6 ❌ | append | [[1,6],[8,10]] |
| [15, 18] | [8, 10] | 15 <= 10 ❌ | append | [[1,6],[8,10],[15,18]] |

Result: `[[1, 6], [8, 10], [15, 18]]` ✅

## Complexity
- Time: O(n log n) — the sort dominates; the walk is O(n)
- Space: O(n) for the output list (plus whatever the sort uses)

## Key takeaway
For interval problems, **sort by start first**. After sorting, overlaps can only happen between neighbours, so one pass with "compare to the last block" is enough. Merge with `max` of the ends, and remember that touching (`start == end`) usually counts as overlapping.

## My notes
<!-- Write 1–2 lines in your own words here -->
