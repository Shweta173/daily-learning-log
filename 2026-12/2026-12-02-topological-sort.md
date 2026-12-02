# Day 19 — Topological sort
📅 2026-12-02 · Topic: Topological sort · Level: Beginner

## The idea in plain words
Some things must happen **before** others. You must put on socks before shoes. You must take "Intro to Programming" before "Data Structures". A **topological sort** is simply an order of all the tasks where **every task comes after the tasks it depends on**.

We draw it as a **directed graph**: an arrow `A → B` means "A must be done before B".

```
      0
     / \          0 → 1, 0 → 2, 1 → 3, 2 → 3
    v   v
    1   2         Valid orders: 0, 1, 2, 3   or   0, 2, 1, 3
     \ /          (3 must wait for both 1 and 2)
      v
      3
```

The easiest way to find an order is **Kahn's algorithm**, which is just BFS (Day 17) with a counter:

1. For each task, count how many arrows point **into** it. This is its **in-degree** = "how many things am I still waiting for?"
2. Put every task with in-degree **0** (waiting for nothing) into a queue.
3. Take a task out of the queue, add it to the answer, and for each task it unlocks, subtract 1 from that task's in-degree. If it drops to 0, it's ready, so add it to the queue.
4. If at the end some tasks were never taken, they are stuck in a **cycle** (A waits for B, B waits for A), so no valid order exists.

Topological order only exists for a **DAG** (Directed Acyclic Graph = arrows, no cycles).

| Piece | What it does |
|---|---|
| `indegree[c]` | How many prerequisites course `c` is still waiting for |
| Queue of in-degree 0 nodes | The tasks that are "ready right now" |
| `len(order) < n` at the end | Some tasks never became ready → there is a cycle |
| DFS + reverse post-order | Another way: a node is added after everything it unlocks, then reverse |

## Problem: Course Schedule II (LeetCode #210)
There are `numCourses` courses, numbered `0` to `numCourses - 1`. `prerequisites[i] = [a, b]` means "to take course `a` you must first take course `b`". Return **any** order to finish all courses, or an empty list if it's impossible.

**Brute force**: keep scanning **all** courses. Each time, take any course whose prerequisites are all done. Repeat until a full scan takes nothing new. One scan costs O(V + E) (V = courses, E = prerequisite pairs), and in the worst case (a long chain listed backwards) each scan takes only one course, so we need V scans: **O(V × (V + E))**.

**Better**: **Kahn's algorithm**. Instead of re-checking every course again and again, we keep a counter per course and only look at a course when one of its prerequisites finishes. Every course and every arrow is handled once: **O(V + E)**.

```python
from collections import deque


def find_order_brute(num_courses, prerequisites):
    # Brute force: keep scanning ALL courses, take any course whose
    # prerequisites are all done. Repeat until nothing new can be taken.
    needs = [[] for _ in range(num_courses)]   # needs[c] = courses c depends on
    for course, pre in prerequisites:
        needs[course].append(pre)
    done = set()
    order = []
    progress = True
    while progress:                           # one full scan of every course each time
        progress = False
        for c in range(num_courses):
            if c not in done and all(p in done for p in needs[c]):
                done.add(c)
                order.append(c)
                progress = True
    # If some course was never taken, there is a cycle
    return order if len(order) == num_courses else []


def find_order(num_courses, prerequisites):
    # Better: Kahn's algorithm (BFS on in-degrees).
    graph = [[] for _ in range(num_courses)]  # graph[pre] = courses unlocked by pre
    indegree = [0] * num_courses              # how many prereqs each course still waits for
    for course, pre in prerequisites:
        graph[pre].append(course)
        indegree[course] += 1

    # Start with every course that needs nothing
    queue = deque(c for c in range(num_courses) if indegree[c] == 0)
    order = []
    while queue:
        c = queue.popleft()                   # take a course that is ready
        order.append(c)
        for nxt in graph[c]:                  # finishing c removes one prereq from nxt
            indegree[nxt] -= 1
            if indegree[nxt] == 0:            # nxt has nothing left to wait for
                queue.append(nxt)

    # If we couldn't take every course, the leftovers are stuck in a cycle
    return order if len(order) == num_courses else []


def find_order_dfs(num_courses, prerequisites):
    # Same answer with DFS (Day 18): a course goes into the list only
    # AFTER everything it unlocks is finished; then we reverse the list.
    graph = [[] for _ in range(num_courses)]
    for course, pre in prerequisites:
        graph[pre].append(course)
    state = [0] * num_courses                 # 0 = new, 1 = on current path, 2 = done
    post = []

    def dfs(c):
        if state[c] == 1:                     # came back to a node on our path = cycle
            return False
        if state[c] == 2:
            return True
        state[c] = 1
        for nxt in graph[c]:
            if not dfs(nxt):
                return False
        state[c] = 2
        post.append(c)                        # finished: all its "children" are done
        return True

    for c in range(num_courses):
        if not dfs(c):
            return []
    return post[::-1]


prereqs = [[1, 0], [2, 0], [3, 1], [3, 2]]
print(find_order(4, prereqs))                 # [0, 1, 2, 3]
print(find_order(2, [[1, 0], [0, 1]]))        # [] (cycle: 0 needs 1, 1 needs 0)
print(find_order(3, []))                      # [0, 1, 2]
print(find_order_brute(4, prereqs))           # [0, 1, 2, 3]
print(find_order_brute(2, [[1, 0], [0, 1]]))  # []
print(find_order_dfs(4, prereqs))             # [0, 2, 1, 3]
print(find_order_dfs(2, [[1, 0], [0, 1]]))    # []
```

## Dry run: `find_order(4, [[1, 0], [2, 0], [3, 1], [3, 2]])`
Arrows: `0 → 1`, `0 → 2`, `1 → 3`, `2 → 3`. Starting in-degrees: `[0, 1, 1, 2]`.

| Step | Take from queue | order | In-degree changes | Queue after |
|---|---|---|---|---|
| start | — | [] | — | [0] |
| 1 | 0 | [0] | 1: 1→0 ✅, 2: 1→0 ✅ | [1, 2] |
| 2 | 1 | [0, 1] | 3: 2→1 | [2] |
| 3 | 2 | [0, 1, 2] | 3: 1→0 ✅ | [3] |
| 4 | 3 | [0, 1, 2, 3] | (3 unlocks nothing) | [] |

We took all 4 courses, so the answer is **[0, 1, 2, 3]** ✅

For the cycle case `[[1, 0], [0, 1]]`, both courses start with in-degree 1. The queue starts **empty**, nothing is ever taken, `len(order) = 0 < 2`, so we return `[]`.

## Complexity
- Brute force (repeated full scans): Time O(V × (V + E)), Space O(V + E).
- Kahn's algorithm: Time **O(V + E)** (each course enters the queue once, each arrow lowers one counter once), Space **O(V + E)** for the graph, in-degrees and queue.
- DFS version: also Time **O(V + E)**, Space **O(V + E)** (plus recursion depth up to V).

## Key takeaway
Whenever a problem says "X must come before Y" (courses, build steps, recipe steps, task scheduling), think **topological sort**. Kahn's algorithm: count in-degrees, start from everything with in-degree 0, and every time you finish a task, lower its neighbours' counts and queue the ones that hit 0. If you can't process every node, there is a **cycle**, which is also how you answer "Course Schedule I: can I finish at all?" (LeetCode #207).

## My notes
<!-- Write 1–2 lines in your own words here -->
