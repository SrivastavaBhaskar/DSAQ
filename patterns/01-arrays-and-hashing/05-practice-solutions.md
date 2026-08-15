[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Arrays & Hashing — Practice](04-practice.md) · **Next ▶:** [Two Pointers — Basics](../02-two-pointers/01-basics.md)

## 1. Arrays & Hashing

Each solution below leads with *why* the approach works, then shows a compact, idiomatic implementation. Try each problem yourself first — even a failed attempt makes the explanation click faster.

---

### Majority Element (LC 169) — Easy

- **Pattern identification:** Frequency Counting (§1.4).
- **Recognition clues:** "appears more than `n/2` times" is a frequency threshold question.
- **Step-by-step reasoning:** count every value's occurrences with a hash map in one pass, then scan the counts for the one exceeding `n // 2`. (A follow-up, Boyer-Moore voting, solves it in `O(1)` space — see Alternative approaches.)
- **Complexity:** Time `O(n)`, Space `O(n)`.
- python:
```python
from collections import Counter

def majority_element(nums: list[int]) -> int:
    counts = Counter(nums)                 # one pass to tally frequencies
    return max(counts, key=counts.get)     # value with the highest count
```
- Common mistakes: assuming the array is sorted (it isn't guaranteed to be); forgetting the majority element is guaranteed to exist by the problem statement, so no "not found" case is needed.
- Alternative approaches: Boyer-Moore Voting Algorithm solves it in `O(n)` time and `O(1)` space by maintaining a running "candidate" and a counter that increments/decrements as you scan.

---

### Longest Common Prefix (LC 14) — Easy

- **Pattern identification:** Hash Map Lookups / direct array scanning (§1.1) — here used more as a warm-up in careful iteration than hashing.
- **Recognition clues:** "shared by every string" signals a column-by-column or pairwise-shrinking comparison.
- **Step-by-step reasoning:** treat the first string as a candidate prefix; for every other string, trim the candidate down until it's actually a prefix of that string too. By the end, whatever remains is common to all.
- **Complexity:** Time `O(n * m)` where `m` is the shortest string length, Space `O(1)` (excluding the output).
- python:
```python
def longest_common_prefix(strs: list[str]) -> str:
    if not strs:
        return ""
    prefix = strs[0]
    for s in strs[1:]:
        while not s.startswith(prefix):
            prefix = prefix[:-1]           # shrink from the right
            if not prefix:
                return ""
    return prefix
```
- Common mistakes: comparing character-by-character across all strings without an early exit, which still works but is more error-prone to write than the shrink-the-candidate approach.
- Alternative approaches: vertical scanning (compare the i-th character of every string, column by column) exits even earlier on average; sorting the array and comparing only the first and last strings also works, in `O(n log n)`.

---

### Product of Array Except Self (LC 238) — Medium

- **Pattern identification:** Prefix Sum, generalized to Prefix Product (§1.3).
- **Recognition clues:** "product of all elements except self" with a no-division constraint is the signature of a two-pass prefix/suffix technique.
- **Step-by-step reasoning:** the answer at index `i` is `(product of everything left of i) * (product of everything right of i)`. Compute the left products in one forward pass, then fold in the right products in one backward pass, reusing the output array to avoid extra space.
- **Complexity:** Time `O(n)`, Space `O(1)` extra (output array doesn't count).
- python:
```python
def product_except_self(nums: list[int]) -> list[int]:
    n = len(nums)
    result = [1] * n
    left_product = 1
    for i in range(n):
        result[i] = left_product      # everything to the left of i
        left_product *= nums[i]
    right_product = 1
    for i in range(n - 1, -1, -1):
        result[i] *= right_product    # fold in everything to the right of i
        right_product *= nums[i]
    return result
```
- Common mistakes: allocating separate `left` and `right` arrays (works, but not `O(1)` extra space); forgetting the second pass must *multiply into* the existing result, not overwrite it.
- Alternative approaches: if division were allowed, compute the total product and divide by `nums[i]` per index — but this breaks when any element is `0`, which is exactly why the problem forbids it.

---

### Valid Sudoku (LC 36) — Medium

- **Pattern identification:** Hash Set Membership & Dedup (§1.2), applied across three overlapping views of the same grid.
- **Recognition clues:** "no repeats in any row/column/3x3 box" is three independent duplicate-detection problems layered on one grid.
- **Step-by-step reasoning:** keep one set per row, one per column, and one per 3x3 box (9 of each). Walk every filled cell once; before inserting its value into the relevant sets, check whether it's already present in any of them. A box's index is `(row // 3, col // 3)`.
- **Complexity:** Time `O(1)` (the board is always 9x9, so this is really `O(81)`, but conceptually `O(n²)` for an `n x n` board), Space `O(1)` for the same reason.
- python:
```python
def is_valid_sudoku(board: list[list[str]]) -> bool:
    rows = [set() for _ in range(9)]
    cols = [set() for _ in range(9)]
    boxes = [set() for _ in range(9)]

    for r in range(9):
        for c in range(9):
            val = board[r][c]
            if val == ".":
                continue
            b = (r // 3) * 3 + c // 3
            if val in rows[r] or val in cols[c] or val in boxes[b]:
                return False
            rows[r].add(val)
            cols[c].add(val)
            boxes[b].add(val)
    return True
```
- Common mistakes: getting the box-index formula wrong (it's `(r // 3) * 3 + c // 3`, not `r // 3` and `c // 3` used separately); checking sets *after* inserting instead of before, which lets a duplicate slip through undetected on its second occurrence.
- Alternative approaches: a single dict keyed by `("row", r, val)`, `("col", c, val)`, `("box", b, val)` tuples works too, trading three set collections for one, at a small readability cost.

---

### Longest Consecutive Sequence (LC 128) — Medium

- **Pattern identification:** Hash Set Membership (§1.2), combined with a "only start counting at sequence starts" trick.
- **Recognition clues:** "longest run of consecutive integers" in an *unsorted* array, with an implied `O(n)` expectation (otherwise you'd just sort and scan).
- **Step-by-step reasoning:** put every number in a set for `O(1)` lookups. For each number, only begin counting a sequence if `num - 1` is *not* in the set — that means `num` is the start of a run. From there, walk forward (`num+1`, `num+2`, ...) counting how far the run extends. Because each number is only ever the start of one run, every number is visited a constant number of times overall.
- **Complexity:** Time `O(n)`, Space `O(n)`.
- python:
```python
def longest_consecutive(nums: list[int]) -> int:
    num_set = set(nums)
    longest = 0

    for num in num_set:
        if num - 1 not in num_set:          # only start at the beginning of a run
            length = 1
            while num + length in num_set:
                length += 1
            longest = max(longest, length)

    return longest
```
- Common mistakes: sorting the array first — it works (`O(n log n)`) but misses the `O(n)` solution the problem is designed to teach; forgetting the `num - 1 not in num_set` guard, which causes every run to be recounted from every one of its members, degrading to `O(n²)` on a long run.
- Alternative approaches: Union-Find can also solve this by unioning consecutive numbers, but it's strictly more machinery than the set-based approach for no benefit here.

---

### Contains Duplicate II (LC 219) — Easy

- **Pattern identification:** Hash Map Lookups (§1.1), tracking the most recent index seen.
- **Recognition clues:** "duplicate within index distance k" adds a *distance* constraint on top of plain duplicate detection, ruling out a simple `set` (§1.2) on its own.
- **Step-by-step reasoning:** map each value to the index it was last seen at. For each new index, check whether the value has been seen before *and* whether the gap to that previous index is `<= k`; either way, update the value's last-seen index to the current one as you go, so the map always reflects the most recent occurrence.
- **Complexity:** Time `O(n)`, Space `O(min(n, k))` in practice (at most `k+1` relevant entries matter at any time, though the simple version below stores all seen values).
- python:
```python
def contains_nearby_duplicate(nums: list[int], k: int) -> bool:
    last_seen = {}
    for i, num in enumerate(nums):
        if num in last_seen and i - last_seen[num] <= k:
            return True
        last_seen[num] = i
    return False
```
- Common mistakes: storing *every* index a value has appeared at (a list per value) and checking all of them, instead of just the most recent one — only the most recent occurrence can ever be within `k` of the current index, since any earlier occurrence of the same value is even farther away.
- Alternative approaches: maintaining a sliding-window `set` of the last `k` elements (add the current element, and if the window exceeds size `k`, remove the oldest) is a `03-sliding-window`-flavored alternative that bounds space to `O(k)` explicitly, rather than relying on the "only the most recent index matters" argument.

---

### Isomorphic Strings (LC 205) — Easy

- **Pattern identification:** Hash Map Lookups (§1.1), enforcing a consistent bijective mapping between two strings.
- **Recognition clues:** "characters can be consistently replaced to get the other string" is a two-way consistency check — every character in `s` must always map to the same character in `t`, *and* every character in `t` must always map back to the same character in `s`.
- **Step-by-step reasoning:** walk both strings in lockstep with `zip`. Maintain two maps, `s_to_t` and `t_to_s`. At each position, if `s`'s character is already mapped, it must match `t`'s current character (otherwise the mapping is inconsistent); symmetrically for `t`'s character mapping back to `s`'s. If either check fails, the strings aren't isomorphic.
- **Complexity:** Time `O(n)`, Space `O(1)` (bounded alphabet size).
- python:
```python
def is_isomorphic(s: str, t: str) -> bool:
    s_to_t = {}
    t_to_s = {}

    for char_s, char_t in zip(s, t):
        if char_s in s_to_t and s_to_t[char_s] != char_t:
            return False
        if char_t in t_to_s and t_to_s[char_t] != char_s:
            return False
        s_to_t[char_s] = char_t
        t_to_s[char_t] = char_s

    return True
```
- Common mistakes: only checking the mapping in one direction (`s_to_t`), which incorrectly accepts inputs like `s = "ab"`, `t = "aa"` — two different source characters mapping to the *same* target character, which isn't a valid one-to-one (isomorphic) mapping.
- Alternative approaches: comparing `[s.index(c) for c in s]` against the equivalent transformation of `t` (mapping each character to the index of its *first* occurrence) is a compact one-liner that implicitly encodes the same bijective constraint, though it's less obviously efficient at a glance than the explicit two-map version.

---

### Find All Duplicates in an Array (LC 442) — Medium

- **Pattern identification:** Cyclic Sort (§1.5), values in the range `1..n`.
- **Recognition clues:** "array of numbers from 1 to n" combined with "find every duplicate" and an implied `O(1)`-extra-space expectation is the direct trigger for cyclic sort.
- **Step-by-step reasoning:** since values range from `1` to `n` and the array has `n` slots, every value that appears exactly once has exactly one "home" index (`value - 1`). Rather than doing a full cyclic-sort placement pass, a simpler variant works here: walk the array once, and for each value, negate the number sitting at its "home" index as a marker. If you ever find that home index *already* negated, the current value must be a duplicate (its home was already claimed by an earlier occurrence).
- **Complexity:** Time `O(n)`, Space `O(1)` extra (output list aside).
- python:
```python
def find_duplicates(nums: list[int]) -> list[int]:
    result = []
    for num in nums:
        index = abs(num) - 1
        if nums[index] < 0:
            result.append(abs(num))     # this value's home was already marked
        else:
            nums[index] *= -1            # mark this value's home as "seen"
    return result
```
- Common mistakes: using `nums[index]` (instead of `abs(num) - 1`) when computing the home index for a value that's already been negated by an earlier step, which looks up the wrong index; forgetting to restore the array afterward if the caller expects it unmodified (not required by this problem, but worth being aware the technique mutates the input).
- Alternative approaches: a hash set of seen values (§1.2) solves this just as correctly in `O(n)` time, at the cost of `O(n)` extra space — reach for the in-place negation trick specifically when the problem's `1..n` value range and `O(1)`-space constraint invite it.

---

### Subarray Sum Equals K (LC 560) — Medium

- **Pattern identification:** Prefix Sum (§1.3) combined with Hash Map Lookups (§1.1) — see the full walkthrough in `03-guided-solutions.md`.
- **Recognition clues:** "count contiguous subarrays summing to k" (a *count*, not just "does one exist") over an array that can include negative numbers rules out a sliding window (§3.2), which only works cleanly on non-negative values.
- **Step-by-step reasoning:** maintain a running prefix sum and a hash map counting how many times each prefix-sum value has occurred so far. At each step, the number of valid subarrays *ending here* equals the number of earlier prefix sums equal to `current running sum - k` — because those are exactly the positions where the subarray between them and here would sum to `k`.
- **Complexity:** Time `O(n)`, Space `O(n)`.
- python:
```python
from collections import defaultdict

def subarray_sum(nums: list[int], k: int) -> int:
    prefix_counts = defaultdict(int)
    prefix_counts[0] = 1
    running_sum = 0
    count = 0

    for num in nums:
        running_sum += num
        count += prefix_counts[running_sum - k]
        prefix_counts[running_sum] += 1

    return count
```
- Common mistakes: forgetting to seed `prefix_counts[0] = 1` before the loop, which silently undercounts any subarray that starts at index 0 and sums exactly to `k`; trying to use a two-pointer/sliding-window approach, which is only valid when all numbers are non-negative (this problem allows negatives).
- Alternative approaches: a brute-force double loop checking every subarray's sum directly is `O(n²)` and a reasonable first attempt before optimizing to the prefix-sum + hash-map approach above.

---

### First Missing Positive (LC 41) — Hard

- **Pattern identification:** Cyclic Sort (§1.5), full in-place placement pass.
- **Recognition clues:** "smallest missing positive integer" with explicit `O(n)` time and `O(1)` space requirements is the textbook cyclic-sort setup — a hash set (§1.2) would solve it easily but violates the space constraint.
- **Step-by-step reasoning:** the answer must be somewhere in the range `1..n+1` (if all of `1..n` are present, the answer is `n+1`; otherwise it's the first gap). Run a cyclic-sort placement pass, swapping each in-range value to its "home" index (`value - 1`) until every placeable value is placed, ignoring values outside `1..n` (they can never be the answer). Then scan once: the first index `i` where `nums[i] != i + 1` reveals the answer as `i + 1`; if every index matches, the answer is `n + 1`.
- **Complexity:** Time `O(n)` (amortized, per the swap-bound argument in §1.5), Space `O(1)` extra.
- python:
```python
def first_missing_positive(nums: list[int]) -> int:
    n = len(nums)

    i = 0
    while i < n:
        correct_index = nums[i] - 1
        if 0 <= correct_index < n and nums[i] != nums[correct_index]:
            nums[i], nums[correct_index] = nums[correct_index], nums[i]
        else:
            i += 1

    for i in range(n):
        if nums[i] != i + 1:
            return i + 1

    return n + 1
```
- Common mistakes: forgetting the `nums[i] != nums[correct_index]` check in the swap condition, which causes an infinite loop when a value's home already holds an identical duplicate value (swapping would just repeat forever); using a hash set for an easy `O(n)` time, `O(n)` space solution without recognizing that the problem's constraints specifically ask for `O(1)` space, which only the cyclic-sort approach achieves.
- Alternative approaches: a hash set of all values, followed by scanning `1, 2, 3, ...` and checking membership until a gap is found, is a simple `O(n)` time / `O(n)` space solution — correct, but doesn't meet the stricter space bound this problem is specifically testing.

---

<!-- nav:bottom -->
**◀ Previous:** [Arrays & Hashing — Practice](04-practice.md) · **Next ▶:** [Two Pointers — Basics](../02-two-pointers/01-basics.md)
