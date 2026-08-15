[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Greedy — Basics](01-basics.md) · **Next ▶:** [Greedy — Guided Solutions](03-guided-solutions.md)

## 12. Greedy

A greedy algorithm makes an irrevocable, locally-best choice at every step and never reconsiders it. The hard part is never writing the loop — it's proving the locally-best choice can't ever be beaten by looking further ahead, which is why each sub-pattern below pairs a technique with the reasoning that justifies it.

---

### 12.1 Interval Scheduling

**Recognition clues**
- The problem gives a set of intervals/tasks and asks for the maximum number that can be selected without conflict (or the minimum number of removals to achieve that).
- "Activity selection" is the classical name for this exact problem shape.

**Intuition**
Sorting by **end time** and greedily keeping every interval that starts after the last kept interval's end is optimal because the earliest-ending choice always leaves the most room for whatever comes after it — no other choice at that step could ever leave *more* room, so it can never be worse.

**Generic algorithm**
1. Sort intervals by end time.
2. Keep the first interval; set `last_end` to its end.
3. For each subsequent interval, if its start is `>= last_end`, keep it and update `last_end`.
4. Otherwise, discard it (it conflicts with something already kept).

**Python template**
```python
def max_non_overlapping(intervals: list[list[int]]) -> int:
    intervals.sort(key=lambda i: i[1])
    count = 0
    last_end = float("-inf")

    for start, end in intervals:
        if start >= last_end:
            count += 1
            last_end = end

    return count
```

**Time complexity** `O(n log n)` for the sort.
**Space complexity** `O(1)` extra.

**Common mistakes**
- Sorting by start time instead of end time — this is the single most common greedy interval bug, and produces wrong answers on inputs where a long early-starting interval blocks several short ones.
- Trying to justify the greedy choice with an example instead of the general argument ("the earliest-ending choice is never worse") — a single working example doesn't prove correctness.

**Variations**
- Minimum removals to eliminate overlaps is the complement of "maximum non-overlapping intervals kept" — same algorithm, count what's discarded instead of kept.

**Related patterns**
- `11-intervals` §11.1 Sort + Merge, the closely related sibling pattern for combining rather than selecting intervals.
- [12.2 Exchange Argument](#122-exchange-argument)

---

### 12.2 Exchange Argument

**Recognition clues**
- The optimal ordering or selection isn't obviously "pick the biggest/smallest" — it requires comparing two adjacent choices directly.
- The problem involves scheduling, assignment, or ordering items to optimize a global total (like fuel consumption or waiting time).

**Intuition**
An exchange argument proves a greedy rule by showing that if you took any solution violating the rule, you could swap two adjacent elements to make it *at least as good*, without ever making it worse. Since any non-greedy solution can be improved (or matched) by such a swap, the greedy-ordered solution must be optimal.

**Generic algorithm**
1. Propose a comparison rule (e.g. "process item A before item B whenever some condition holds").
2. Justify the rule with an exchange argument: assume two adjacent items are out of this order, show swapping them never makes the total worse.
3. Sort (or select) according to that rule.
4. Process items in that order, simulating the outcome directly.

**Python template**
```python
def can_complete_circuit(gas: list[int], cost: list[int]) -> int:
    if sum(gas) < sum(cost):
        return -1   # not enough total fuel, no valid start exists anywhere

    total = 0
    start = 0
    for i in range(len(gas)):
        total += gas[i] - cost[i]
        if total < 0:
            start = i + 1     # this segment can't be part of any valid run; restart after it
            total = 0

    return start
```

**Time complexity** `O(n)` to `O(n log n)`, depending on whether sorting is required.
**Space complexity** `O(1)` to `O(n)`, depending on the problem.

**Common mistakes**
- Assuming a comparison rule is correct just because it "feels right," without working through why swapping two out-of-order adjacent elements can't help — this is the step most people skip, and it's exactly where greedy solutions go subtly wrong.
- Forgetting to check a global feasibility condition first (like `sum(gas) >= sum(cost)`) before running the local greedy simulation.

**Variations**
- Job/task scheduling with deadlines and penalties, where the exchange argument compares two adjacent jobs' contribution to the total penalty under both orderings.
- Two-pointer greedy assignment (matching two sorted lists optimally) is a close cousin of this idea.

**Related patterns**
- [12.1 Interval Scheduling](#121-interval-scheduling)
- [12.3 Kadane's Algorithm](#123-kadanes-algorithm)

---

### 12.3 Kadane's Algorithm

**Recognition clues**
- The problem asks for the maximum (or minimum) sum of a contiguous subarray.
- A brute-force check of every sub-array would be `O(n²)` or worse.

**Intuition**
At each position, a running subarray sum is either helped or hurt by continuing to include everything before it. If the running sum ever drops below zero, it can only ever drag down any future subarray sum that includes it — so the greedy choice is to "reset" and start a fresh subarray from the current element whenever that happens, since carrying a negative sum forward can never help.

**Generic algorithm**
1. Initialize `current = nums[0]` and `best = nums[0]`.
2. For each subsequent element: decide whether extending the current subarray (`current + num`) or starting fresh at this element (`num` alone) is better — take the greedier (larger) option.
3. Update `best` with the maximum seen so far.
4. Return `best` after the full scan.

**Python template**
```python
def max_subarray(nums: list[int]) -> int:
    current = best = nums[0]
    for num in nums[1:]:
        current = max(num, current + num)
        best = max(best, current)
    return best
```

**Time complexity** `O(n)`.
**Space complexity** `O(1)`.

**Common mistakes**
- Resetting `current` to `0` instead of `num` when starting fresh — the fresh start must include the current element itself, not skip it.
- Forgetting to update `best` on every iteration (only checking it at the end), which misses a maximum that occurred mid-scan before a later decline.

**Variations**
- Maximum product subarray requires tracking both a running max *and* min (since a negative number can flip a very negative running product into the new maximum).
- Circular array variants (where the subarray can wrap around the end) combine this with a total-sum trick: `max(kadane(nums), total - kadane_min(nums))`.

**Related patterns**
- [12.2 Exchange Argument](#122-exchange-argument)
- `15-1d-dynamic-programming`, since Kadane's is really a simplified DP recurrence in disguise.

---

### 12.4 Greedy Reachability

**Recognition clues**
- The problem asks whether some end goal is reachable at all, or the minimum number of steps to reach it, given a per-position "how far you can move from here" value.
- Simulating every possible sequence of choices would be exponential, but the *set* of reachable positions only ever grows as you scan left to right.

**Intuition**
You never need to know *which* sequence of choices reaches a given position — only the single fact "the farthest position reachable so far, using any combination of choices up to this point." That value is monotonically non-decreasing as the scan proceeds, so a single linear pass updating one running maximum is enough to answer both "is the end reachable" and, with one extra boundary counter, "in how many steps."

**Generic algorithm (reachability only)**
1. Track `farthest`, the farthest index reachable so far, starting at `0`.
2. Scan left to right; if the current index ever exceeds `farthest`, the goal is unreachable — stop.
3. Otherwise, update `farthest = max(farthest, i + jump[i])`.
4. If the scan completes, the goal is reachable.

**Generic algorithm (minimum steps variant)**
1. Track `current_end` (farthest reachable using the jumps counted so far) and `farthest` (farthest reachable with one more jump from anywhere seen so far), plus a `jumps` counter.
2. Scan left to right, updating `farthest` at every index.
3. Whenever the scan index reaches `current_end`, a new jump is forced: increment `jumps` and set `current_end = farthest`.

**Python template**
```python
def can_reach_end(jumps: list[int]) -> bool:
    farthest = 0
    for i, jump in enumerate(jumps):
        if i > farthest:
            return False
        farthest = max(farthest, i + jump)
    return True

def min_jumps_to_end(jumps: list[int]) -> int:
    count = 0
    current_end = farthest = 0
    for i in range(len(jumps) - 1):
        farthest = max(farthest, i + jumps[i])
        if i == current_end:
            count += 1
            current_end = farthest
    return count
```

**Time complexity** `O(n)` for both variants.
**Space complexity** `O(1)`.

**Common mistakes**
- Simulating actual jump sequences (recursion or backtracking) instead of recognizing that only the running maximum reachable index matters — this reintroduces exponential blowup the greedy approach avoids entirely.
- In the minimum-steps variant, incrementing `jumps` on every update to `farthest` instead of only when the scan index reaches `current_end`, which overcounts jumps.

**Variations**
- Minimum steps to reach the end (Jump Game II) layers a level-boundary counter on top of plain reachability (Jump Game) — see the second template above.
- "Reachability" generalizes beyond array indices to any problem where a monotonically-growing frontier value determines feasibility (e.g. video stitching, gas station-style circuits).

**Related patterns**
- [12.2 Exchange Argument](#122-exchange-argument)
- `13-graphs` §13.2 BFS, since the minimum-steps variant's `current_end`/`farthest` pair mirrors BFS's level-by-level frontier expansion.

---

### 12.5 Boundary Extension Partitioning

**Recognition clues**
- The problem asks to split a sequence into the maximum number of parts, where each part must satisfy some "everything related to what's inside must stay inside" constraint (e.g. every occurrence of a letter must fall in the same part).
- A part's true end isn't known until every element that constrains it has been seen.

**Intuition**
Precompute, for every element, the furthest point in the sequence its presence forces the current partition to extend to (e.g. a letter's last occurrence index). Scanning left to right, keep extending the current partition's end to the maximum of these forced extensions for everything seen so far in the partition; the partition can only close the moment the scan position actually *reaches* that running boundary — at that instant, nothing already seen can force the boundary any further out.

**Generic algorithm**
1. Precompute, for every element, the farthest index its inclusion in a partition would force (e.g. last-occurrence index for a character).
2. Scan left to right, extending the current partition's `end` to `max(end, forced_extension[element])` at every position.
3. When the scan index reaches `end`, the current partition is complete: record it and start a new one from the next index.

**Python template**
```python
def partition_labels(s: str) -> list[int]:
    last_occurrence = {char: i for i, char in enumerate(s)}

    result = []
    start = end = 0
    for i, char in enumerate(s):
        end = max(end, last_occurrence[char])
        if i == end:
            result.append(end - start + 1)
            start = i + 1

    return result
```

**Time complexity** `O(n)` (one pass to precompute, one pass to partition).
**Space complexity** `O(1)` for a bounded alphabet, `O(n)` in general.

**Common mistakes**
- Updating the partition's `end` to only the current element's own forced extension, instead of the *maximum* seen so far within the current partition — a partition can't close as long as anything already inside it still has unresolved reach.
- Checking for a close condition (`i == end`) before updating `end` on the current iteration, which can close a partition one step too early.

**Variations**
- The forced-extension value doesn't have to be a last-occurrence index — any "how far does including this element commit the partition to extending" function fits the same skeleton.

**Related patterns**
- `11-intervals` §11.1 Sort + Merge, a structurally similar "extend a running boundary until nothing more overlaps it" idea, applied to intervals instead of a scanned sequence.

---

<!-- nav:bottom -->
**◀ Previous:** [Greedy — Basics](01-basics.md) · **Next ▶:** [Greedy — Guided Solutions](03-guided-solutions.md)
