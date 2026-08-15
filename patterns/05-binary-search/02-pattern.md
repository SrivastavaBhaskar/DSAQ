[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Binary Search — Basics](01-basics.md) · **Next ▶:** [Binary Search — Guided Solutions](03-guided-solutions.md)

## 5. Binary Search

Binary search isn't limited to "find a value in a sorted array" — its real power is searching *any* monotonic condition space (a range of possible answers where "does this candidate work?" flips from false to true, or vice versa, exactly once) in `O(log n)`.

---

### 5.1 Binary Search on an Array

**Recognition clues**
- The input array is sorted, or is sorted with a "rotation" or other structural twist.
- You're asked to find a specific value, or the boundary between two regions (e.g. "first element greater than X").
- A linear scan would work but the input size demands better than `O(n)`.

**Intuition**
Sorted order means comparing against the midpoint tells you, with certainty, which half can be discarded. Rotated sorted arrays still have this property in a modified form — at least one half of any given split is guaranteed to be normally sorted, which is enough information to decide which half to search.

**Generic algorithm**
1. Set `lo = 0`, `hi = len(nums) - 1`.
2. While `lo <= hi`: compute `mid = (lo + hi) // 2`.
3. Compare `nums[mid]` against the target (or condition).
4. Narrow to the half that could still contain the answer, adjusting `lo` or `hi`.
5. For "find boundary" variants, keep track of the best candidate found so far instead of returning immediately.

**Python template**
```python
def binary_search(nums: list[int], target: int) -> int:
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

**Worked example**
Trace `binary_search([1, 4, 7, 10, 13, 16, 19], 13)`:

| `lo` | `hi` | `mid` | `nums[mid]` | comparison | action |
|---|---|---|---|---|---|
| 0 | 6 | 3 | 10 | `10 < 13` | `lo = 4` |
| 4 | 6 | 5 | 16 | `16 > 13` | `hi = 4` |
| 4 | 4 | 4 | 13 | match! | return `4` |

Each comparison discards half of what remained — 7 elements down to 3, then to 1. For an array of a million elements, the same halving reaches a single candidate in about 20 comparisons, not 500,000.

**Time complexity** `O(log n)`.
**Space complexity** `O(1)` iterative (`O(log n)` if implemented recursively, for the call stack).

**Common mistakes**
- Using `lo < hi` when the problem needs `lo <= hi` (or vice versa), causing the last candidate to be skipped or an infinite loop.
- For rotated arrays, forgetting to first determine *which half is normally sorted* before deciding where the target could be.
- Integer overflow on `(lo + hi) // 2` in languages with fixed-width integers (not a concern in Python, but worth knowing).

**Variations**
- 2D matrix search by treating a row-and-column-sorted grid as a flattened 1D sorted array.
- Rotated sorted array search, where an extra check determines which half is contiguous/sorted before the usual narrowing.

**Related patterns**
- [5.2 Binary Search on the Answer Space](#52-binary-search-on-the-answer-space)
- [5.3 Finding Boundaries (First / Last Occurrence)](#53-finding-boundaries-first--last-occurrence)
- `02-two-pointers` §2.1 Opposite Ends, another technique that exploits sorted order.

---

### 5.2 Binary Search on the Answer Space

**Recognition clues**
- The problem asks for a minimum or maximum value satisfying some condition (e.g. "minimum eating speed," "minimum days to ship all packages").
- There's no array to search — the "search space" is a range of possible answers (like `1` to `max(nums)`).
- The condition "does candidate X work?" is monotonic: if X works, every value beyond X in the same direction also works (or the reverse).

**Intuition**
Instead of searching an array for a value, you search a *range of candidate answers* for the boundary where a yes/no feasibility check flips. Because the feasibility check is monotonic, the same halving logic from array binary search applies directly — you just replace "compare `nums[mid]` to target" with "run a feasibility check on `mid`."

**Generic algorithm**
1. Determine the range of possible answers: `lo` = the smallest plausible answer, `hi` = the largest plausible answer.
2. While `lo <= hi`: compute `mid`, and run a feasibility check: "if the answer were `mid`, would the constraints be satisfied?"
3. If feasible, this might be the best answer — record it and narrow toward better answers (usually `hi = mid - 1` if minimizing).
4. If not feasible, narrow away from `mid` in the other direction (`lo = mid + 1`).
5. Return the best feasible candidate found.

**Python template**
```python
def binary_search_answer(lo: int, hi: int, is_feasible) -> int:
    best = hi   # or float('inf'), depending on the problem
    while lo <= hi:
        mid = (lo + hi) // 2
        if is_feasible(mid):
            best = mid
            hi = mid - 1     # try for an even better (smaller) answer
        else:
            lo = mid + 1
    return best
```

**Worked example**
Suppose `is_feasible(speed)` checks "can all banana piles be eaten within `h` hours at this speed" (from Koko Eating Bananas), and the search range is `lo=1, hi=10`:

| `lo` | `hi` | `mid` | `is_feasible(mid)`? | action | `best` |
|---|---|---|---|---|---|
| 1 | 10 | 5 | yes | `best = 5`, `hi = 4` (look for something smaller) | 5 |
| 1 | 4 | 2 | no | `lo = 3` (too slow, must go faster) | 5 |
| 3 | 4 | 3 | yes | `best = 3`, `hi = 2` | 3 |
| 3 | 2 | — | — | `lo > hi`, loop ends | **3** |

Notice this looks *exactly* like array binary search — the only difference is that "compare `nums[mid]` to target" has been replaced by "run `is_feasible(mid)`." Once you see this structural equivalence, "search a range of answers" stops feeling like a new technique and starts feeling like the same halving loop with a different comparison.

**Time complexity** `O(log(range) * cost of is_feasible)` — the feasibility check itself is often `O(n)`, giving `O(n log(range))` overall.
**Space complexity** `O(1)` beyond whatever `is_feasible` needs.

**Common mistakes**
- Writing a feasibility check that isn't actually monotonic — always verify "if X works, does X+1 (or X-1) also work?" before reaching for this pattern.
- Confusing which direction to narrow after a feasible result — for "minimize," a feasible `mid` means try smaller (`hi = mid - 1`); for "maximize," a feasible `mid` means try larger (`lo = mid + 1`).
- Setting the initial `lo`/`hi` range too narrowly, excluding the true answer.

**Variations**
- Searching over real numbers (like in Median of Two Sorted Arrays) instead of integers, with a fixed number of iterations or a precision threshold as the stopping condition.
- Binary search combined with a greedy feasibility check (very common — the feasibility function is often itself a greedy simulation).

**Related patterns**
- [5.1 Binary Search on an Array](#51-binary-search-on-an-array)
- `12-greedy`, since feasibility checks in this pattern are frequently greedy simulations.

---

### 5.3 Finding Boundaries (First / Last Occurrence)

**Recognition clues**
- The array contains duplicate values, and you need the *first* or *last* index of a target, not just "some" index where it appears.
- The problem asks for a range (e.g. "find the start and end position of a given value").
- You need "the first index where some condition becomes true" in a monotonic sequence (e.g. the first element `>= X`).

**Intuition**
Plain binary search stops the moment it finds *any* match — but with duplicates, that match could be anywhere in a run of equal values. To find a specific boundary, don't stop on a match: instead, record it as a candidate and keep narrowing in the direction that could reveal an even earlier (or later) match, exactly the way §5.2 keeps searching for a *better* feasible answer instead of stopping at the first feasible one.

**Generic algorithm (leftmost / first occurrence)**
1. Set `lo = 0`, `hi = len(nums) - 1`, `result = -1`.
2. While `lo <= hi`: compute `mid`.
3. If `nums[mid] == target`, record `result = mid`, then keep searching left (`hi = mid - 1`) in case an earlier occurrence exists.
4. If `nums[mid] < target`, `lo = mid + 1`; if `nums[mid] > target`, `hi = mid - 1`, exactly as in plain binary search.
5. Return `result`. (For rightmost/last occurrence, mirror the logic: on a match, search right instead, `lo = mid + 1`.)

**Python template**
```python
def find_leftmost(nums: list[int], target: int) -> int:
    lo, hi = 0, len(nums) - 1
    result = -1
    while lo <= hi:
        mid = (lo + hi) // 2
        if nums[mid] == target:
            result = mid
            hi = mid - 1          # keep looking left for an earlier match
        elif nums[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return result

def find_rightmost(nums: list[int], target: int) -> int:
    lo, hi = 0, len(nums) - 1
    result = -1
    while lo <= hi:
        mid = (lo + hi) // 2
        if nums[mid] == target:
            result = mid
            lo = mid + 1          # keep looking right for a later match
        elif nums[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return result
```

**Time complexity** `O(log n)` for each boundary search.
**Space complexity** `O(1)`.

**Common mistakes**
- Returning immediately on the first match found (plain binary search's behavior), which gives *an* occurrence but not necessarily the first or last one.
- Mixing up the two variants — `find_leftmost` narrows `hi` on a match, `find_rightmost` narrows `lo` — copy-pasting one and forgetting to flip that line is the most common bug here.
- Forgetting that `result` must be initialized to `-1` (or another sentinel) and only updated *inside* the match branch, not returned directly from within the loop.

**Variations**
- "First element `>= X`" (or `> X`, `<= X`, `< X`) generalizes this to searching for a boundary condition rather than an exact value match — Python's `bisect_left`/`bisect_right` implement exactly this for the `>=`/`>` cases.
- Combining leftmost and rightmost searches answers "how many times does X appear" in `O(log n)` (`rightmost - leftmost + 1`), without ever counting element by element.

**Related patterns**
- [5.1 Binary Search on an Array](#51-binary-search-on-an-array)
- [5.2 Binary Search on the Answer Space](#52-binary-search-on-the-answer-space), which uses the identical "don't stop on the first feasible result, keep narrowing" idea.

---

<!-- nav:bottom -->
**◀ Previous:** [Binary Search — Basics](01-basics.md) · **Next ▶:** [Binary Search — Guided Solutions](03-guided-solutions.md)
