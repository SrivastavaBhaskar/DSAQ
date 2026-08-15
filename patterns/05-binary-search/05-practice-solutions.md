[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Binary Search — Practice](04-practice.md) · **Next ▶:** [Linked List — Basics](../06-linked-list/01-basics.md)

## 5. Binary Search

---

### Koko Eating Bananas (LC 875) — Medium

- **Pattern identification:** Binary Search on the Answer Space (§5.2).
- **Recognition clues:** "find the minimum speed such that all piles finish within h hours" is a minimize-the-answer problem with a cheap-to-check feasibility condition.
- **Step-by-step reasoning:** the answer lies between `1` (slowest) and `max(piles)` (fast enough to finish any single pile in one hour). For a candidate speed `k`, compute total hours needed as `sum(ceil(pile / k) for pile in piles)`; if that's `<= h`, `k` is feasible, so try smaller; otherwise try larger.
- **Complexity:** Time `O(n log(max(piles)))`, Space `O(1)`.
- python:
```python
import math

def min_eating_speed(piles: list[int], h: int) -> int:
    def hours_needed(speed: int) -> int:
        return sum(math.ceil(pile / speed) for pile in piles)

    lo, hi = 1, max(piles)
    best = hi
    while lo <= hi:
        mid = (lo + hi) // 2
        if hours_needed(mid) <= h:
            best = mid
            hi = mid - 1     # try to go even slower
        else:
            lo = mid + 1     # too slow, must go faster
    return best
```
- Common mistakes: using `pile // speed` instead of `math.ceil(pile / speed)`, which undercounts hours whenever a pile doesn't divide evenly by the speed.
- Alternative approaches: none asymptotically better; a linear scan over possible speeds works but is far slower for large pile values.

---

### Find Minimum in Rotated Sorted Array (LC 153) — Medium

- **Pattern identification:** Binary Search on an Array (§5.1), rotated-array variant.
- **Recognition clues:** "rotated sorted array" with an `O(log n)` expectation signals a modified binary search rather than a linear scan.
- **Step-by-step reasoning:** compare `nums[mid]` to `nums[hi]`. If `nums[mid] > nums[hi]`, the minimum must lie strictly to the right of `mid` (the rotation point is somewhere in `[mid+1, hi]`), so set `lo = mid + 1`. Otherwise, `mid` itself could be the minimum, so set `hi = mid` (not `mid - 1`, since `mid` must stay a candidate).
- **Complexity:** Time `O(log n)`, Space `O(1)`.
- python:
```python
def find_min(nums: list[int]) -> int:
    lo, hi = 0, len(nums) - 1
    while lo < hi:
        mid = (lo + hi) // 2
        if nums[mid] > nums[hi]:
            lo = mid + 1
        else:
            hi = mid
    return nums[lo]
```
- Common mistakes: using `hi = mid - 1` in the "else" branch, which can eliminate the actual minimum if `mid` itself is that minimum; comparing `nums[mid]` to `nums[lo]` instead of `nums[hi]`, which requires extra edge-case handling that comparing to `nums[hi]` avoids.
- Alternative approaches: comparing against `nums[0]` works but breaks down once the search window no longer starts at index 0, making it more error-prone than the `nums[hi]` comparison.

---

### Search in Rotated Sorted Array (LC 33) — Medium

- **Pattern identification:** Binary Search on an Array (§5.1), rotated-array variant with a target search.
- **Recognition clues:** rotated sorted array + specific target search, `O(log n)` expected.
- **Step-by-step reasoning:** at each step, determine which half is normally sorted by comparing `nums[lo]` to `nums[mid]`. If the left half is sorted and the target falls within `[nums[lo], nums[mid])`, search left; otherwise search right. Mirror the logic if the right half is the sorted one instead.
- **Complexity:** Time `O(log n)`, Space `O(1)`.
- python:
```python
def search(nums: list[int], target: int) -> int:
    lo, hi = 0, len(nums) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if nums[mid] == target:
            return mid

        if nums[lo] <= nums[mid]:                     # left half is sorted
            if nums[lo] <= target < nums[mid]:
                hi = mid - 1
            else:
                lo = mid + 1
        else:                                          # right half is sorted
            if nums[mid] < target <= nums[hi]:
                lo = mid + 1
            else:
                hi = mid - 1
    return -1
```
- Common mistakes: using strict `<` instead of `<=` (or vice versa) when checking whether the target falls in the sorted half's range, which causes off-by-one misses at the boundary values.
- Alternative approaches: find the rotation index first (like LC 153), then run a standard binary search on the correct contiguous half — valid, but two passes instead of one.

---

### Time Based Key-Value Store (LC 981) — Medium

- **Pattern identification:** Binary Search on an Array (§5.1), applied to "find the largest timestamp `<=` query timestamp."
- **Recognition clues:** "retrieval by nearest past timestamp" among values stored in insertion (hence timestamp-sorted) order is a boundary-search problem, not an exact-match one.
- **Step-by-step reasoning:** store each key's `(timestamp, value)` pairs in a list, appended in call order — since `set` calls are made with strictly increasing timestamps, this list is already sorted by timestamp. For `get`, binary search for the largest timestamp `<=` the query, tracking the best candidate found instead of returning `-1` on an inexact match.
- **Complexity:** Time `O(log n)` per `get`, `O(1)` per `set`, Space `O(n)` total across all stored pairs.
- python:
```python
from collections import defaultdict

class TimeMap:
    def __init__(self):
        self.store: dict[str, list[tuple[int, str]]] = defaultdict(list)

    def set(self, key: str, value: str, timestamp: int) -> None:
        self.store[key].append((timestamp, value))

    def get(self, key: str, timestamp: int) -> str:
        entries = self.store[key]
        lo, hi = 0, len(entries) - 1
        result = ""
        while lo <= hi:
            mid = (lo + hi) // 2
            if entries[mid][0] <= timestamp:
                result = entries[mid][1]   # feasible candidate, look for a later one
                lo = mid + 1
            else:
                hi = mid - 1
        return result
```
- Common mistakes: returning immediately on the first `timestamp <= query` match instead of continuing to search for a *later* valid timestamp, which can return a stale value instead of the most recent valid one.
- Alternative approaches: Python's `bisect` module (`bisect_right` on the list of timestamps) implements the same idea with less hand-written code.

---

### Median of Two Sorted Arrays (LC 4) — Hard

- **Pattern identification:** Binary Search on an Array (§5.1), applied to a partition point rather than a value.
- **Recognition clues:** "median of two sorted arrays" with an `O(log(m+n))` requirement rules out merging the arrays (`O(m+n)`); the requirement instead demands binary searching for a valid *partition*.
- **Step-by-step reasoning:** binary search over the smaller array for a partition index `i` such that the corresponding partition `j` in the other array splits both arrays into a combined left half and right half of (near-)equal size, with every left element `<=` every right element. Once such a partition is found, the median is computable directly from the four boundary elements around the cut.
- **Complexity:** Time `O(log(min(m, n)))`, Space `O(1)`.
- python:
```python
def find_median_sorted_arrays(nums1: list[int], nums2: list[int]) -> float:
    if len(nums1) > len(nums2):
        nums1, nums2 = nums2, nums1   # binary search the smaller array

    m, n = len(nums1), len(nums2)
    lo, hi = 0, m
    half = (m + n + 1) // 2

    while lo <= hi:
        i = (lo + hi) // 2      # partition point in nums1
        j = half - i            # partition point in nums2

        left1 = nums1[i - 1] if i > 0 else float("-inf")
        right1 = nums1[i] if i < m else float("inf")
        left2 = nums2[j - 1] if j > 0 else float("-inf")
        right2 = nums2[j] if j < n else float("inf")

        if left1 <= right2 and left2 <= right1:
            if (m + n) % 2 == 0:
                return (max(left1, left2) + min(right1, right2)) / 2
            return max(left1, left2)
        elif left1 > right2:
            hi = i - 1           # i too large, shrink it
        else:
            lo = i + 1           # i too small, grow it
    raise ValueError("input arrays are not sorted")
```
- Common mistakes: forgetting to binary search over the *smaller* array (searching the larger one still works but can be less efficient, and the boundary math is easier to get right when the guaranteed-smaller array is the search target); mishandling the `+inf`/`-inf` sentinels for partitions at the very start or end of an array.
- Alternative approaches: merging both arrays and taking the middle (`O(m+n)`) is far simpler to write and reason about, and is a perfectly reasonable fallback if the logarithmic requirement isn't strict — but it's the exact complexity this problem is designed to make you beat.

---

### Sqrt(x) (LC 69) — Easy

- **Pattern identification:** Binary Search on the Answer Space (§5.2).
- **Recognition clues:** "compute the integer square root" has no array to search, but the feasibility check "is `mid * mid <= x`?" is monotonic over the range of possible answers, making it a direct answer-space search.
- **Step-by-step reasoning:** search candidate answers from `0` to `x`. For each `mid`, check whether `mid * mid <= x`; if so, `mid` is a feasible (possibly not optimal) answer, so record it and try larger; otherwise `mid` is too big, try smaller.
- **Complexity:** Time `O(log x)`, Space `O(1)`.
- python:
```python
def my_sqrt(x: int) -> int:
    lo, hi = 0, x
    result = 0
    while lo <= hi:
        mid = (lo + hi) // 2
        if mid * mid <= x:
            result = mid
            lo = mid + 1     # try for a larger valid answer
        else:
            hi = mid - 1
    return result
```
- Common mistakes: using `mid ** 0.5` or similar floating-point approaches, which can introduce precision errors right at the boundary between two consecutive integers; searching in the wrong direction (this is a "maximize" search — a feasible `mid` means try *larger* — the opposite direction from a "minimize" search like Koko Eating Bananas).
- Alternative approaches: Newton's method converges even faster in practice and is worth knowing as the standard numerical-methods alternative, though binary search is simpler to get exactly right for integer results.

---

### Find Smallest Letter Greater Than Target (LC 744) — Easy

- **Pattern identification:** Finding Boundaries (§5.3), "first element `>` target" variant.
- **Recognition clues:** "smallest letter strictly greater than target" in a sorted list is exactly the boundary-search shape — find the first index where the condition `letters[i] > target` becomes true.
- **Step-by-step reasoning:** binary search for the leftmost index where `letters[mid] > target`. Unlike an exact-match search, every comparison narrows toward that boundary directly: if `letters[mid] <= target`, the boundary must be further right (`lo = mid + 1`); otherwise, `mid` is a candidate boundary, but an earlier one might still exist (`hi = mid - 1`). Because the list is circular, wrap the final index with modulo.
- **Complexity:** Time `O(log n)`, Space `O(1)`.
- python:
```python
def next_greatest_letter(letters: list[str], target: str) -> str:
    lo, hi = 0, len(letters) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if letters[mid] <= target:
            lo = mid + 1
        else:
            hi = mid - 1
    return letters[lo % len(letters)]     # wrap around for circular behavior
```
- Common mistakes: forgetting the circular wraparound (`% len(letters)`), which fails when the target is `>=` every letter in the list, since the answer then must be the *first* letter again; using `<` instead of `<=` in the comparison, which mishandles the case where a letter exactly equals the target (it shouldn't count, since the problem asks for strictly greater).
- Alternative approaches: Python's `bisect.bisect_right(letters, target)` computes the same boundary directly, then the circular wrap is applied the same way.

---

### Find Peak Element (LC 162) — Medium

- **Pattern identification:** Binary Search on an Array (§5.1), applied to an *unsorted* array with a local structural guarantee instead of global order.
- **Recognition clues:** "greater than both neighbors," combined with an `O(log n)` expectation on an array that isn't sorted, is the signal that some other monotonic property (not raw sorted order) must be driving the halving — here, the direction of slope.
- **Step-by-step reasoning:** at any `mid`, compare `nums[mid]` to `nums[mid + 1]`. If `nums[mid] < nums[mid + 1]`, the array is "climbing" at this point, which guarantees a peak exists somewhere to the right (the array must eventually stop climbing, at a peak, since it's bounded); narrow right. Otherwise, the array is "descending" or at a local peak, which guarantees a peak exists at `mid` or to its left; narrow left, keeping `mid` itself as a candidate (`hi = mid`, not `mid - 1`).
- **Complexity:** Time `O(log n)`, Space `O(1)`.
- python:
```python
def find_peak_element(nums: list[int]) -> int:
    lo, hi = 0, len(nums) - 1
    while lo < hi:
        mid = (lo + hi) // 2
        if nums[mid] < nums[mid + 1]:
            lo = mid + 1
        else:
            hi = mid
    return lo
```
- Common mistakes: assuming the array must be sorted to apply binary search — the real requirement is only a *monotonic, halving-compatible* property, and "which direction is the slope climbing" qualifies just as well as raw sorted order; using `hi = mid - 1` in the descending case, which can eliminate `mid` itself even though it might be the peak.
- Alternative approaches: a full linear scan comparing each element to its neighbors works in `O(n)` and is simpler to reason about, but doesn't meet the logarithmic expectation this problem is specifically testing.

---

### Single Element in a Sorted Array (LC 540) — Medium

- **Pattern identification:** Binary Search on an Array (§5.1), exploiting a parity-based structural property instead of value order.
- **Recognition clues:** "sorted array where every element appears twice except one" with an `O(log n)` expectation is the signal that pair-index parity (not the values themselves) drives the halving decision.
- **Step-by-step reasoning:** before the single element, every pair starts at an even index (`nums[2i] == nums[2i+1]`); after it, that alignment flips (pairs start at odd indices), because the single element shifts everything after it by one position. Binary search for the point where this alignment breaks: check whether `mid` (adjusted to always be even) still pairs correctly with `mid + 1` — if so, the single element is to the right; if not, it's at or before `mid`.
- **Complexity:** Time `O(log n)`, Space `O(1)`.
- python:
```python
def single_non_duplicate(nums: list[int]) -> int:
    lo, hi = 0, len(nums) - 1
    while lo < hi:
        mid = (lo + hi) // 2
        if mid % 2 == 1:
            mid -= 1            # normalize mid to always be even
        if nums[mid] == nums[mid + 1]:
            lo = mid + 2         # pair intact, single element is further right
        else:
            hi = mid              # pair broken, single element is at or before mid
    return nums[lo]
```
- Common mistakes: forgetting to normalize `mid` to an even index before comparing, which flips the parity logic and produces incorrect narrowing; using `lo = mid + 1` instead of `mid + 2` when the pair is intact, which is off by one relative to how pairs are structured.
- Alternative approaches: XOR-ing every element together (`17-bit-manipulation` §17.1) finds the single element in `O(n)` time without needing the sorted order at all — a good contrast for when `O(n)` is acceptable versus when the sorted structure specifically enables `O(log n)`.

---

### Capacity To Ship Packages Within D Days (LC 1011) — Medium

- **Pattern identification:** Binary Search on the Answer Space (§5.2), directly parallel to Koko Eating Bananas.
- **Recognition clues:** "minimum capacity such that all packages ship within d days" is a minimize-the-answer problem with a cheap greedy feasibility check, the same shape as Koko Eating Bananas with "days" playing the role of "hours" and "capacity" playing the role of "speed."
- **Step-by-step reasoning:** the answer lies between `max(weights)` (must be able to carry the single heaviest package) and `sum(weights)` (shipping everything in one day). For a candidate capacity, greedily simulate loading the ship day by day: keep adding packages to the current day's load until the next one would exceed capacity, then start a new day. If the greedy simulation uses at most `d` days, the capacity is feasible.
- **Complexity:** Time `O(n log(sum(weights)))`, Space `O(1)`.
- python:
```python
def ship_within_days(weights: list[int], days: int) -> int:
    def days_needed(capacity: int) -> int:
        day_count = 1
        current_load = 0
        for weight in weights:
            if current_load + weight > capacity:
                day_count += 1
                current_load = 0
            current_load += weight
        return day_count

    lo, hi = max(weights), sum(weights)
    while lo <= hi:
        mid = (lo + hi) // 2
        if days_needed(mid) <= days:
            hi = mid - 1
        else:
            lo = mid + 1
    return lo
```
- Common mistakes: setting the initial `lo` to `0` or `1` instead of `max(weights)` — a capacity smaller than the heaviest single package is never feasible, and starting the range there just wastes iterations (still correct, just slower; some implementations rely on it being a *valid* lower bound rather than a *tight* one, so this is a minor efficiency point, not a correctness one); off-by-one in the greedy day-counting simulation (starting `day_count` at `0` instead of `1`, or forgetting to reset `current_load` when a new day starts).
- Alternative approaches: none asymptotically better — this greedy-feasibility-check-plus-binary-search structure is the standard, expected solution, and the direct sibling of Koko Eating Bananas.

---

<!-- nav:bottom -->
**◀ Previous:** [Binary Search — Practice](04-practice.md) · **Next ▶:** [Linked List — Basics](../06-linked-list/01-basics.md)
