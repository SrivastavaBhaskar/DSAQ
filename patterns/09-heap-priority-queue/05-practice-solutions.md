[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Heap / Priority Queue — Practice](04-practice.md) · **Next ▶:** [Backtracking — Basics](../10-backtracking/01-basics.md)

## 9. Heap / Priority Queue

---

### K Closest Points to Origin (LC 973) — Medium

- **Pattern identification:** Top-K Elements (§9.1), with a custom (squared-distance) priority.
- **Recognition clues:** "k closest points" is top-K by a derived metric, not the raw values.
- **Step-by-step reasoning:** use a max-heap of size K (via negated squared distances). Push each point's `(-distance, point)`; if the heap grows past K, pop the largest-distance point. What remains is the K closest.
- **Complexity:** Time `O(n log k)`, Space `O(k)`.
- python:
```python
import heapq

def k_closest(points: list[list[int]], k: int) -> list[list[int]]:
    heap = []
    for x, y in points:
        dist = x * x + y * y            # skip sqrt, ordering is unaffected
        heapq.heappush(heap, (-dist, x, y))
        if len(heap) > k:
            heapq.heappop(heap)

    return [[x, y] for _, x, y in heap]
```
- Common mistakes: computing `math.sqrt(x*x + y*y)` unnecessarily — since square root is monotonic, comparing squared distances gives identical ordering with less computation.
- Alternative approaches: `nsmallest(k, points, key=...)` from `heapq` does this in one line; a full sort (`O(n log n)`) is also acceptable for small inputs and is simpler to write.

---

### Kth Largest Element in an Array (LC 215) — Medium

- **Pattern identification:** Top-K Elements (§9.1), single-value variant.
- **Recognition clues:** "k-th largest" with no need to return the whole top-K list, just the boundary value.
- **Step-by-step reasoning:** maintain a min-heap of size K; after processing every element, the heap's top (smallest of the K largest) is exactly the k-th largest overall.
- **Complexity:** Time `O(n log k)`, Space `O(k)`.
- python:
```python
import heapq

def find_kth_largest(nums: list[int], k: int) -> int:
    heap = []
    for num in nums:
        heapq.heappush(heap, num)
        if len(heap) > k:
            heapq.heappop(heap)
    return heap[0]
```
- Common mistakes: using a max-heap of the entire array and popping K times — this works (`O(n + k log n)`) but is unnecessary extra memory compared to a bounded size-K heap.
- Alternative approaches: Quickselect (a partition-based selection algorithm related to quicksort) solves this in average `O(n)` time, worth knowing as the theoretically optimal approach even though the heap solution is simpler to implement correctly under time pressure.

---

### Top K Frequent Elements (LC 347) — Medium

- **Pattern identification:** Top-K Elements (§9.1), applied to frequency counts instead of raw values.
- **Recognition clues:** "k most frequent elements" means the ranking key isn't the value itself — it's a count you have to compute first, then rank.
- **Step-by-step reasoning:** count every value's frequency with `Counter`. Push `(freq, value)` for each *distinct* value onto a min-heap; when the heap grows past K, pop the smallest-frequency entry. What remains after processing every distinct value is exactly the K most frequent.
- **Complexity:** Time `O(n log k)` (n = array length, dominated by the counting pass and up to `O(distinct values * log k)` heap ops), Space `O(n)` for the counts plus `O(k)` for the heap.
- python:
```python
import heapq
from collections import Counter

def top_k_frequent(nums: list[int], k: int) -> list[int]:
    counts = Counter(nums)
    heap = []
    for num, freq in counts.items():
        heapq.heappush(heap, (freq, num))
        if len(heap) > k:
            heapq.heappop(heap)
    return [num for freq, num in heap]
```
- Common mistakes: pushing every occurrence of a value onto the heap instead of collapsing to one `(freq, value)` entry per distinct value first — this wastes time reprocessing duplicates and doesn't change the ranking.
- Alternative approaches: bucket sort by frequency (index `i` holds all values with frequency `i`, then read off the top `k` from the highest-frequency buckets downward) runs in `O(n)`, since frequency is bounded by `n`; `Counter.most_common(k)` is a one-line stdlib equivalent for quick use, though it's worth knowing the heap mechanics underneath.

---

### Reorganize String (LC 767) — Medium

- **Pattern identification:** Top-K Elements-style max-heap (§9.1) driving greedy rearrangement — the same shape as Task Scheduler's cooldown simulation, with the cooldown fixed at exactly 1.
- **Recognition clues:** "rearrange so no two adjacent characters repeat" is solved by always placing the currently most frequent remaining character next, then holding it back for exactly one slot so it can't repeat immediately.
- **Step-by-step reasoning:** count character frequencies; if any character's count exceeds `(len(s) + 1) // 2`, it's mathematically impossible to spread it out without a repeat, so return `""` immediately. Otherwise push negated counts onto a max-heap. Each round, pop the most frequent character, append it to the result, and hold it in `prev` for one round before it's eligible to be pushed back — guaranteeing it can never land immediately after itself.
- **Complexity:** Time `O(n log 26)` ≈ `O(n)` (the heap never holds more than the alphabet size), Space `O(n)`.
- python:
```python
import heapq
from collections import Counter

def reorganize_string(s: str) -> str:
    counts = Counter(s)
    if max(counts.values()) > (len(s) + 1) // 2:
        return ""

    heap = [(-count, char) for char, count in counts.items()]
    heapq.heapify(heap)

    result = []
    prev = None      # (count, char) held back for one round
    while heap:
        count, char = heapq.heappop(heap)
        result.append(char)
        if prev and prev[0] < 0:
            heapq.heappush(heap, prev)     # only re-push if it still has remaining count
        prev = (count + 1, char)           # one instance placed (count was negative)

    return "".join(result)
```
- Common mistakes: skipping the upfront impossibility check — a character with more than half the string's length (rounded up) can never avoid an adjacent repeat, no matter the arrangement; re-pushing `prev` before checking it still has remaining count, which would push an already-exhausted character back into the heap.
- Alternative approaches: the same cooldown-queue simulation used for Task Scheduler (§9.1), with the cooldown length fixed at 1, produces an identical result if you'd rather reuse that structure directly.

---

### Task Scheduler (LC 621) — Medium

- **Pattern identification:** Top-K Elements-style max-heap (§9.1) driving a greedy simulation, paired with a cooldown queue.
- **Recognition clues:** "minimum time with a cooldown between repeats of the same task" needs a greedy choice ("always run the most frequent available task") backed by a max-heap.
- **Step-by-step reasoning:** count task frequencies, push negated counts onto a max-heap. Simulate time step by step: each tick, pop the most frequent available task, decrement its count, and if it still has remaining instances, put it in a cooldown queue tagged with the time it becomes available again; check the front of that queue each tick to see if a task should return to the heap.
- **Complexity:** Time `O(total_tasks * log(unique_tasks))`, Space `O(unique_tasks)`.
- python:
```python
import heapq
from collections import Counter, deque

def least_interval(tasks: list[str], n: int) -> int:
    counts = Counter(tasks)
    heap = [-count for count in counts.values()]
    heapq.heapify(heap)

    time = 0
    cooldown = deque()   # (ready_time, remaining_count)

    while heap or cooldown:
        time += 1
        if heap:
            count = heapq.heappop(heap) + 1     # one instance completed (count was negative)
            if count < 0:
                cooldown.append((time + n, count))

        if cooldown and cooldown[0][0] == time:
            _, count = cooldown.popleft()
            heapq.heappush(heap, count)

    return time
```
- Common mistakes: computing the answer with a closed-form formula based only on the max frequency, which mishandles cases where multiple tasks tie for the maximum frequency — the simulation approach sidesteps that edge case entirely.
- Alternative approaches: a mathematical formula (`max(len(tasks), (max_count - 1) * (n + 1) + number_of_tasks_with_max_count)`) is faster to compute (`O(unique_tasks)`) and worth knowing, but is easier to get subtly wrong than the heap-based simulation.

---

### Design Twitter (LC 355) — Medium

- **Pattern identification:** Merge K Sorted (§9.3), applied to per-user post streams, each user's posts already in time order.
- **Recognition clues:** "news feed = 10 most recent tweets among people you follow" is "merge K sorted-by-time streams and take the top 10," where K is the number of followees.
- **Step-by-step reasoning:** track a global increasing timestamp for every post. For `getNewsFeed`, gather the most recent posts from the user and everyone they follow, and use a max-heap (or `heapq.nlargest`) keyed by timestamp to merge them, taking only the 10 most recent overall.
- **Complexity:** Time `O(F log F)` per `getNewsFeed` where `F` is the number of followees (with a size-10 heap bound in practice), Space `O(users * posts)`.
- python:
```python
import heapq
from collections import defaultdict

class Twitter:
    def __init__(self):
        self.time = 0
        self.tweets: dict[int, list[tuple[int, int]]] = defaultdict(list)  # user -> [(time, tweetId)]
        self.following: dict[int, set[int]] = defaultdict(set)

    def postTweet(self, userId: int, tweetId: int) -> None:
        self.tweets[userId].append((self.time, tweetId))
        self.time -= 1   # decreasing so a plain min-heap pops most-recent first

    def getNewsFeed(self, userId: int) -> list[int]:
        heap = []
        users = self.following[userId] | {userId}
        for user in users:
            if self.tweets[user]:
                idx = len(self.tweets[user]) - 1
                t, tweet_id = self.tweets[user][idx]
                heapq.heappush(heap, (t, tweet_id, user, idx - 1))

        result = []
        while heap and len(result) < 10:
            t, tweet_id, user, idx = heapq.heappop(heap)
            result.append(tweet_id)
            if idx >= 0:
                nt, next_tweet_id = self.tweets[user][idx]
                heapq.heappush(heap, (nt, next_tweet_id, user, idx - 1))

        return result

    def follow(self, followerId: int, followeeId: int) -> None:
        if followerId != followeeId:
            self.following[followerId].add(followeeId)

    def unfollow(self, followerId: int, followeeId: int) -> None:
        self.following[followerId].discard(followeeId)
```
- Common mistakes: re-sorting *all* of a user's tweets on every `getNewsFeed` call instead of merging from the most recent end backward; forgetting that a user always sees their own tweets, even if they don't "follow" themselves.
- Alternative approaches: simpler (but less scalable) implementations collect every followee's tweets into one list and sort it fully on each call — fine for small inputs, wasteful at scale.

---

### Find Median from Data Stream (LC 295) — Hard

- **Pattern identification:** Two Heaps (Running Median) (§9.2).
- **Recognition clues:** "running median of a growing stream" is the defining use case for this sub-pattern.
- **Step-by-step reasoning:** maintain `small` (max-heap of the lower half) and `large` (min-heap of the upper half), kept balanced in size (differing by at most 1) via the cross-balancing insert. The median is read directly from the top(s) of the heaps with no sorting.
- **Complexity:** Time `O(log n)` per `addNum`, `O(1)` per `findMedian`, Space `O(n)`.
- python:
```python
import heapq

class MedianFinder:
    def __init__(self):
        self.small = []   # max-heap (negated)
        self.large = []   # min-heap

    def addNum(self, num: int) -> None:
        heapq.heappush(self.small, -num)
        heapq.heappush(self.large, -heapq.heappop(self.small))
        if len(self.large) > len(self.small):
            heapq.heappush(self.small, -heapq.heappop(self.large))

    def findMedian(self) -> float:
        if len(self.small) > len(self.large):
            return -self.small[0]
        return (-self.small[0] + self.large[0]) / 2
```
- Common mistakes: inserting into `small` or `large` directly based on a size check alone, skipping the mandatory "insert into small, then move its top into large" cross-balancing step — this can let a value end up in the wrong half entirely.
- Alternative approaches: maintaining a sorted list and using binary insertion (`O(n)` per insert due to shifting elements) is simpler to reason about but asymptotically worse than the two-heap approach.

---

### IPO (LC 502) — Hard

- **Pattern identification:** two heaps working together — a min-heap gate ordered by capital requirement, and a max-heap ordered by profit — related in spirit to Two Heaps (§9.2), though here one heap feeds candidates into the other rather than tracking a running median.
- **Recognition clues:** "pick up to k projects, each needing some capital, to maximize final capital, only affordable projects can be started" is greedy: among everything currently affordable, always take the most profitable project, since profit only ever increases what's affordable next.
- **Step-by-step reasoning:** sort projects by capital requirement once up front (equivalent to a min-heap, but a sorted list plus a pointer avoids extra heap overhead). At each of the k rounds, advance the pointer through every project that's now affordable with the current capital, pushing its profit onto a max-heap; then pop the max-heap's top (the most profitable affordable project) and add its profit to capital. If the max-heap is ever empty, no further project can ever become affordable, so stop early.
- **Complexity:** Time `O(n log n)` for the sort plus `O(n log n)` total across all heap pushes/pops over the whole run, Space `O(n)`.
- python:
```python
import heapq

def find_maximized_capital(k: int, w: int, profits: list[int], capital: list[int]) -> int:
    by_capital = sorted(zip(capital, profits))    # cheapest-to-unlock projects first
    available = []      # max-heap (negated) of profits currently affordable
    i = 0

    for _ in range(k):
        while i < len(by_capital) and by_capital[i][0] <= w:
            heapq.heappush(available, -by_capital[i][1])
            i += 1
        if not available:
            break                                   # nothing affordable now or ever again
        w += -heapq.heappop(available)

    return w
```
- Common mistakes: re-scanning the full project list for affordable projects on every round (`O(k * n)`) instead of advancing a single pointer through the capital-sorted list, so each project enters the max-heap at most once across the entire run; forgetting to break early when no project is affordable, which otherwise loops needlessly for the remaining rounds.
- Alternative approaches: a real min-heap of `(capital, profit)` tuples works identically in place of the sorted list, at the cost of `O(n log n)` heap operations up front instead of one `O(n log n)` sort — asymptotically the same.

---

### Furthest Building You Can Reach (LC 1642) — Medium

- **Pattern identification:** Top-K Elements (§9.1), min-heap variant that "spends" the cheaper resource by default and only pays with the limited one for the biggest gaps.
- **Recognition clues:** "cross height gaps using unlimited bricks or a limited number of ladders, ladders are free but scarce" is a greedy "always reserve the scarce resource for the largest gaps" problem — the classic size-K min-heap exchange, with K equal to the ladder count.
- **Step-by-step reasoning:** walk consecutive building pairs; for every positive height increase, assume a ladder is used and push the climb onto a min-heap. Once the heap holds more climbs than there are ladders, pop the *smallest* climb from the heap and pay for it with bricks instead — the smallest ladder-climb seen so far is always the cheapest one to convert, since bricks should go toward the smallest gaps and ladders should be saved for the biggest. If bricks go negative, the previous building is as far as this greedy strategy can reach.
- **Complexity:** Time `O(n log ladders)`, Space `O(ladders)`.
- python:
```python
import heapq

def furthest_building(heights: list[int], bricks: int, ladders: int) -> int:
    heap = []      # min-heap of climbs currently "paid for" with a ladder
    for i in range(len(heights) - 1):
        diff = heights[i + 1] - heights[i]
        if diff <= 0:
            continue
        heapq.heappush(heap, diff)
        if len(heap) > ladders:
            bricks -= heapq.heappop(heap)     # convert the cheapest ladder-climb to bricks
            if bricks < 0:
                return i
    return len(heights) - 1
```
- Common mistakes: popping from the heap unconditionally on every climb instead of only once the ladder count is exceeded, which discards a climb that a ladder was genuinely needed for; converting the *largest* climb to bricks instead of the smallest — bricks should absorb the cheapest gaps, leaving ladders reserved for the biggest ones.
- Alternative approaches: binary searching over the answer index with a greedy feasibility check at each candidate reaches the same result but is more code for no better complexity — the heap-based greedy sweep is the standard solution.

---

### Smallest Range Covering Elements from K Lists (LC 632) — Hard

- **Pattern identification:** Merge K Sorted (§9.3), extended to track the tightest range that still covers one element from every list at once.
- **Recognition clues:** "smallest range containing at least one number from each of k sorted lists" needs the current minimum and maximum among "the current heads of all k lists" — exactly the simultaneous-heads bookkeeping Merge K Sorted maintains, plus a running max alongside the heap's min.
- **Step-by-step reasoning:** push each list's first element onto a min-heap (tagged with list index and element index), and track `current_max`, the largest value among all current heads. At every step, the heap's top is the minimum head and `current_max` is the maximum head, so `[heap_top, current_max]` is a valid range covering all k lists — record it if it beats the best range seen so far. Then advance the list that the popped element came from (updating `current_max` if its next value is larger) and repeat. Stop the moment any single list runs out of elements, since after that no range can cover all k lists anymore — but record the final range *before* stopping.
- **Complexity:** Time `O(N log k)` where `N` is the total number of elements across all lists, Space `O(k)`.
- python:
```python
import heapq

def smallest_range(nums: list[list[int]]) -> list[int]:
    heap = []
    current_max = float("-inf")
    for i, lst in enumerate(nums):
        heapq.heappush(heap, (lst[0], i, 0))
        current_max = max(current_max, lst[0])

    best = [float("-inf"), float("inf")]
    while True:
        low, list_idx, elem_idx = heapq.heappop(heap)
        if current_max - low < best[1] - best[0]:
            best = [low, current_max]

        if elem_idx + 1 == len(nums[list_idx]):
            return best        # this list is exhausted — no wider coverage is possible

        next_val = nums[list_idx][elem_idx + 1]
        heapq.heappush(heap, (next_val, list_idx, elem_idx + 1))
        current_max = max(current_max, next_val)
```
- Common mistakes: recomputing the max across all current heads from scratch at every step (`O(k)` per step, `O(N * k)` total) instead of maintaining `current_max` incrementally as each new head is pushed; returning as soon as a list is exhausted without first recording that final range, which can silently miss the actual best answer found on the very last valid step.
- Alternative approaches: merging every list's values (tagged with their list of origin) into one sorted sequence and sliding a window across it, shrinking from the left while every list is still represented — conceptually the same idea, since the heap is really performing this merge lazily instead of upfront.

---

<!-- nav:bottom -->
**◀ Previous:** [Heap / Priority Queue — Practice](04-practice.md) · **Next ▶:** [Backtracking — Basics](../10-backtracking/01-basics.md)
