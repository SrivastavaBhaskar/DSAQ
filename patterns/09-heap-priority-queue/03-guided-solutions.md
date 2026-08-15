[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Heap / Priority Queue — Pattern](02-pattern.md) · **Next ▶:** [Heap / Priority Queue — Practice](04-practice.md)

## 9. Heap / Priority Queue

Each entry below ends with a short **Sketch** — enough code to see the shape of the idea, not a full annotated walkthrough (that's what `05-practice-solutions.md` is for).

---

### Kth Largest Element in a Stream (LC 703)

- **Why this problem matters:** it's the introductory top-K problem, and specifically highlights the "streaming" angle — new elements keep arriving after the structure is built.
- **Which new idea it introduces:** maintaining a persistent min-heap of size K *across multiple calls*, rather than computing top-K once on a fixed array.
- **What to focus on while reading the solution:** notice the heap is built once in the constructor and then incrementally maintained — each new `add` call is `O(log k)`, not a full recomputation.
- **Key takeaway:** "streaming" top-K problems are solved with a persistent heap object whose state carries between calls, not a fresh computation each time.
- **Common mistakes:** re-sorting the whole collection on every `add` call instead of maintaining a size-K heap incrementally.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
import heapq

class KthLargest:
    def __init__(self, k: int, nums: list[int]):
        self.k = k
        self.heap = nums
        heapq.heapify(self.heap)
        while len(self.heap) > k:      # trim down to the K largest seen so far
            heapq.heappop(self.heap)

    def add(self, val: int) -> int:
        heapq.heappush(self.heap, val)
        if len(self.heap) > self.k:
            heapq.heappop(self.heap)
        return self.heap[0]            # smallest of the K largest = the K-th largest
```

---

### Last Stone Weight (LC 1046)

- **Why this problem matters:** it's a simple simulation problem that becomes trivial once you recognize "repeatedly take the two largest" as a max-heap use case.
- **Which new idea it introduces:** using a heap not just to find extremes, but to drive a simulation loop where each step depends on repeatedly extracting the current largest values.
- **What to focus on while reading the solution:** notice the negation trick from `01-basics.md` is essential here, since this needs a max-heap, and Python only provides `heapq` as a min-heap.
- **Key takeaway:** whenever a simulation repeatedly needs "the current largest/smallest, and this changes the collection," that's a heap, not a sort-once-and-index approach.
- **Common mistakes:** forgetting to push the difference back onto the heap when it's non-zero, which is the actual "smashing" step of the simulation.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
import heapq

def last_stone_weight(stones: list[int]) -> int:
    heap = [-s for s in stones]        # negate everything up front for a max-heap
    heapq.heapify(heap)

    while len(heap) > 1:
        y = -heapq.heappop(heap)       # the two heaviest stones
        x = -heapq.heappop(heap)
        if y != x:
            heapq.heappush(heap, -(y - x))   # push the leftover weight back in

    return -heap[0] if heap else 0
```

---

### K Closest Points to Origin (LC 973)

- **Why this problem matters:** it shows top-K generalized to a custom priority (Euclidean distance) instead of the raw value.
- **Which new idea it introduces:** pushing `(computed_priority, original_item)` tuples onto the heap, so the heap orders by a *derived* key rather than the item itself.
- **What to focus on while reading the solution:** notice you don't need the actual square-rooted distance — comparing squared distances gives the same ordering and avoids unnecessary `sqrt` calls.
- **Key takeaway:** a heap's ordering is driven entirely by what you push onto it — computing the right sort key up front is often the actual problem-solving step, with the heap mechanics being routine afterward.
- **Common mistakes:** using a max-heap of size K when the problem's constraints make a full sort (`O(n log n)`) perfectly acceptable too — know both approaches and their trade-offs rather than reflexively reaching for a heap every time.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
import heapq

def k_closest(points: list[list[int]], k: int) -> list[list[int]]:
    heap = []
    for x, y in points:
        heapq.heappush(heap, (-(x * x + y * y), x, y))   # negate: min-heap acts as a max-heap
        if len(heap) > k:
            heapq.heappop(heap)                            # evict the current farthest point
    return [[x, y] for _, x, y in heap]
```

---

### Top K Frequent Elements (LC 347)

- **Why this problem matters:** it's the direct proof that "top-K" applies just as well to derived counts as it does to raw values — the exact "Top K frequent" variation called out in `02-pattern.md`.
- **Which new idea it introduces:** chaining two techniques in sequence — a frequency map (`01-arrays-and-hashing` §1.4) to reduce the problem to a much smaller set of `(value, count)` pairs, then the same size-K min-heap technique from Kth Largest / K Closest applied to those counts.
- **What to focus on while reading the solution:** notice the heap is bounded by the number of *distinct* values, not the length of the input — for an array with many duplicates, this can be far smaller than `n`.
- **Key takeaway:** "top K by some property" almost always decomposes into "compute the property for every item, then run the standard size-K heap loop" — the heap step itself rarely changes.
- **Common mistakes:** pushing raw array elements (with duplicates) onto the heap directly, instead of first collapsing to one entry per distinct value via a frequency map — this wastes both time and space re-processing the same value repeatedly.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
import heapq
from collections import Counter

def top_k_frequent(nums: list[int], k: int) -> list[int]:
    counts = Counter(nums)
    heap = []
    for num, freq in counts.items():
        heapq.heappush(heap, (freq, num))
        if len(heap) > k:
            heapq.heappop(heap)         # evict the currently-least-frequent kept value
    return [num for freq, num in heap]
```

---

### Task Scheduler (LC 621)

- **Why this problem matters:** it combines frequency counting with a max-heap to greedily schedule the most frequent remaining task first, respecting a cooldown constraint.
- **Which new idea it introduces:** using a heap alongside a queue that tracks "tasks currently cooling down and when they become available again" — two data structures working together, not just one heap in isolation.
- **What to focus on while reading the solution:** notice the greedy insight: always scheduling the currently most frequent available task minimizes idle time, because it spreads out the tasks that are hardest to schedule (most frequent) as early and evenly as possible.
- **Key takeaway:** heaps pair naturally with greedy algorithms — "always process the best/worst currently available option" is exactly what a heap is built to answer efficiently.
- **Common mistakes:** trying to solve this with pure math (a formula based on the most frequent task's count) without also handling the case where many different tasks share the maximum frequency, which the formula-only approach can get wrong.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
import heapq
from collections import Counter, deque

def least_interval(tasks: list[str], n: int) -> int:
    heap = [-c for c in Counter(tasks).values()]
    heapq.heapify(heap)

    time = 0
    cooldown = deque()          # (ready_time, remaining_count) for tasks currently cooling down
    while heap or cooldown:
        time += 1
        if heap:
            count = heapq.heappop(heap) + 1     # one instance completed (count was negative)
            if count < 0:
                cooldown.append((time + n, count))
        if cooldown and cooldown[0][0] == time:
            heapq.heappush(heap, cooldown.popleft()[1])

    return time
```

---

### Find Median from Data Stream (LC 295)

- **Why this problem matters:** it's the canonical two-heaps problem, and the reason that sub-pattern exists at all.
- **Which new idea it introduces:** maintaining two balanced heaps simultaneously, with a specific cross-balancing insertion step, to keep `O(1)` median access at every point in a growing stream.
- **What to focus on while reading the solution:** trace through inserting 5-6 numbers by hand, redrawing both heaps after each insertion, until the "push to small, move top to large, rebalance if needed" dance feels mechanical rather than mysterious.
- **Key takeaway:** the trick to `O(1)` median queries on a stream is never sorting anything — it's maintaining two ordered halves whose boundary *is* the median.
- **Common mistakes:** allowing the two heaps' sizes to differ by more than 1, or inserting directly into "whichever heap seems right" without the mandatory cross-balancing step, both of which silently corrupt the median calculation.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
import heapq

class MedianFinder:
    def __init__(self):
        self.small = []      # max-heap (negated) — the lower half
        self.large = []      # min-heap — the upper half

    def addNum(self, num: int) -> None:
        heapq.heappush(self.small, -num)
        heapq.heappush(self.large, -heapq.heappop(self.small))   # cross-balance
        if len(self.large) > len(self.small):
            heapq.heappush(self.small, -heapq.heappop(self.large))

    def findMedian(self) -> float:
        if len(self.small) > len(self.large):
            return -self.small[0]
        return (-self.small[0] + self.large[0]) / 2
```

---

<!-- nav:bottom -->
**◀ Previous:** [Heap / Priority Queue — Pattern](02-pattern.md) · **Next ▶:** [Heap / Priority Queue — Practice](04-practice.md)
