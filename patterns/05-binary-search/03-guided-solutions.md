[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Binary Search — Pattern](02-pattern.md) · **Next ▶:** [Binary Search — Practice](04-practice.md)

## 5. Binary Search

Each entry below ends with a short **Sketch** — enough code to see the shape of the idea, not a full annotated walkthrough (that's what `05-practice-solutions.md` is for).

---

### Binary Search (LC 704)

- **Why this problem matters:** it's the template itself — every other problem in this topic is a variation on this loop.
- **Which new idea it introduces:** nothing new yet — this is where you nail down the exact loop shape (`lo <= hi`, `mid + 1` / `mid - 1`) so it's automatic before adding complexity.
- **What to focus on while reading the solution:** memorize the loop structure precisely enough to write it without looking it up — every later problem assumes this is second nature.
- **Key takeaway:** get the base template exact and boring; the interesting parts of this topic are all in how you adapt it.
- **Common mistakes:** using `<` instead of `<=` in the loop condition, which misses checking the final candidate when `lo == hi`.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def search(nums: list[int], target: int) -> int:
    lo, hi = 0, len(nums) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1
```

---

### Search a 2D Matrix (LC 74)

- **Why this problem matters:** it shows that "sorted" doesn't require a literal 1D array — a matrix sorted row-by-row and column-by-column is just a 1D sorted array in disguise.
- **Which new idea it introduces:** converting a single "flattened" index back into `(row, col)` coordinates using division and modulo by the row width.
- **What to focus on while reading the solution:** the conversion `row = mid // num_cols`, `col = mid % num_cols` is the entire trick — once you see it, the rest is identical to plain binary search.
- **Key takeaway:** always ask "is there a hidden 1D sorted structure here?" before assuming a 2D problem needs a 2D algorithm.
- **Common mistakes:** using the row-width of the wrong dimension in the div/mod conversion, which silently produces wrong coordinates without crashing.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def search_matrix(matrix: list[list[int]], target: int) -> bool:
    rows, cols = len(matrix), len(matrix[0])
    lo, hi = 0, rows * cols - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        val = matrix[mid // cols][mid % cols]
        if val == target:
            return True
        elif val < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return False
```

---

### Koko Eating Bananas (LC 875)

- **Why this problem matters:** it's the introductory "binary search on the answer" problem — there's no array to search, only a range of possible eating speeds.
- **Which new idea it introduces:** writing a feasibility function (`can Koko finish all piles within h hours, eating at speed k?`) and confirming it's monotonic before binary searching over `k`.
- **What to focus on while reading the solution:** notice that the feasibility check itself is a simple `O(n)` simulation — the binary search just decides *which* speed to simulate next, which is the whole point of this sub-pattern.
- **Key takeaway:** when a problem says "find the minimum/maximum X such that condition holds," and testing one value of X is cheap, binary search the space of possible X values instead of trying them one by one.
- **Common mistakes:** forgetting `math.ceil` when computing hours needed per pile (`hours += ceil(pile / k)`, not `pile // k`), since Koko must eat a *whole* pile before moving on if she doesn't finish it in one sitting... actually she stops eating for the hour once a pile is finished, so partial hours still count as a full hour.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
import math

def min_eating_speed(piles: list[int], h: int) -> int:
    def hours_needed(speed: int) -> int:
        return sum(math.ceil(p / speed) for p in piles)

    lo, hi = 1, max(piles)
    while lo <= hi:
        mid = (lo + hi) // 2
        if hours_needed(mid) <= h:
            hi = mid - 1
        else:
            lo = mid + 1
    return lo
```

---

### Find Minimum in Rotated Sorted Array (LC 153)

- **Why this problem matters:** it's the foundation for every rotated-array problem — understanding how to find the rotation point unlocks searching within one.
- **Which new idea it introduces:** comparing `nums[mid]` against `nums[hi]` (not the target) to determine which half is "normally sorted," since a rotated sorted array is really two sorted runs stitched together.
- **What to focus on while reading the solution:** if `nums[mid] > nums[hi]`, the minimum must be to the right of `mid` (the left half is the "high" sorted run); otherwise it's at `mid` or to the left. Trace this on a rotated example by hand.
- **Key takeaway:** "rotated sorted" isn't a special case requiring an entirely new algorithm — it's still binary search, just with a smarter comparison to figure out which half retains the useful ordering property.
- **Common mistakes:** comparing `nums[mid]` against `nums[lo]` instead of `nums[hi]` — both can work but are easy to reason about incorrectly if not done carefully; comparing against `nums[0]` unconditionally breaks once the search range no longer includes index 0.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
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

---

### Search in Rotated Sorted Array (LC 33)

- **Why this problem matters:** it combines the rotation-detection idea from Find Minimum with an actual target search, making it the most complete rotated-array problem in the standard set.
- **Which new idea it introduces:** at each step, first determine which half (`lo` to `mid`, or `mid` to `hi`) is normally sorted, then check whether the target falls within that sorted half's range — if so, search there; if not, search the other half.
- **What to focus on while reading the solution:** there are four cases to handle (left sorted + target in range, left sorted + target not in range, right sorted + target in range, right sorted + target not in range) — write them out explicitly rather than trying to collapse them prematurely.
- **Key takeaway:** you don't need to find the rotation point first and then binary search separately — you can determine "which half is safe to eliminate" in a single pass, one comparison at a time.
- **Common mistakes:** using strict vs. non-strict inequalities inconsistently when checking "is target within this sorted half's range," which causes off-by-one boundary bugs.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def search(nums: list[int], target: int) -> int:
    lo, hi = 0, len(nums) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if nums[mid] == target:
            return mid
        if nums[lo] <= nums[mid]:                  # left half sorted
            if nums[lo] <= target < nums[mid]:
                hi = mid - 1
            else:
                lo = mid + 1
        else:                                        # right half sorted
            if nums[mid] < target <= nums[hi]:
                lo = mid + 1
            else:
                hi = mid - 1
    return -1
```

---

### Search Insert Position (LC 35)

- **Why this problem matters:** it's the direct, explicit version of the "what does `lo` mean on a miss" question raised in `01-basics.md` — this problem asks for exactly that insertion index.
- **Which new idea it introduces:** treating "find the insertion point" as the actual goal, rather than a side-observation about a failed search — recognizing that plain binary search's `lo` on exit already *is* the answer, with no extra logic needed.
- **What to focus on while reading the solution:** confirm for yourself, by tracing a small example, that whether the target is found or not, `lo` always ends up at the correct sorted insertion position.
- **Key takeaway:** several "different-sounding" binary search problems (search, insert position, first `>= X`) are actually the exact same loop, differing only in which value you read out at the end.
- **Common mistakes:** writing a second, separate piece of logic to "compute the insertion point" after a failed search, instead of noticing that `lo` already holds it.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def search_insert(nums: list[int], target: int) -> int:
    lo, hi = 0, len(nums) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return lo   # exactly the correct insertion index
```

---

### Find First and Last Position of Element in Sorted Array (LC 34)

- **Why this problem matters:** it's the direct, textbook application of `02-pattern.md` §5.3 — the problem statement literally asks for the leftmost and rightmost occurrence of a value.
- **Which new idea it introduces:** running *two* independent binary searches over the same array — one biased to keep searching left after a match, one biased to keep searching right — rather than a single search that stops at the first hit.
- **What to focus on while reading the solution:** trace both searches on an array with several repeated target values (e.g. `[5, 7, 7, 7, 8, 10]`, target `7`) and confirm that stopping at the first match (plain binary search) would give an arbitrary middle occurrence, not reliably the first or last.
- **Key takeaway:** "first/last occurrence" is not a different algorithm from plain binary search — it's plain binary search with one branch changed (don't return immediately on a match; record it and keep going).
- **Common mistakes:** writing one search function and trying to parameterize its direction with a flag in a way that's easy to get backward — when in doubt, write the two variants out fully rather than cleverly merging them, at least until the pattern is second nature.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def search_range(nums: list[int], target: int) -> list[int]:
    def find_bound(leftmost: bool) -> int:
        lo, hi = 0, len(nums) - 1
        result = -1
        while lo <= hi:
            mid = (lo + hi) // 2
            if nums[mid] == target:
                result = mid
                if leftmost:
                    hi = mid - 1
                else:
                    lo = mid + 1
            elif nums[mid] < target:
                lo = mid + 1
            else:
                hi = mid - 1
        return result

    return [find_bound(True), find_bound(False)]
```

---

<!-- nav:bottom -->
**◀ Previous:** [Binary Search — Pattern](02-pattern.md) · **Next ▶:** [Binary Search — Practice](04-practice.md)
