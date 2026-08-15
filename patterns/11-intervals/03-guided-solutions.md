[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Intervals — Pattern](02-pattern.md) · **Next ▶:** [Intervals — Practice](04-practice.md)

## 11. Intervals

Each entry below ends with a short **Sketch** — enough code to see the shape of the idea, not a full annotated walkthrough (that's what `05-practice-solutions.md` is for).

---

### Insert Interval (LC 57)

- **Why this problem matters:** it's a variation on Sort + Merge that skips the sorting step entirely, because the input is already sorted — a good test of whether you understand *why* the merge pass works, not just how to call `sort()`.
- **Which new idea it introduces:** processing three distinct phases in one linear pass — intervals entirely before the new one (copy as-is), intervals overlapping the new one (merge into it), and intervals entirely after (copy as-is).
- **What to focus on while reading the solution:** the merge phase keeps expanding the new interval's boundaries (`min` of starts, `max` of ends) as long as the next interval overlaps — this is the same merge logic as Merge Intervals, just applied to one growing interval instead of the last item in a result list.
- **Key takeaway:** when input is already sorted, don't reach for `sort()` reflexively — recognize you can do the equivalent work in a single pass with explicit phase logic instead.
- **Common mistakes:** forgetting to append the merged interval to the result *after* the merge loop finishes (it's easy to only append during the "before" and "after" phases and forget the interval being actively merged).
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def insert(intervals: list[list[int]], new_interval: list[int]) -> list[list[int]]:
    result = []
    i, n = 0, len(intervals)

    while i < n and intervals[i][1] < new_interval[0]:      # entirely before
        result.append(intervals[i])
        i += 1

    while i < n and intervals[i][0] <= new_interval[1]:     # overlaps: absorb it
        new_interval[0] = min(new_interval[0], intervals[i][0])
        new_interval[1] = max(new_interval[1], intervals[i][1])
        i += 1
    result.append(new_interval)

    result.extend(intervals[i:])                            # entirely after
    return result
```

---

### Merge Intervals (LC 56)

- **Why this problem matters:** it's the direct template for the entire Sort + Merge sub-pattern.
- **Which new idea it introduces:** the "compare only to the last result entry" trick, which is what makes a single linear pass (after sorting) sufficient.
- **What to focus on while reading the solution:** convince yourself why comparing only to the *last* merged interval (not all previous ones) is sufficient — this relies entirely on the sort having already happened.
- **Key takeaway:** sorting isn't just a preprocessing convenience here — it's what mathematically guarantees the simpler, adjacent-only comparison is correct.
- **Common mistakes:** comparing the current interval to the previous *original* interval instead of the current *merged* result's last entry, which misses multi-way merges (three or more intervals all overlapping in a chain).
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def merge(intervals: list[list[int]]) -> list[list[int]]:
    intervals.sort(key=lambda i: i[0])
    result = [intervals[0]]

    for start, end in intervals[1:]:
        if start <= result[-1][1]:              # overlaps the last merged interval
            result[-1][1] = max(result[-1][1], end)
        else:
            result.append([start, end])

    return result
```

---

### Non-overlapping Intervals (LC 435)

- **Why this problem matters:** it reframes an interval problem as a greedy scheduling question — "keep as many non-overlapping intervals as possible" — and previews the connection to `12-greedy`.
- **Which new idea it introduces:** sorting by **end time**, not start time, and greedily keeping every interval that starts on or after the last kept interval's end.
- **What to focus on while reading the solution:** think through *why* sorting by end time (not start time) is the right greedy choice — keeping the earliest-ending interval at each step leaves the most room for future intervals to also not overlap.
- **Key takeaway:** "minimize removals to eliminate overlaps" and "maximize intervals merged" are different questions needing different sort keys — always ask what you're optimizing for before choosing start-time vs. end-time sort.
- **Common mistakes:** sorting by start time out of habit (carried over from Merge Intervals), which doesn't produce the optimal greedy answer for this specific question.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def erase_overlap_intervals(intervals: list[list[int]]) -> int:
    intervals.sort(key=lambda i: i[1])
    removals = 0
    last_end = float("-inf")

    for start, end in intervals:
        if start >= last_end:
            last_end = end       # keep this interval
        else:
            removals += 1        # must remove this one

    return removals
```

---

### Meeting Rooms II (LC 253)

- **Why this problem matters:** it's the canonical sweep-line problem, and shows the "split into +1/-1 events" technique in its purest form.
- **Which new idea it introduces:** decomposing each interval into two independent timeline events, rather than reasoning about intervals as indivisible units.
- **What to focus on while reading the solution:** compare the event-sweep implementation against the min-heap-of-end-times alternative — both are `O(n log n)` and correct, but they model the problem differently (one as a running counter over time, one as "is a room currently free").
- **Key takeaway:** "maximum simultaneous overlap" problems are a different shape from "merge/remove overlaps" problems — recognize when a sweep-line (or heap) is the right tool instead of the Sort + Merge template.
- **Common mistakes:** getting the tie-breaking order wrong (processing a start event before an end event at the same timestamp), which overcounts rooms needed for back-to-back, non-overlapping meetings.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def min_meeting_rooms(intervals: list[list[int]]) -> int:
    events = []
    for start, end in intervals:
        events.append((start, 1))
        events.append((end, -1))

    events.sort(key=lambda e: (e[0], e[1]))   # ends (-1) before starts (+1) at the same time

    rooms = max_rooms = 0
    for _, delta in events:
        rooms += delta
        max_rooms = max(max_rooms, rooms)

    return max_rooms
```

---

### Interval List Intersections (LC 986)

- **Why this problem matters:** it's the template for the two-pointer sub-pattern (§11.3), and the first problem in this topic where the input is *two* separate interval lists instead of one.
- **Which new idea it introduces:** advancing only the pointer whose current interval ends first, rather than always advancing both — the same "advance whichever side is behind" idea from merging two sorted arrays, but comparing interval end times instead of raw values.
- **What to focus on while reading the solution:** notice that recording an intersection and advancing a pointer are two separate, independent decisions made every iteration — an overlap can exist *and* one side can still need to advance in the same step.
- **Key takeaway:** two individually-sorted lists never need to be merged into one and re-sorted — walking them together with two pointers is enough, and is asymptotically better (`O(n + m)` vs. `O((n + m) log(n + m))`).
- **Common mistakes:** advancing both pointers on every iteration regardless of which interval ends first, which can skip a valid intersection between an interval and the *next* entry in the other list.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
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

---

<!-- nav:bottom -->
**◀ Previous:** [Intervals — Pattern](02-pattern.md) · **Next ▶:** [Intervals — Practice](04-practice.md)
