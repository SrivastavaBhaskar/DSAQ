[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Two Pointers — Basics](01-basics.md) · **Next ▶:** [Two Pointers — Guided Solutions](03-guided-solutions.md)

## 2. Two Pointers

Two Pointers replaces a nested loop (`O(n²)`) with two index variables that each traverse the input at most once, for `O(n)` total work — as long as the input has an exploitable order (sorted, or a known structure) that tells you which pointer to move.

---

### 2.1 Opposite Ends

**Recognition clues**
- The array or string is sorted, or can be sorted without losing what the problem asks.
- You're looking for a pair (or triplet, with an outer loop) that satisfies a sum/comparison condition.
- The brute force is comparing every pair, an `O(n²)` nested loop.

**Intuition**
In a sorted array, moving the left pointer right only increases the pair's sum; moving the right pointer left only decreases it. That monotonic relationship means each comparison tells you *which* pointer must move — you never need to backtrack, so the whole array is covered in one pass per pointer.

**Generic algorithm**
1. Sort the input if it isn't already sorted (skip if it's given sorted).
2. Set `left = 0`, `right = len(nums) - 1`.
3. While `left < right`: compute a value from `nums[left]` and `nums[right]`.
4. If it matches the target, record/return the answer and move both pointers (or just one, depending on the problem).
5. If it's too small, move `left` right; if too large, move `right` left.
6. Repeat until the pointers meet.

**Python template**
```python
def two_sum_sorted(nums: list[int], target: int) -> list[int]:
    left, right = 0, len(nums) - 1
    while left < right:
        total = nums[left] + nums[right]
        if total == target:
            return [left, right]
        elif total < target:
            left += 1
        else:
            right -= 1
    return []
```

**Worked example**
Trace `two_sum_sorted([2, 7, 11, 15], 18)`:

| `left` | `right` | `nums[left]` | `nums[right]` | `total` | comparison | action |
|---|---|---|---|---|---|---|
| 0 | 3 | 2 | 15 | 17 | `17 < 18` | move `left` right |
| 1 | 3 | 7 | 15 | 22 | `22 > 18` | move `right` left |
| 1 | 2 | 7 | 11 | 18 | match! | return `[1, 2]` |

Only 3 comparisons were needed on a 4-element array — a brute-force nested loop would check up to `4 * 3 / 2 = 6` pairs. The gap between `O(n)` and `O(n²)` grows with input size: for a 1,000-element sorted array, opposite-ends two pointers does at most ~1,000 comparisons, while a nested loop does close to 500,000.

**Time complexity** `O(n)` after sorting (`O(n log n)` if sorting is required first).
**Space complexity** `O(1)` extra, beyond the input (or the space the sort itself needs).

**Common mistakes**
- Applying this to an unsorted array without sorting first — the "move left or right" decision relies entirely on monotonic order.
- Forgetting to skip duplicate values when the problem asks for unique pairs/triplets (common in 3Sum-style problems).

**Variations**
- Fixing one index with an outer loop and running opposite-end two pointers on the remainder (see [2.3 Three Pointers (Fix-and-Search)](#23-three-pointers-fix-and-search) for 3Sum/4Sum).
- Maintaining a running "best so far" (like max area) as the pointers close in, rather than searching for an exact match.

**Related patterns**
- [2.2 Fast / Slow (Same Direction)](#22-fast--slow-same-direction)
- [2.3 Three Pointers (Fix-and-Search)](#23-three-pointers-fix-and-search)
- `05-binary-search`, another technique that exploits sorted order.

---

### 2.2 Fast / Slow (Same Direction)

**Recognition clues**
- You need to overwrite or compact an array in place, keeping only elements that satisfy some condition.
- You're scanning for a pattern that requires "look ahead" while a separate pointer marks a boundary already processed.
- The problem says "in-place," "without extra space," or asks for the length of a modified prefix.

**Intuition**
One pointer (`slow`) marks the boundary of the region you've already finalized; the other (`fast`) explores ahead, looking for the next element that belongs in that region. When `fast` finds one, `slow` advances and absorbs it. This does the work of compacting an array in a single pass, without a second array.

**Generic algorithm**
1. Set `slow = 0`.
2. Iterate `fast` from the start (or `1`) to the end of the array.
3. If `nums[fast]` satisfies the "keep" condition relative to `nums[slow]`, advance `slow` and write `nums[fast]` into `nums[slow]`.
4. Otherwise, only advance `fast`.
5. The final answer is usually `slow + 1` (the length of the finalized region).

**Python template**
```python
def compact_in_place(nums: list[int], keep_condition) -> int:
    slow = 0
    for fast in range(len(nums)):
        if keep_condition(nums[fast]):
            nums[slow] = nums[fast]
            slow += 1
    return slow
```

**Worked example**
Trace `compact_in_place([1, 1, 2, 2, 3], keep_condition=lambda x: True)` where the "keep" rule is really the dedup rule "keep `nums[fast]` only if it differs from `nums[slow]`" (the template above is generalized; here's the concrete dedup version in action):

| `fast` | `nums[fast]` | `nums[slow]` | is it a new value? | action | `slow` afterward |
|---|---|---|---|---|---|
| 1 | 1 | 1 (`nums[0]`) | no | skip | 0 |
| 2 | 2 | 1 | yes | `slow += 1`, `nums[1] = 2` | 1 |
| 3 | 2 | 2 (`nums[1]`) | no | skip | 1 |
| 4 | 3 | 2 | yes | `slow += 1`, `nums[2] = 3` | 2 |

The array's first `slow + 1 = 3` elements are now `[1, 2, 3]` — every duplicate compacted away in a single pass, with `fast` doing all the "looking ahead" while `slow` only advances when it finds something worth keeping.

**Time complexity** `O(n)` — each pointer visits every element at most once.
**Space complexity** `O(1)` extra — the array is modified in place.

**Common mistakes**
- Confusing this with opposite-end two pointers — here both pointers start at (or near) the same end and move in the *same* direction, at different speeds.
- Writing to `nums[slow]` on every iteration instead of only when the keep condition is true, which corrupts already-finalized elements.

**Variations**
- Fast/slow pointers moving at literal different speeds (fast moves 2 steps per 1 slow step) is the basis for cycle detection — see `06-linked-list` §6.1.
- The "keep condition" can compare `nums[fast]` to `nums[slow]` (dedup) or to a fixed target (remove all instances of a value).
- Three-way partitioning (like sorting an array of only 0s, 1s, and 2s) extends fast/slow to *three* pointers moving through the same array — see [2.3 Three Pointers (Fix-and-Search)](#23-three-pointers-fix-and-search).

**Related patterns**
- [2.1 Opposite Ends](#21-opposite-ends)
- `06-linked-list` §6.1 Fast & Slow Pointers, the same idea applied to linked structures.

---

### 2.3 Three Pointers (Fix-and-Search)

**Recognition clues**
- The problem asks for triplets, quadruplets, or any fixed-size group of `k` elements satisfying a sum/comparison condition (3Sum, 4Sum).
- The problem asks you to partition an array into three regions in a single pass (e.g. sort an array containing only three distinct values).

**Intuition**
Opposite-ends two pointers solves for a *pair*. To solve for a group of `k` elements, fix the first `k - 2` of them with nested outer loops, and run opposite-ends two pointers on the remaining sorted sub-array for the last two — reducing a `k`-element search to a 2-element search, repeated over every choice of the fixed elements. A related but distinct use of three pointers partitions an array into three regions in one pass, using `low`, `mid`, and `high` pointers that divide the array into "known small," "unknown," and "known large" zones.

**Generic algorithm (fix-and-search, e.g. 3Sum)**
1. Sort the array.
2. Loop an outer index `i` from `0` to `n - 3`, fixing `nums[i]` as the first element of the triplet.
3. Run opposite-ends two pointers (`left = i + 1`, `right = n - 1`) on the remaining sorted sub-array, searching for a pair summing to `target - nums[i]`.
4. Skip duplicate values at both the outer loop and the inner pointers to avoid repeated triplets.

**Python template**
```python
def three_sum(nums: list[int], target: int) -> list[list[int]]:
    nums.sort()
    result = []

    for i in range(len(nums) - 2):
        if i > 0 and nums[i] == nums[i - 1]:
            continue                              # skip duplicate fixed elements
        left, right = i + 1, len(nums) - 1
        while left < right:
            total = nums[i] + nums[left] + nums[right]
            if total == target:
                result.append([nums[i], nums[left], nums[right]])
                left += 1
                right -= 1
                while left < right and nums[left] == nums[left - 1]:
                    left += 1                     # skip duplicate left values
            elif total < target:
                left += 1
            else:
                right -= 1

    return result
```

**Generic algorithm (three-way partition, e.g. Dutch National Flag)**
1. Set `low = 0`, `mid = 0`, `high = n - 1` — `low`/`mid` start at the front, `high` at the back.
2. While `mid <= high`: look at `nums[mid]`.
3. If it belongs in the "low" region, swap it to the front (`nums[low], nums[mid] = nums[mid], nums[low]`), advance both `low` and `mid`.
4. If it belongs in the "high" region, swap it to the back (`nums[mid], nums[high] = nums[high], nums[mid]`), advance only `high` (the swapped-in value at `mid` hasn't been checked yet).
5. If it already belongs in the middle region, just advance `mid`.

**Time complexity** `O(n²)` for fix-and-search with one fixed element (3Sum); `O(n^(k-1))` in general for fixing `k - 2` elements. `O(n)` for a single-pass three-way partition.
**Space complexity** `O(1)` extra, beyond the sort (or beyond the output).

**Common mistakes**
- Skipping duplicates only at the outer loop and forgetting the inner two pointers also need duplicate-skipping, which produces repeated triplets.
- In three-way partition, advancing `mid` after a "high" swap — the newly swapped-in value at `mid` hasn't been examined yet, so `mid` must stay put and be re-checked on the next iteration.

**Variations**
- 4Sum: two nested outer loops fixing two elements, then opposite-ends two pointers on the rest.
- A general "kSum" recursive template reduces any `kSum` down to a base case of two-pointer 2Sum, fixing one element per recursive layer.

**Related patterns**
- [2.1 Opposite Ends](#21-opposite-ends), the two-pointer search this pattern wraps with an outer fixing loop.
- `10-backtracking` §10.3 Combinations, a more general (and slower) way to consider groups of `k` elements when a sorted two-pointer reduction isn't applicable.

---

<!-- nav:bottom -->
**◀ Previous:** [Two Pointers — Basics](01-basics.md) · **Next ▶:** [Two Pointers — Guided Solutions](03-guided-solutions.md)
