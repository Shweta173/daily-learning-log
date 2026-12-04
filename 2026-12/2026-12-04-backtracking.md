# Day 21 — Backtracking
📅 2026-12-04 · Topic: Backtracking · Level: Beginner

## The idea in plain words
Imagine you're walking through a maze. At every fork you **pick one option**, walk forward, and if you hit a dead end (or finish), you **step back** and try the next option. That "step back and try something else" is **backtracking**.

It is recursion (Day 9) with one extra habit: **undo your choice** after you return. Every backtracking solution follows the same 3-step rhythm:

1. **Choose**: add one option to the current path.
2. **Explore**: call the function again to fill the rest.
3. **Un-choose**: remove that option, so the next option starts from a clean path.

```
                    []
        /           |           \
      [1]          [2]          [3]          choose the 1st number
     /   \        /   \        /   \
  [1,2] [1,3]  [2,1] [2,3]  [3,1] [3,2]      choose the 2nd number
    |     |      |     |      |     |
[1,2,3][1,3,2][2,1,3][2,3,1][3,1,2][3,2,1]   path is full → save it
```

Each branch is a "what if I pick this?". When a path is full, we save a copy and go back up.

| Word | Meaning |
|---|---|
| **Path** | The choices made so far (e.g. `[2, 1]`). |
| **Base case** | The path is complete → save a **copy** of it. |
| **Un-choose** | `path.pop()` after the recursive call, so the path is clean for the next option. |
| **Pruning** | Skip options that can't work (here: numbers already used). This is what makes backtracking faster than blind brute force. |

## Problem: Permutations (LeetCode #46)
Given a list of **distinct** integers `nums`, return **all** possible orderings (permutations). Any order of the answer is fine.

Example: `nums = [1, 2, 3]` → `[[1,2,3],[1,3,2],[2,1,3],[2,3,1],[3,1,2],[3,2,1]]` (that's 3! = 6 orderings).

**Brute force**: fill each of the `n` positions with **any** of the `n` numbers, giving `n^n` sequences, then keep only the ones with no repeated number. For `n = 3` that's 27 sequences to build and check, only 6 survive. For `n = 8` it's 16,777,216 sequences to get 40,320 answers. Time **O(n^n · n)**.

**Better**: **backtracking with a `used` list**. While building the path, never pick a number that's already in it. We never build a "bad" sequence, so we only walk the n! good ones. Time **O(n · n!)**.

```python
from itertools import product


def permute_brute(nums):
    # Brute force: try every way to fill n slots with any of the n numbers
    # (n^n sequences), then keep the ones with no repeated number.
    n = len(nums)
    result = []
    for seq in product(nums, repeat=n):      # e.g. (1, 1, 1), (1, 1, 2), ...
        if len(set(seq)) == n:               # all numbers different → valid
            result.append(list(seq))
    return result


def permute(nums):
    # Better: backtracking. Build one path at a time and skip numbers
    # that are already used, so every full path is a valid answer.
    result = []
    path = []
    used = [False] * len(nums)

    def backtrack():
        if len(path) == len(nums):           # base case: path is full
            result.append(path[:])           # save a COPY (path keeps changing)
            return
        for i in range(len(nums)):
            if used[i]:                      # prune: already in the path
                continue
            used[i] = True                   # 1. choose
            path.append(nums[i])
            backtrack()                      # 2. explore
            path.pop()                       # 3. un-choose
            used[i] = False

    backtrack()
    return result


print(permute([1, 2, 3]))         # [[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]
print(permute([0, 1]))            # [[0, 1], [1, 0]]
print(permute_brute([1, 2, 3]))   # [[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]
print(len(permute([1, 2, 3, 4]))) # 24
```

## Dry run: `permute([1, 2, 3])` (first few steps)

| Step | Action | path | used (1,2,3) | result size |
|---|---|---|---|---|
| 1 | choose 1 | [1] | T F F | 0 |
| 2 | choose 2 (1 is used, skip) | [1, 2] | T T F | 0 |
| 3 | choose 3 → path full, save | [1, 2, 3] | T T T | 1 |
| 4 | un-choose 3, then un-choose 2 | [1] | T F F | 1 |
| 5 | choose 3 | [1, 3] | T F T | 1 |
| 6 | choose 2 → path full, save | [1, 3, 2] | T T T | 2 |
| 7 | un-choose 2, 3, then 1 | [] | F F F | 2 |
| 8 | choose 2, then 1, then 3 → save | [2, 1, 3] | T T T | 3 |
| … | same pattern for the rest | … | … | 6 |

Answer: **6 permutations** ✅. Notice the path goes back to `[]` between branches: that's the "un-choose" step doing its job.

## Complexity
- Brute force (all n^n sequences, then filter): Time **O(n^n · n)**, Space **O(n)** extra besides the output.
- Backtracking: Time **O(n · n!)** (n! answers, each takes O(n) to copy), Space **O(n)** for `path`, `used` and the recursion stack (besides the output).

## Key takeaway
When a problem says "return **all** combinations / permutations / subsets / ways", think **backtracking**: **choose → explore → un-choose**, save a **copy** at the base case, and **prune** choices that can't lead to an answer. The same template solves Subsets (LeetCode #78), Combination Sum (LeetCode #39) and N-Queens (LeetCode #51): only the "what can I choose next?" rule changes.

## My notes
<!-- Write 1–2 lines in your own words here -->
