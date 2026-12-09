# Day 26 — Bit manipulation
📅 2026-12-09 · Topic: Bit manipulation · Level: Beginner

## The idea in plain words
Inside the computer every integer is stored as **bits**: a row of 0s and 1s. For example `5` is `101` and `3` is `011`. Bit manipulation means working on those 0s and 1s directly, which is very fast and often needs no extra memory.

There are a few basic operators. Python works on each pair of bits at the same position:

| Operator | Name | Rule for one pair of bits | Example (`5` = `101`, `3` = `011`) |
|---|---|---|---|
| `a & b` | AND | 1 only if **both** are 1 | `101 & 011 = 001` → 1 |
| `a \| b` | OR | 1 if **at least one** is 1 | `101 \| 011 = 111` → 7 |
| `a ^ b` | XOR | 1 if the bits are **different** | `101 ^ 011 = 110` → 6 |
| `a << 1` | left shift | move all bits left (×2) | `101 << 1 = 1010` → 10 |
| `a >> 1` | right shift | move all bits right (÷2) | `101 >> 1 = 10` → 2 |

Today's star is **XOR**. It has three magic rules:
- `x ^ 0 = x` (XOR with 0 changes nothing)
- `x ^ x = 0` (a number cancels itself)
- order does not matter: `a ^ b ^ a = a ^ a ^ b = b`

So if you XOR a list where every number appears **twice** except one, all the pairs cancel to 0 and only the lonely number is left.

## Problem: Single Number (LeetCode #136)
You get a non-empty list `nums`. Every number appears **exactly twice**, except **one** number that appears once. Find that one number. Try to use O(n) time and O(1) extra space.

Examples:
- `nums = [2, 2, 1]` → `1`
- `nums = [4, 1, 2, 1, 2]` → `4`
- `nums = [1]` → `1`

**Brute force**: for each number, count how many times it appears in the whole list. The one with count 1 is the answer. Counting is O(n) and we do it for each of the n numbers, so Time **O(n²)**.

**Hashing (Day 5 idea)**: count with a dictionary in one pass, then find the count of 1. Time **O(n)**, but Space **O(n)** for the dictionary.

**Better (XOR)**: start with `result = 0` and XOR every number into it. Pairs cancel (`x ^ x = 0`), and the single number survives (`0 ^ x = x`). Time **O(n)**, Space **O(1)**, no dictionary needed.

```python
def single_number_brute(nums):
    # Brute force: count each number by scanning the whole list.
    for x in nums:
        if nums.count(x) == 1:                 # count() is itself a full scan
            return x


def single_number_hash(nums):
    # Hashing: count everything once, then pick the number seen once.
    counts = {}
    for x in nums:
        counts[x] = counts.get(x, 0) + 1
    for x, c in counts.items():
        if c == 1:
            return x


def single_number(nums):
    # XOR: pairs cancel to 0, the single number is left over.
    result = 0
    for x in nums:
        result ^= x                            # same as result = result ^ x
    return result


print(single_number([2, 2, 1]))              # 1
print(single_number([4, 1, 2, 1, 2]))        # 4
print(single_number([1]))                    # 1
print(single_number([-3, 7, 7]))             # -3
print(single_number_hash([4, 1, 2, 1, 2]))   # 4
print(single_number_brute([4, 1, 2, 1, 2]))  # 4
print(5 & 3, 5 | 3, 5 ^ 3)                   # 1 7 6
print(bin(5 ^ 3))                            # 0b110
```

## Dry run: `single_number([4, 1, 2, 1, 2])`
Numbers in binary: `4 = 100`, `1 = 001`, `2 = 010`.

| step | x | x in binary | result before | result ^ x (binary) | result after |
|---|---|---|---|---|---|
| 1 | 4 | 100 | 0 (000) | 000 ^ 100 = 100 | 4 |
| 2 | 1 | 001 | 4 (100) | 100 ^ 001 = 101 | 5 |
| 3 | 2 | 010 | 5 (101) | 101 ^ 010 = 111 | 7 |
| 4 | 1 | 001 | 7 (111) | 111 ^ 001 = 110 | 6 |
| 5 | 2 | 010 | 6 (110) | 110 ^ 010 = 100 | 4 |

Return `4` ✅. The two 1s cancelled each other, the two 2s cancelled each other, and only `4` was left.

## Complexity
- Brute force (`count` for each number): Time **O(n²)**, Space **O(1)**.
- Hashing with a dictionary: Time **O(n)**, Space **O(n)**.
- XOR: Time **O(n)**, Space **O(1)**.

## Key takeaway
Remember the XOR rules: `x ^ x = 0`, `x ^ 0 = x`, and order does not matter. Whenever things come in **pairs** and you need the one that is not paired, XOR everything together. Other handy tricks: `n & 1` tells you if `n` is odd, and `n & (n - 1)` removes the lowest 1-bit (so `n > 0 and n & (n - 1) == 0` means `n` is a power of two). Next steps: Number of 1 Bits (LeetCode #191), Missing Number (#268), Counting Bits (#338), and Power of Two (#231).

## My notes
<!-- Write 1–2 lines in your own words here -->
