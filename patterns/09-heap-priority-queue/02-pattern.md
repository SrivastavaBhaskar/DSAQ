[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Heap / Priority Queue — Basics](01-basics.md) · **Next ▶:** [Heap / Priority Queue — Guided Solutions](03-guided-solutions.md)

## 9. Heap / Priority Queue

Heaps solve one recurring need: repeatedly asking "what's the current smallest (or largest) item?" while the collection keeps changing — in `O(log n)` per update, instead of re-sorting (`O(n log n)`) every time something changes.

---

### 9.1 Top-K Elements

**Recognition clues**
- The problem asks for the K largest, K smallest, K most/least frequent, or K closest items.
- Sorting the entire input just to take the first/last K elements feels wasteful, especially when K is much smaller than n.

**Intuition**
You don't need every element sorted — you only need to know which K are the "best." A heap of size K lets you maintain exactly that: push each candidate, and if the heap grows past size K, pop the worst one. What remains after processing every element is exactly the top K, without ever fully sorting anything.

**Generic algorithm (top K largest, using a min-heap of size K)**
1. Create an empty heap.
2. For each element: push it onto the heap.
3. If the heap's size exceeds K, pop the smallest element (the min-heap's top) — it can't be in the top K.
4. After processing every element, the heap contains exactly the K largest elements.

**Python template**
```python
import heapq

def top_k_largest(nums: list[int], k: int) -> list[int]:
    heap = []
    for num in nums:
        heapq.heappush(heap, num)
        if len(heap) > k:
            heapq.heappop(heap)     # discard the current smallest
    return heap
```

**Time complexity** `O(n log k)` — each of the `n` elements triggers at most one push/pop on a heap of size `k`.
**Space complexity** `O(k)`.

**Common mistakes**
- Using a max-heap of size K instead of a min-heap — for "top K largest," a *min*-heap of size K is correct, because the smallest element in that heap is the one you'd want to evict first if a bigger one shows up.
- Sorting the whole array (`O(n log n)`) when `k` is small — a heap of size K is asymptotically better whenever `k` is much smaller than `n`.

**Variations**
- "Top K frequent" first builds a frequency map (`01-arrays-and-hashing` §1.4), then applies this exact heap technique to the counts instead of raw values.
- "K closest points" uses a custom priority (distance) instead of the raw value, via tuples.

**Related patterns**
- [9.2 Two Heaps (Running Median)](#92-two-heaps-running-median)
- `01-arrays-and-hashing` §1.4 Frequency Counting, often a setup step before this pattern.

---

### 9.2 Two Heaps (Running Median)

**Recognition clues**
- The problem asks for a running median, or otherwise needs to track "the middle" of a data stream that keeps growing.
- You need both "the largest of the smaller half" and "the smallest of the larger half" efficiently, at every point in time.

**Intuition**
Split the data into two halves: a max-heap holding the smaller half (so its top is the largest of the small numbers) and a min-heap holding the larger half (so its top is the smallest of the large numbers). Keeping the two halves balanced in size means the median is always available at the top of one or both heaps, with no sorting required.

**Generic algorithm**
1. Maintain `small` (a max-heap, via negation) and `large` (a min-heap).
2. To add a number: push it onto `small`; then move `small`'s top onto `large` to guarantee cross-heap ordering.
3. Rebalance: if `large` grows bigger than `small`, move its top back to `small`. The size difference between the two heaps should never exceed 1.
4. The median is `small`'s top if the heaps are unequal in size, or the average of both tops if they're equal in size.

**Python template**
```python
import heapq

class MedianFinder:
    def __init__(self):
        self.small = []  # max-heap (store negated values)
        self.large = []  # min-heap

    def add_num(self, num: int) -> None:
        heapq.heappush(self.small, -num)
        heapq.heappush(self.large, -heapq.heappop(self.small))
        if len(self.large) > len(self.small):
            heapq.heappush(self.small, -heapq.heappop(self.large))

    def find_median(self) -> float:
        if len(self.small) > len(self.large):
            return -self.small[0]
        return (-self.small[0] + self.large[0]) / 2
```

**Time complexity** `O(log n)` per insertion, `O(1)` per median query.
**Space complexity** `O(n)` across both heaps.

**Common mistakes**
- Forgetting the "push to `small`, then immediately move its top to `large`" cross-balancing step — inserting directly into whichever heap "seems right" without this step breaks the invariant that every element in `small` is `<=` every element in `large`.
- Letting the size difference between the two heaps exceed 1, which makes the median calculation incorrect.

**Variations**
- Sliding window median (median of a fixed-size window as it slides) combines this with lazy deletion, since heaps don't support efficient arbitrary removal.

**Related patterns**
- [9.1 Top-K Elements](#91-top-k-elements)
- [9.3 Merge K Sorted](#93-merge-k-sorted)

---

### 9.3 Merge K Sorted

**Recognition clues**
- You have K sorted lists/streams and need to merge them into one sorted output.
- The problem hints at scheduling/interleaving multiple ordered sources by their current smallest available value.

**Intuition**
At any moment, the next output value must be the smallest "head" among all K lists. A heap holding one candidate per list gives you that smallest head in `O(log k)`, and after consuming it, you push that list's next element — repeating until every list is exhausted.

**Generic algorithm**
1. Push the first element of each of the K lists onto a heap, tagged with which list it came from (and its index within that list, if merging arrays rather than linked lists).
2. Pop the smallest element from the heap — it's the next output value.
3. If the list that element came from has more elements, push its next element onto the heap.
4. Repeat until the heap is empty.

**Python template**
```python
import heapq

def merge_k_sorted(lists: list[list[int]]) -> list[int]:
    heap = []
    for i, lst in enumerate(lists):
        if lst:
            heapq.heappush(heap, (lst[0], i, 0))   # (value, list index, element index)

    result = []
    while heap:
        val, list_idx, elem_idx = heapq.heappop(heap)
        result.append(val)
        if elem_idx + 1 < len(lists[list_idx]):
            next_val = lists[list_idx][elem_idx + 1]
            heapq.heappush(heap, (next_val, list_idx, elem_idx + 1))

    return result
```

**Time complexity** `O(N log k)` where `N` is the total number of elements across all lists and `k` is the number of lists.
**Space complexity** `O(k)` for the heap.

**Common mistakes**
- Pushing tuples where the second element could tie and isn't comparable (e.g. pushing raw linked-list `Node` objects, which have no natural ordering) — always include a tie-breaker like list index so Python never needs to compare the non-comparable element.
- Merging lists pairwise in a simple loop (`O(N * k)`) when a heap-based simultaneous merge (`O(N log k)`) is asymptotically better for large `k`.

**Variations**
- Merging K sorted linked lists instead of arrays — the same idea, but pushing `(node.val, list_idx, node)` and advancing via `node.next`.

**Related patterns**
- [9.1 Top-K Elements](#91-top-k-elements)
- `06-linked-list` §6.3 Dummy Node, often used together when the "sorted lists" are linked lists.

---

<!-- nav:bottom -->
**◀ Previous:** [Heap / Priority Queue — Basics](01-basics.md) · **Next ▶:** [Heap / Priority Queue — Guided Solutions](03-guided-solutions.md)
