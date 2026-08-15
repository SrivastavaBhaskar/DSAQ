[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Intervals — Basics](01-basics.md) · **Next ▶:** [Intervals — Guided Solutions](03-guided-solutions.md)

## 11. Intervals

Almost every interval problem starts the same way — sort by start (or occasionally end) time — because sorting converts a scattered, order-independent comparison problem into one where only *adjacent* intervals ever need to be compared.

---

### 11.1 Sort + Merge

**Recognition clues**
- The problem asks to merge overlapping intervals, insert a new interval, or count/remove overlaps.
- The input intervals are given in no particular order.

**Intuition**
Once intervals are sorted by start time, any two intervals that could possibly overlap must be adjacent in that sorted order (an interval can't "skip over" another to overlap with a non-neighbor without also overlapping its neighbor). This means a single linear scan, comparing each interval only to the last one kept, is enough to merge everything correctly.

**Generic algorithm**
1. Sort intervals by start time.
2. Initialize the result with the first interval.
3. For each subsequent interval, compare it to the *last* interval in the result.
4. If they overlap, merge them by updating the last result interval's end to the max of the two ends.
5. If they don't overlap, append the current interval as a new entry.

**Python template**
```python
def merge_intervals(intervals: list[list[int]]) -> list[list[int]]:
    intervals.sort(key=lambda i: i[0])
    result = [intervals[0]]

    for start, end in intervals[1:]:
        last_end = result[-1][1]
        if start <= last_end:                      # overlaps with the last merged interval
            result[-1][1] = max(last_end, end)
        else:
            result.append([start, end])

    return result
```

**Time complexity** `O(n log n)` for the sort; the merge pass itself is `O(n)`.
**Space complexity** `O(n)` for the result (or `O(log n)` to `O(n)` extra for the sort, depending on implementation).

**Common mistakes**
- Forgetting to sort first — the linear-scan merge only works because sorting guarantees overlapping intervals are adjacent.
- Comparing the current interval to the *original* previous interval instead of the (possibly already-merged, updated) last interval in the result.

**Variations**
- Insert Interval: instead of sorting from scratch, walk the already-sorted list once, adding intervals that end before the new one starts, merging all overlapping ones, then adding the rest.
- Counting removals needed to eliminate all overlaps (Non-overlapping Intervals) is often easier solved by sorting by *end* time and greedily keeping the earliest-ending non-overlapping intervals (see `12-greedy` §12.1).

**Related patterns**
- [11.2 Sweep Line](#112-sweep-line)
- `12-greedy` §12.1 Interval Scheduling, a greedy technique closely related to this one.

---

### 11.2 Sweep Line

**Recognition clues**
- The problem asks "what's the maximum number of intervals active at the same time?" (like meeting rooms needed simultaneously).
- You need to know, at every point along a timeline, how many intervals currently cover that point.

**Intuition**
Instead of comparing intervals to each other directly, break each interval into two separate events — a `+1` at its start and a `-1` at its end — then sort all events by time and sweep through them in order, maintaining a running count. The running count at any moment tells you exactly how many intervals are active right then, and its maximum over the whole sweep is the answer to "how many overlap at once."

**Generic algorithm**
1. Create an event list: for each interval `[start, end]`, add `(start, +1)` and `(end, -1)`.
2. Sort events by time; if a start and end happen at the same time, process the end first (a meeting ending exactly when another begins doesn't count as overlapping) unless the problem specifies otherwise.
3. Sweep through the sorted events, maintaining a running counter (`+1` on start events, `-1` on end events).
4. Track the maximum value the counter reaches — that's the maximum number of simultaneously active intervals.

**Python template**
```python
def min_meeting_rooms(intervals: list[list[int]]) -> int:
    events = []
    for start, end in intervals:
        events.append((start, 1))
        events.append((end, -1))

    events.sort(key=lambda e: (e[0], e[1]))   # ends (-1) before starts (+1) at same time

    rooms = 0
    max_rooms = 0
    for _, delta in events:
        rooms += delta
        max_rooms = max(max_rooms, rooms)

    return max_rooms
```

**Time complexity** `O(n log n)` for sorting the `2n` events.
**Space complexity** `O(n)` for the event list.

**Common mistakes**
- Getting the tie-breaking order wrong when a start and end coincide — usually you want to process the end event first, freeing up a "room" before immediately reusing it, but always check the problem's exact overlap definition.
- Using a heap of end times (also a valid, commonly taught approach for meeting rooms) but forgetting to check whether the earliest-ending meeting has actually finished before reusing its room.

**Variations**
- A min-heap of currently active end times is a common alternative implementation: push each new interval's end time, and if the earliest end time is `<=` the new interval's start, pop it (room reused) before pushing.
- Sweep-line generalizes beyond intervals to any "range of coverage" problem, including 2D skyline problems.

**Related patterns**
- [11.1 Sort + Merge](#111-sort--merge)
- `09-heap-priority-queue` §9.3 Merge K Sorted, since the heap-based alternative for this pattern uses the same "always process the smallest available" idea.

---

### 11.3 Two-Pointer Interval Intersection

**Recognition clues**
- You're given *two separate* lists of intervals (not one combined list), each already sorted and non-overlapping within itself.
- The problem asks for the overlapping regions between the two lists (their intersections), not a merge of everything into one list.

**Intuition**
Since both lists are already individually sorted, the same "advance whichever side is behind" idea from merging two sorted arrays applies — but here, "behind" means "ends earlier." At each step, the two intervals currently pointed to either overlap (record the overlap) or they don't; either way, whichever of the two ends first can never overlap anything remaining in the *other* list, so its pointer is the one that must advance.

**Generic algorithm**
1. Two pointers, `i` into the first list and `j` into the second, both starting at 0.
2. Compute the overlap of `a[i]` and `b[j]`: `start = max(a[i][0], b[j][0])`, `end = min(a[i][1], b[j][1])`.
3. If `start <= end`, it's a valid intersection — record `[start, end]`.
4. Advance whichever interval ends first (`i += 1` if `a[i][1] < b[j][1]`, else `j += 1`); it's now fully accounted for.
5. Repeat until either list is exhausted.

**Python template**
```python
def interval_intersection(a: list[list[int]], b: list[list[int]]) -> list[list[int]]:
    result = []
    i = j = 0
    while i < len(a) and j < len(b):
        start = max(a[i][0], b[j][0])
        end = min(a[i][1], b[j][1])
        if start <= end:
            result.append([start, end])

        if a[i][1] < b[j][1]:
            i += 1
        else:
            j += 1

    return result
```

**Time complexity** `O(n + m)` where `n` and `m` are the two lists' lengths — each pointer only ever moves forward.
**Space complexity** `O(n + m)` for the result in the worst case (excluding the output, `O(1)` extra).

**Common mistakes**
- Advancing *both* pointers together instead of only the one whose interval ends first — this can skip a valid intersection that the un-advanced interval still has with the other list's next entry.
- Using `<` instead of `<=` when checking `start <= end` — two intervals that only touch at a single point (e.g. `[1, 3]` and `[3, 5]`) still count as a valid (zero-width) intersection under the usual closed-interval convention.

**Variations**
- Generalizing to more than two lists is possible but rare in practice — usually solved by repeatedly intersecting pairwise, or falling back to a sweep-line/heap approach (§11.2, §11.4) instead.

**Related patterns**
- [11.1 Sort + Merge](#111-sort--merge), the single-list version of this same "sorted intervals only need adjacent comparisons" idea.
- `02-two-pointers` §2.1, the general "advance whichever side is behind" technique this pattern specializes.

---

### 11.4 Offline Queries with a Heap

**Recognition clues**
- There are many intervals *and* many queries against them (e.g. "for each query point, find the smallest interval containing it"), and answering each query independently with a linear scan would be too slow.
- The queries don't need to be answered in their original order — you're free to process them in whatever order is convenient, then map results back at the end.

**Intuition**
Sort both the intervals and the queries once. Sweeping through queries in increasing order, an interval only ever needs to be considered starting from the first query it could possibly answer (once its start is reached) and can be discarded forever once a query passes its end (since later queries, being larger, can never fall inside it either). A min-heap of "currently valid" intervals — ordered by whatever makes an interval "best" for the query (e.g. smallest size) — keeps the best currently-valid answer available in `O(log n)`.

**Generic algorithm**
1. Sort intervals by start time. Sort queries by value, remembering each query's original index.
2. Sweep through queries in increasing order. Before answering each one, push every interval whose start is now `<=` the query onto a min-heap, keyed by the "best" criterion.
3. Pop from the heap any interval that has already expired (its end is `<` the current query) — sorted order guarantees it can never help any query from here on.
4. The heap's top, if any remain, is the answer for this query; record it at the query's *original* index.

**Python template**
```python
import heapq

def min_interval(intervals: list[list[int]], queries: list[int]) -> list[int]:
    intervals.sort()
    sorted_queries = sorted(range(len(queries)), key=lambda i: queries[i])

    heap = []       # (criterion, end) — criterion here is interval size
    result = [-1] * len(queries)
    i = 0

    for q_idx in sorted_queries:
        q = queries[q_idx]

        while i < len(intervals) and intervals[i][0] <= q:
            start, end = intervals[i]
            heapq.heappush(heap, (end - start + 1, end))
            i += 1

        while heap and heap[0][1] < q:
            heapq.heappop(heap)      # expired: can't satisfy this or any later query

        if heap:
            result[q_idx] = heap[0][0]

    return result
```

**Time complexity** `O((n + q) log n)` where `n` is the number of intervals and `q` the number of queries.
**Space complexity** `O(n + q)`.

**Common mistakes**
- Processing queries in their original order instead of sorted order — the "an expired interval can be discarded forever" reasoning only holds because queries are non-decreasing as the sweep progresses.
- Forgetting to map each answer back to its query's *original* index after sorting the queries for processing.

**Variations**
- The "best" criterion doesn't have to be size — any property that can be compared via a heap key (max value, earliest end, etc.) fits the same skeleton.
- Without the "offline" freedom to reorder queries (e.g. queries must be answered as they stream in), a different structure (like a balanced BST or segment tree) is typically needed instead.

**Related patterns**
- [11.2 Sweep Line](#112-sweep-line), which this pattern extends with a heap instead of a simple running counter.
- `09-heap-priority-queue` §9.1 Top-K Elements, the general "min-heap of currently-relevant candidates" technique this pattern applies to intervals specifically.

---

<!-- nav:bottom -->
**◀ Previous:** [Intervals — Basics](01-basics.md) · **Next ▶:** [Intervals — Guided Solutions](03-guided-solutions.md)
