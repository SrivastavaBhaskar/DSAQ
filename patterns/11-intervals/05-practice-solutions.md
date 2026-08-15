[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Intervals — Practice](04-practice.md) · **Next ▶:** [Greedy — Basics](../12-greedy/01-basics.md)

## 11. Intervals

---

### Meeting Rooms (LC 252) — Easy

- **Pattern identification:** Sort + Merge (§11.1), reduced to its simplest possible check: no merging needed, just detecting whether *any* overlap exists at all.
- **Recognition clues:** "can a person attend every meeting" is exactly "does this set of intervals contain any overlap" — no need to actually merge or count anything, just answer yes/no.
- **Step-by-step reasoning:** sort by start time. Once sorted, any overlap must occur between adjacent intervals (the same guarantee Sort + Merge relies on), so a single pass checking whether each interval's start is before the *previous* interval's end is enough to catch every possible overlap.
- **Complexity:** Time `O(n log n)`, Space `O(1)` extra beyond the sort.
- python:
```python
def can_attend_meetings(intervals: list[list[int]]) -> bool:
    intervals.sort()
    for i in range(1, len(intervals)):
        if intervals[i][0] < intervals[i - 1][1]:
            return False
    return True
```
- Common mistakes: comparing every pair of intervals directly (`O(n²)`) instead of sorting first — without the sort, there's no guarantee that only adjacent pairs need checking.
- Alternative approaches: none simpler — this is the minimal version of Sort + Merge, useful mainly as a warm-up before Meeting Rooms II's harder "how many rooms" question.

---

### Insert Interval (LC 57) — Medium

- **Pattern identification:** Sort + Merge (§11.1), single-pass variant on already-sorted input.
- **Recognition clues:** the input is explicitly stated to already be sorted and non-overlapping, so no sort step is needed — only a careful single pass.
- **Step-by-step reasoning:** walk the intervals in three phases: append every interval ending before the new interval starts; merge every interval that overlaps the new interval (expanding its bounds); append the (now fully merged) new interval; then append everything remaining.
- **Complexity:** Time `O(n)`, Space `O(n)` for the result.
- python:
```python
def insert(intervals: list[list[int]], new_interval: list[int]) -> list[list[int]]:
    result = []
    i = 0
    n = len(intervals)

    while i < n and intervals[i][1] < new_interval[0]:
        result.append(intervals[i])
        i += 1

    while i < n and intervals[i][0] <= new_interval[1]:
        new_interval[0] = min(new_interval[0], intervals[i][0])
        new_interval[1] = max(new_interval[1], intervals[i][1])
        i += 1
    result.append(new_interval)

    while i < n:
        result.append(intervals[i])
        i += 1

    return result
```
- Common mistakes: using `<=` instead of `<` in the first phase's condition (or vice versa), which is an easy off-by-one that misclassifies a boundary-touching interval as non-overlapping.
- Alternative approaches: appending the new interval to the list and running the full Merge Intervals algorithm (sort + merge) is simpler to write but wastes the `O(n log n)` sort on data that's already sorted.

---

### Non-overlapping Intervals (LC 435) — Medium

- **Pattern identification:** Sort + Merge (§11.1) reframed as greedy interval scheduling (see `12-greedy` §12.1).
- **Recognition clues:** "minimum removals to eliminate overlaps" is the classic activity-selection greedy problem, solved by sorting on end time.
- **Step-by-step reasoning:** sort intervals by end time. Greedily keep an interval if it starts on or after the end of the last kept interval; otherwise it must be removed (increment a removal counter). Keeping the earliest-ending option at each step is provably optimal because it leaves maximum room for subsequent intervals.
- **Complexity:** Time `O(n log n)`, Space `O(1)` extra beyond the sort.
- python:
```python
def erase_overlap_intervals(intervals: list[list[int]]) -> int:
    intervals.sort(key=lambda i: i[1])
    removals = 0
    last_end = float("-inf")

    for start, end in intervals:
        if start >= last_end:
            last_end = end       # keep this interval
        else:
            removals += 1        # must remove this one, keep the earlier-ending one

    return removals
```
- Common mistakes: sorting by start time instead of end time, which does not produce the optimal greedy result for this specific objective.
- Alternative approaches: this can also be framed as "find the maximum number of non-overlapping intervals" (the complement of removals) — same sort, same loop, just counting kept intervals instead of removed ones.

---

### Minimum Number of Arrows to Burst Balloons (LC 452) — Medium

- **Pattern identification:** Sort + Merge (§11.1) reframed as greedy interval scheduling — structurally the same shape as Non-overlapping Intervals, sorted by end coordinate.
- **Recognition clues:** "minimum arrows to burst all overlapping balloons" is "minimum number of points needed such that every interval contains at least one point" — a classic greedy point-covering problem, solved the same way as counting non-overlapping groups.
- **Step-by-step reasoning:** sort balloons by end coordinate. Greedily shoot an arrow at the end of the first (earliest-ending) balloon; that single arrow also bursts every other balloon whose start is `<=` that arrow's position, since they all overlap it. Once a balloon's start exceeds the current arrow's position, it needs a new arrow — update the arrow position to *that* balloon's end and continue.
- **Complexity:** Time `O(n log n)`, Space `O(1)` extra beyond the sort.
- python:
```python
def find_min_arrow_shots(points: list[list[int]]) -> int:
    points.sort(key=lambda p: p[1])
    arrows = 1
    last_end = points[0][1]

    for start, end in points[1:]:
        if start > last_end:            # this balloon isn't hit by the current arrow
            arrows += 1
            last_end = end

    return arrows
```
- Common mistakes: sorting by start coordinate instead of end coordinate, which doesn't guarantee the greedy choice is optimal (the same mistake as sorting Non-overlapping Intervals by start); using `>=` instead of `>` in the "needs a new arrow" check — a balloon whose start exactly equals the current arrow's position is still burst by that arrow, since the interval is closed.
- Alternative approaches: none structurally different — this is the exact same greedy shape as Non-overlapping Intervals (§11.1's variation), just counting "groups needing an arrow" instead of "intervals to remove."

---

### Meeting Rooms II (LC 253) — Medium

- **Pattern identification:** Sweep Line (§11.2).
- **Recognition clues:** "minimum rooms for possibly-overlapping meetings" is exactly "maximum number of intervals active at the same instant."
- **Step-by-step reasoning:** split each meeting into a `+1` start event and a `-1` end event, sort all events by time (ends before starts on ties, so a room can be reused instantly when one meeting ends and another begins), and sweep through maintaining a running count — its peak value is the answer.
- **Complexity:** Time `O(n log n)`, Space `O(n)`.
- python:
```python
def min_meeting_rooms(intervals: list[list[int]]) -> int:
    events = []
    for start, end in intervals:
        events.append((start, 1))
        events.append((end, -1))

    events.sort(key=lambda e: (e[0], e[1]))

    rooms = max_rooms = 0
    for _, delta in events:
        rooms += delta
        max_rooms = max(max_rooms, rooms)

    return max_rooms
```
- Common mistakes: sorting events by time only, without the secondary sort key that puts end events (`-1`) before start events (`1`) on ties, which overcounts rooms for back-to-back meetings.
- Alternative approaches: a min-heap of currently-occupied rooms' end times — push each meeting's end time; before pushing a new meeting, pop (reuse) the heap's smallest end time if it's `<=` the new meeting's start. The heap's final size is the answer.

---

### Interval List Intersections (LC 986) — Medium

- **Pattern identification:** Two-Pointer Interval Intersection (§11.3).
- **Recognition clues:** two *separate* interval lists, each already sorted and disjoint within itself, asking for their overlapping regions — the signature setup for walking both with two pointers instead of merging and re-sorting.
- **Step-by-step reasoning:** at each step, compute the overlap of the two currently-pointed-to intervals (`max` of starts, `min` of ends); record it if the overlap is non-empty (`start <= end`). Then advance whichever interval ends first — it's now been fully compared against everything relevant in the other list, since anything remaining there starts even later.
- **Complexity:** Time `O(n + m)`, Space `O(n + m)` for the result (excluding output, `O(1)` extra).
- python:
```python
def interval_intersection(first_list: list[list[int]], second_list: list[list[int]]) -> list[list[int]]:
    result = []
    i = j = 0
    while i < len(first_list) and j < len(second_list):
        start = max(first_list[i][0], second_list[j][0])
        end = min(first_list[i][1], second_list[j][1])
        if start <= end:
            result.append([start, end])

        if first_list[i][1] < second_list[j][1]:
            i += 1
        else:
            j += 1

    return result
```
- Common mistakes: advancing both pointers on every iteration regardless of which interval ends first, which can silently skip a valid intersection between the un-advanced interval and the other list's *next* entry; using `<` instead of `<=` for the overlap check, which misses zero-width intersections where two intervals only touch at a single point.
- Alternative approaches: flattening both lists into one, tagging each interval with its source list, sorting everything together, and sweeping — correct, but pays an unnecessary `O((n+m) log(n+m))` sort when both inputs are already individually sorted.

---

### Car Pooling (LC 1094) — Medium

- **Pattern identification:** Sweep Line (§11.2), with variable-magnitude events (passenger counts) instead of fixed `±1` deltas.
- **Recognition clues:** "can the car complete all trips without exceeding capacity" is "does a running total (passengers, not just a count of overlaps) ever exceed a threshold" — the same sweep-line shape as Meeting Rooms II, generalized from counting overlaps to summing a quantity.
- **Step-by-step reasoning:** for each trip, add a `+num_passengers` event at its start and a `-num_passengers` event at its end. Sort all events by location; a location tie between a drop-off and a pick-up naturally resolves correctly, since a negative delta sorts before a positive one at the same coordinate — passengers get dropped off before new ones board at the same point, freeing capacity for reuse. Sweep through, accumulating passengers; if the running total ever exceeds capacity, the trips can't all be completed.
- **Complexity:** Time `O(n log n)`, Space `O(n)` for the events.
- python:
```python
def car_pooling(trips: list[list[int]], capacity: int) -> bool:
    events = []
    for num_passengers, start, end in trips:
        events.append((start, num_passengers))
        events.append((end, -num_passengers))
    events.sort()

    passengers = 0
    for _, delta in events:
        passengers += delta
        if passengers > capacity:
            return False

    return True
```
- Common mistakes: manually adding an explicit tie-breaker that puts pick-ups before drop-offs at the same location — Python's default tuple sort already puts a negative delta (a drop-off) before a positive one (a pick-up) at an equal location, and reversing that order would incorrectly report over-capacity for a car that's actually fine, since it would count passengers boarding before the seats vacated by others at the same stop are freed.
- Alternative approaches: a difference-array/prefix-sum over the bounded location range (`0` to `1000` per the problem's constraints) avoids sorting entirely and runs in `O(n + max_location)`, a valid alternative when the coordinate range is known to be small.

---

### Employee Free Time (LC 759) — Hard

- **Pattern identification:** Sort + Merge (§11.1), applied across *multiple* people's schedules simultaneously, then reading the answer from the *gaps* between merged intervals instead of the merged intervals themselves.
- **Recognition clues:** "common free time across all employees" means flattening every employee's individual schedule into one pool of intervals, merging exactly like Merge Intervals, and then the free time is whatever's *between* the merged busy blocks.
- **Step-by-step reasoning:** flatten every employee's intervals into a single list and sort by start time. Sweep through, tracking the end of the current merged busy block; whenever the next interval's start is *after* that end, the gap between them is a stretch where no one is busy — record it. Otherwise extend the current merged block's end (exactly Merge Intervals' logic) and continue.
- **Complexity:** Time `O(n log n)` where `n` is the total number of intervals across all employees, Space `O(n)`.
- python:
```python
def employee_free_time(schedule: list[list[list[int]]]) -> list[list[int]]:
    intervals = sorted(interval for employee in schedule for interval in employee)
    result = []
    current_end = intervals[0][1]

    for start, end in intervals[1:]:
        if start > current_end:
            result.append([current_end, start])     # nobody is busy in this gap
        current_end = max(current_end, end)

    return result
```
- Common mistakes: merging within each employee's own schedule but forgetting to merge *across* employees, which can report a "free" gap that's actually covered by a different employee's overlapping meeting; not updating `current_end` with `max` (using the new interval's end directly), which mishandles a later interval fully contained within the current merged block.
- Alternative approaches: a sweep-line event count (§11.2), tracking how many employees are busy at once and recording stretches where that count hits zero, is an equally valid alternative to the sort-and-merge-then-find-gaps approach shown here.

---

### Minimum Interval to Include Each Query (LC 1851) — Hard

- **Pattern identification:** Sweep Line (§11.2) combined with a min-heap (`09-heap-priority-queue` §9.1), processing both intervals and queries in sorted order together.
- **Recognition clues:** "for each query point, the smallest interval containing it" among many intervals, with many queries, needs more than a per-query linear scan — an `O(n log n)` sweep with a heap is the expected approach.
- **Step-by-step reasoning:** sort both intervals (by start) and queries (by value), and sweep through queries in increasing order. For each query, first push onto a min-heap (keyed by interval size) every interval whose start is `<=` the query — these are now "available." Then pop from the heap any interval whose end is `<` the query (expired, no longer valid for this or any later query, since queries are processed in increasing order). The heap's top (smallest valid interval) is the answer for this query.
- **Complexity:** Time `O((n + q) log n)` where `n` is the number of intervals and `q` is the number of queries, Space `O(n + q)`.
- python:
```python
import heapq

def min_interval(intervals: list[list[int]], queries: list[int]) -> list[int]:
    intervals.sort()
    sorted_queries = sorted(range(len(queries)), key=lambda i: queries[i])

    heap = []       # (size, end)
    result = [-1] * len(queries)
    i = 0

    for q_idx in sorted_queries:
        q = queries[q_idx]

        while i < len(intervals) and intervals[i][0] <= q:
            start, end = intervals[i]
            heapq.heappush(heap, (end - start + 1, end))
            i += 1

        while heap and heap[0][1] < q:
            heapq.heappop(heap)       # expired, can never satisfy this or later queries

        if heap:
            result[q_idx] = heap[0][0]

    return result
```
- Common mistakes: processing queries in their original order instead of sorted order, which breaks the "expired intervals can be safely discarded forever" assumption the heap-expiry step relies on; forgetting to map sorted query results back to their original indices.
- Alternative approaches: an offline approach using a sorted structure (like a Fenwick tree or sorted list) over interval sizes is possible but strictly more complex than the sweep + heap approach for no asymptotic benefit here.

---

<!-- nav:bottom -->
**◀ Previous:** [Intervals — Practice](04-practice.md) · **Next ▶:** [Greedy — Basics](../12-greedy/01-basics.md)
