# Day 23 — Intro to dynamic programming
📅 2026-12-06 · Topic: Intro to dynamic programming · Level: Beginner

## The idea in plain words
**Dynamic programming (DP)** means: break a big problem into smaller problems, solve each small problem **once**, **write the answer down**, and reuse it instead of solving it again.

Remember Fibonacci on Day 9? Plain recursion computed `fib(3)` again and again inside `fib(5)`. DP fixes exactly that waste. If someone asks you "what is 7 × 8?" twice, you don't recompute it the second time, you remember it. DP is just that habit, written in code.

A problem is a good fit for DP when it has two things:
1. **Overlapping sub-problems**: the same smaller question gets asked many times.
2. **Optimal substructure**: the answer to the big problem can be built from answers to smaller ones.

There are two ways to write DP:

| Style | How it works | Direction |
|---|---|---|
| **Memoization (top-down)** | Normal recursion + a dictionary that stores answers already found | Start from the big problem, go down |
| **Tabulation (bottom-up)** | Fill a list from the smallest case upward with a loop, no recursion | Start from the base cases, go up |

Both give the same answer. Tabulation avoids deep recursion, and often you can shrink it to just a couple of variables.

## Problem: Climbing Stairs (LeetCode #70)
You are climbing a staircase with `n` steps. Each time you can climb **1 or 2** steps. In how many **different ways** can you reach the top?

Examples:
- `n = 2` → `2` (1+1, or 2).
- `n = 3` → `3` (1+1+1, 1+2, 2+1).
- `n = 5` → `8`.

**Key observation**: your **last move** onto step `n` was either a 1-step (from step `n-1`) or a 2-step (from step `n-2`). So:

`ways(n) = ways(n-1) + ways(n-2)`, with `ways(1) = 1` and `ways(2) = 2`.

**Brute force**: write that rule as plain recursion. It's correct, but `ways(n-2)` is computed inside `ways(n-1)` **and** again directly, so the work doubles at every level. Time **O(2^n)**. For `n = 40` that's over a hundred million calls.

**Better (DP)**: compute each `ways(i)` only once.
- Memoization: same recursion, but store each answer in a dictionary.
- Tabulation: fill `dp[1], dp[2], ..., dp[n]` in a loop. And since each value only needs the **previous two**, we can keep just two variables. Time **O(n)**, space **O(1)**.

```python
def climb_brute(n):
    # Brute force: plain recursion, recomputes the same steps many times.
    if n <= 2:
        return n                      # 1 step → 1 way, 2 steps → 2 ways
    return climb_brute(n - 1) + climb_brute(n - 2)


def climb_memo(n, memo=None):
    # Top-down DP: same recursion, but remember every answer.
    if memo is None:
        memo = {}
    if n <= 2:
        return n
    if n in memo:                     # already solved → reuse it
        return memo[n]
    memo[n] = climb_memo(n - 1, memo) + climb_memo(n - 2, memo)
    return memo[n]


def climb_stairs(n):
    # Bottom-up DP with only two variables.
    if n <= 2:
        return n
    prev2, prev1 = 1, 2               # ways(1), ways(2)
    for i in range(3, n + 1):
        current = prev1 + prev2       # ways(i) = ways(i-1) + ways(i-2)
        prev2, prev1 = prev1, current # slide the window forward by one step
    return prev1


print(climb_stairs(2))    # 2
print(climb_stairs(3))    # 3
print(climb_stairs(5))    # 8
print(climb_memo(10))     # 89
print(climb_brute(10))    # 89
print(climb_stairs(45))   # 1836311903
```

## Dry run: `climb_stairs(5)`
Start: `prev2 = 1` (ways to reach step 1), `prev1 = 2` (ways to reach step 2).

| i | prev2 (ways(i-2)) | prev1 (ways(i-1)) | current = prev1 + prev2 | after: prev2, prev1 |
|---|---|---|---|---|
| 3 | 1 | 2 | 3 | 2, 3 |
| 4 | 2 | 3 | 5 | 3, 5 |
| 5 | 3 | 5 | 8 | 5, 8 |

Return `prev1 = 8` ✅. Notice the numbers 1, 2, 3, 5, 8: it's the Fibonacci pattern again, just shifted by one.

## Complexity
- Brute force recursion: Time **O(2^n)**, Space **O(n)** (recursion stack).
- Memoization: Time **O(n)** (each `n` solved once), Space **O(n)** (dictionary + stack).
- Bottom-up with two variables: Time **O(n)**, Space **O(1)**.

## Key takeaway
DP = **recursion that remembers**. Find the rule that builds the answer from smaller answers (here: "the last move was 1 step or 2 steps"), set the base cases, then either cache the recursion (top-down) or fill a table from the bottom up. If each answer only needs the last few values, keep just those variables. The same pattern solves Min Cost Climbing Stairs (LeetCode #746) and House Robber (LeetCode #198).

## My notes
<!-- Write 1–2 lines in your own words here -->
