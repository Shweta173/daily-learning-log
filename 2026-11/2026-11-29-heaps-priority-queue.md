# Day 16 — Heaps / priority queue
📅 2026-11-29 · Topic: Heaps / priority queue · Level: Beginner

## The idea in plain words
Sometimes you don't need a list to be fully sorted. You only need to grab the **smallest** (or **biggest**) item quickly, again and again. That is what a **heap** is for.

A **min-heap** is a binary tree (Day 14) with one rule:

> Every parent is **smaller than or equal to** its children.

So the smallest value is always at the **top** (the root). It is *not* fully sorted: the left and right sides can be in any order, only "parent ≤ children" must hold.

```
          1
        /   \
       3     2
      / \   /
     7   4 5
```

In Python a heap is stored as a plain list, and the `heapq` module keeps the rule for you: `[1, 3, 2, 7, 4, 5]`. A **priority queue** is just "a queue where the most important item comes out first", and a heap is the usual way to build one.

| Operation | `heapq` call | Time |
|---|---|---|
| Look at the smallest | `heap[0]` | O(1) |
| Add a value | `heapq.heappush(heap, x)` | O(log n) |
| Remove the smallest | `heapq.heappop(heap)` | O(log n) |
| Turn a list into a heap | `heapq.heapify(lst)` | O(n) |

Python only has a **min**-heap. For a max-heap, a common trick is to push `-x` and flip the sign back when you pop.

## Problem: Kth Largest Element in an Array (LeetCode #215)
Given an integer array `nums` and an integer `k`, return the **k-th largest** element. (It is the k-th largest in sorted order, so duplicates count: in `[3, 3, 1]` the 2nd largest is 3.)

**Brute force**: sort the whole array in descending order and take index `k - 1`. Easy and correct, but it sorts all n numbers even though we only care about the top k. Time **O(n log n)**.

**Better**: keep a **min-heap of size k** holding "the k biggest numbers seen so far".
- Push each number into the heap.
- If the heap grows bigger than k, pop the smallest, because it can't be in the top k.
- At the end, the heap holds the k largest numbers, and the **smallest of them** (`heap[0]`) is the k-th largest.

Each push/pop costs O(log k), so the total is **O(n log k)**. When k is small, that is much faster than sorting everything.

```python
import heapq


def kth_largest_brute(nums, k):
    # Brute force: sort everything, biggest first, then pick position k-1
    return sorted(nums, reverse=True)[k - 1]


def kth_largest(nums, k):
    # Better: a min-heap that never holds more than k numbers
    heap = []
    for x in nums:
        heapq.heappush(heap, x)       # add the new number
        if len(heap) > k:
            heapq.heappop(heap)       # throw away the smallest; it's not in the top k
    return heap[0]                    # smallest of the top k = k-th largest


print(kth_largest([3, 2, 1, 5, 6, 4], 2))                # 5
print(kth_largest([3, 2, 3, 1, 2, 4, 5, 5, 6], 4))       # 4
print(kth_largest_brute([3, 2, 1, 5, 6, 4], 2))          # 5
print(kth_largest_brute([3, 2, 3, 1, 2, 4, 5, 5, 6], 4)) # 4
print(kth_largest([7], 1))                               # 7

# Bonus: max-heap trick with negative numbers
max_heap = []
for x in [3, 1, 4, 1, 5]:
    heapq.heappush(max_heap, -x)
print(-heapq.heappop(max_heap))                          # 5
```

## Dry run: `nums = [3, 2, 1, 5, 6, 4]`, `k = 2`

| Step | x | Heap after push | Size > 2? | Heap after (maybe) pop |
|---|---|---|---|---|
| 1 | 3 | [3] | no | [3] |
| 2 | 2 | [2, 3] | no | [2, 3] |
| 3 | 1 | [1, 3, 2] | yes → pop 1 | [2, 3] |
| 4 | 5 | [2, 3, 5] | yes → pop 2 | [3, 5] |
| 5 | 6 | [3, 5, 6] | yes → pop 3 | [5, 6] |
| 6 | 4 | [4, 6, 5] | yes → pop 4 | [5, 6] |

The heap ends as `[5, 6]`, the two biggest numbers. `heap[0] = 5` is the answer ✅

## Complexity
- Brute force (sort everything): Time O(n log n), Space O(n) for the sorted copy.
- Min-heap of size k: Time **O(n log k)**, Space **O(k)**.

## Key takeaway
A heap gives you the smallest item in O(1) and lets you add or remove in O(log n), without sorting everything. For "top k" or "k-th largest" problems, keep a **min-heap of size k**: the smallest value in it is your answer. Python's `heapq` is a min-heap; use negative numbers when you need a max-heap.

## My notes
<!-- Write 1–2 lines in your own words here -->
