[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Sliding Window — Practice](04-practice.md) · **Next ▶:** [Stack — Basics](../04-stack/01-basics.md)

## 3. Sliding Window

---

### Longest Repeating Character Replacement (LC 424) — Medium

- **Pattern identification:** Dynamic Window (§3.2), validity via derived formula.
- **Recognition clues:** "longest substring achievable with at most k replacements" is exactly the `(window length - max frequency) <= k` shape.
- **Step-by-step reasoning:** grow the window, tracking a frequency count and the max frequency seen in the current window. If `window length - max frequency > k`, too many characters would need changing, so shrink from the left by one. The window length never needs to shrink below the best already found, so `best` can simply track the largest window length ever reached.
- **Complexity:** Time `O(n)`, Space `O(1)` (26-letter alphabet).
- python:
```python
from collections import defaultdict

def character_replacement(s: str, k: int) -> int:
    counts = defaultdict(int)
    left = 0
    max_freq = 0
    best = 0

    for right in range(len(s)):
        counts[s[right]] += 1
        max_freq = max(max_freq, counts[s[right]])

        window_len = right - left + 1
        if window_len - max_freq > k:
            counts[s[left]] -= 1
            left += 1

        best = max(best, right - left + 1)

    return best
```
- Common mistakes: decrementing `max_freq` when shrinking (unnecessary — a stale, too-large `max_freq` never causes an incorrect *longer* answer, only a potentially missed shrink, which is fine since window length is monotonically non-decreasing here).
- Alternative approaches: fixing the "majority character" and doing 26 separate passes (one per letter) also works but is asymptotically worse for no benefit.

---

### Permutation in String (LC 567) — Medium

- **Pattern identification:** Fixed-Size Window (§3.1), comparing frequency signatures.
- **Recognition clues:** "does a permutation of s1 exist as a substring of s2" means "does any fixed-size window of length `len(s1)` in s2 have the same character counts as s1?"
- **Step-by-step reasoning:** build a frequency count of `s1`. Slide a window of size `len(s1)` across `s2`, maintaining that window's frequency count incrementally (add the new right character, remove the character leaving on the left). At each position, compare the window's counts to `s1`'s counts.
- **Complexity:** Time `O(n)` where `n = len(s2)` (comparing fixed-size, 26-entry count arrays is `O(1)`), Space `O(1)`.
- python:
```python
from collections import Counter

def check_inclusion(s1: str, s2: str) -> bool:
    if len(s1) > len(s2):
        return False

    need = Counter(s1)
    window = Counter(s2[:len(s1)])
    if window == need:
        return True

    for right in range(len(s1), len(s2)):
        window[s2[right]] += 1
        left_char = s2[right - len(s1)]
        window[left_char] -= 1
        if window[left_char] == 0:
            del window[left_char]          # keep Counter equality meaningful
        if window == need:
            return True

    return False
```
- Common mistakes: comparing `Counter` objects that still contain zero-count entries — Python's `Counter` equality treats a missing key and a zero-count key as different unless zero entries are pruned, so they must be deleted, not just set to 0.
- Alternative approaches: track a single integer `matches` (how many of the 26 letters currently have equal counts in window vs. need) to avoid dictionary-equality comparisons altogether, trading a little code complexity for a guaranteed `O(1)` per-step check.

---

### Minimum Window Substring (LC 76) — Hard

- **Pattern identification:** Dynamic Window (§3.2), shortest-window variant (shrink while valid).
- **Recognition clues:** "smallest substring containing every character of t" is the textbook shortest-window-satisfying-a-condition problem.
- **Step-by-step reasoning:** build a required-count map from `t`. Grow the window with `right`, updating counts and a `formed` counter (how many distinct required characters currently meet their required count). Once `formed == len(required)`, the window is valid — greedily shrink from the left, updating `best` whenever a smaller valid window is found, until the window becomes invalid again, then resume growing.
- **Complexity:** Time `O(n + m)` where `n = len(s)`, `m = len(t)`, Space `O(m)` for the required-count map.
- python:
```python
from collections import Counter, defaultdict

def min_window(s: str, t: str) -> str:
    if not s or not t:
        return ""

    required = Counter(t)
    window_counts = defaultdict(int)
    formed = 0
    needed = len(required)

    left = 0
    best_len, best_left = float("inf"), 0

    for right, char in enumerate(s):
        window_counts[char] += 1
        if char in required and window_counts[char] == required[char]:
            formed += 1

        while formed == needed:
            if right - left + 1 < best_len:
                best_len, best_left = right - left + 1, left

            left_char = s[left]
            window_counts[left_char] -= 1
            if left_char in required and window_counts[left_char] < required[left_char]:
                formed -= 1
            left += 1

    return "" if best_len == float("inf") else s[best_left:best_left + best_len]
```
- Common mistakes: comparing entire dictionaries to check "is the window valid" on every step (correct but slow); the `formed`/`needed` integer trick keeps each check `O(1)`.
- Alternative approaches: a variant that only re-scans characters actually present in `t` (filtering `s` down first) speeds up the practical runtime for long strings with a small target alphabet, without changing the asymptotic complexity.

---

### Sliding Window Maximum (LC 239) — Hard

- **Pattern identification:** Fixed-Size Window (§3.1) combined with Monotonic Deque for Window Extremes (§3.3).
- **Recognition clues:** "maximum of every fixed-size window" with an `O(n)` expectation rules out recomputing the max per window (`O(n * k)`) or a heap without lazy deletion (`O(n log k)` — valid but not the optimal `O(n)`).
- **Step-by-step reasoning:** maintain a deque of *indices* whose corresponding values are in strictly decreasing order from front to back. Before adding a new index, pop from the back any indices whose values are less than the new value (they can never be the max again while the new value is in the window). Pop from the front any index that has fallen outside the window. The front of the deque is always the current window's maximum.
- **Complexity:** Time `O(n)` — each index is pushed and popped from the deque at most once, Space `O(k)`.
- python:
```python
from collections import deque

def max_sliding_window(nums: list[int], k: int) -> list[int]:
    dq = deque()   # stores indices, values in decreasing order
    result = []

    for i, num in enumerate(nums):
        while dq and nums[dq[-1]] < num:
            dq.pop()                       # remove smaller values, they're useless now
        dq.append(i)

        if dq[0] <= i - k:
            dq.popleft()                   # index fell out of the window

        if i >= k - 1:
            result.append(nums[dq[0]])

    return result
```
- Common mistakes: storing values instead of indices in the deque, which makes it impossible to tell when the front value has fallen outside the window; using `<=` instead of `<` when popping from the back (using `<=` is also correct here since it just removes equal duplicates earlier, but be deliberate about which you choose and why).
- Alternative approaches: a max-heap of `(value, index)` pairs works in `O(n log n)` with lazy deletion of out-of-window entries, simpler to reason about but asymptotically worse than the deque.

---

### Minimum Size Subarray Sum (LC 209) — Medium

- **Pattern identification:** Dynamic / Variable-Size Window (§3.2), shortest-window variant (shrink while valid).
- **Recognition clues:** "shortest subarray with sum at least target," over non-negative integers, is the shortest-window-satisfying-a-condition shape — the mirror image of the "longest window" template.
- **Step-by-step reasoning:** grow the window by adding `nums[right]` to a running sum. The moment the sum is `>= target`, the window is valid — greedily shrink from the left, recording the window length at each valid step, until the sum drops back below target.
- **Complexity:** Time `O(n)`, Space `O(1)`.
- python:
```python
def min_subarray_len(target: int, nums: list[int]) -> int:
    left = 0
    total = 0
    best = float("inf")

    for right, num in enumerate(nums):
        total += num
        while total >= target:
            best = min(best, right - left + 1)
            total -= nums[left]
            left += 1

    return best if best != float("inf") else 0
```
- Common mistakes: shrinking with `if` instead of `while`, which only shrinks by one element per outer iteration instead of shrinking as much as possible while still valid — this still produces a correct final answer eventually but does unnecessary extra outer-loop iterations; forgetting the `nums` values must be non-negative for this "grow, then shrink while valid" logic to be correct (negative numbers would break the monotonic relationship between window size and sum).
- Alternative approaches: since the array only has non-negative numbers, a Prefix Sum (`01-arrays-and-hashing` §1.3) combined with binary search (`05-binary-search`) also solves this in `O(n log n)` — asymptotically worse than the `O(n)` sliding window, but a reasonable fallback if the non-negative assumption didn't hold and a different monotonic structure needed to be exploited instead.

---

### Repeated DNA Sequences (LC 187) — Medium

- **Pattern identification:** Fixed-Size Window (§3.1) combined with Hash Set Membership (`01-arrays-and-hashing` §1.2).
- **Recognition clues:** "all 10-letter sequences that occur more than once" is a fixed-size window (length 10) paired with a frequency/membership check — the window mechanic here is really just an efficient way to enumerate every length-10 substring.
- **Step-by-step reasoning:** slide a window of size 10 across the string using a simple index (Python string slicing makes each window a cheap `O(10)` operation, not something that needs incremental add/remove logic here since the "state" is the substring itself, not an aggregate like a sum). Track every window seen in a `set`; the moment a window is seen a *second* time, add it to the results (guarding against adding it a third, fourth, etc. time with a second set).
- **Complexity:** Time `O(n)` (each 10-character slice/hash is `O(1)` relative to `n`), Space `O(n)`.
- python:
```python
def find_repeated_dna_sequences(s: str) -> list[str]:
    seen = set()
    repeated = set()

    for i in range(len(s) - 9):
        window = s[i:i + 10]
        if window in seen:
            repeated.add(window)
        else:
            seen.add(window)

    return list(repeated)
```
- Common mistakes: appending to the result list directly without a second `repeated` set to dedupe, which would list the same sequence multiple times if it occurs three or more times; forgetting the loop bound `len(s) - 9` (not `len(s) - 10`), since `range` is already exclusive of its endpoint.
- Alternative approaches: encoding each 4-letter-alphabet 10-character window into a single integer via bit manipulation (`17-bit-manipulation`, 2 bits per DNA base) avoids hashing full strings and is a common follow-up optimization for very large inputs.

---

### Frequency of the Most Frequent Element (LC 1838) — Medium

- **Pattern identification:** Dynamic / Variable-Size Window (§3.2) over a *sorted* array, with a derived-formula validity condition (similar in spirit to Longest Repeating Character Replacement).
- **Recognition clues:** "maximum achievable frequency after at most k increments" — since only *increasing* values is allowed, sorting first means every window's target is always its own largest (rightmost) element, turning this into a window-cost-tracking problem.
- **Step-by-step reasoning:** sort the array. For a window `[left, right]`, the cost to make every element equal to `nums[right]` (the largest in the window) is `nums[right] * window_length - window_sum`. Grow the window with `right`, maintaining a running `window_sum`; whenever the cost exceeds `k`, shrink from the left. The window length at every valid step is a candidate for the answer.
- **Complexity:** Time `O(n log n)` for the sort, Space `O(1)` extra.
- python:
```python
def max_frequency(nums: list[int], k: int) -> int:
    nums.sort()
    left = 0
    window_sum = 0
    best = 1

    for right, num in enumerate(nums):
        window_sum += num
        # cost to raise every element in [left, right] up to nums[right]:
        while num * (right - left + 1) - window_sum > k:
            window_sum -= nums[left]
            left += 1
        best = max(best, right - left + 1)

    return best
```
- Common mistakes: forgetting to sort first — the "target is always the window's rightmost element" simplification only holds once the array is sorted; recomputing `nums[right] * window_length - window_sum` from scratch each time it's needed instead of maintaining `window_sum` incrementally, which would reintroduce an `O(n)` factor per step.
- Alternative approaches: a direct simulation trying every possible target value and binary-searching for the widest valid window around it is more complex and strictly no better than the sorted sliding-window approach above.

---

### Grumpy Bookstore Owner (LC 1052) — Medium

- **Pattern identification:** Fixed-Size Window (§3.1), maximizing a "bonus" gained by covering the right window with the fixed-size suppression period.
- **Recognition clues:** "the owner can suppress grumpiness for a window of X consecutive minutes" is exactly a fixed-size window sliding to find the position that recovers the most otherwise-lost customers.
- **Step-by-step reasoning:** first, count every customer who is satisfied *regardless* of the suppression window (i.e. on minutes where the owner isn't grumpy) — this is a fixed baseline. Then, separately, use a fixed-size window of length `minutes` to find the maximum number of *additional* customers recoverable by suppressing grumpiness during that window (only customers arriving during grumpy minutes inside the window count as "recovered"). The answer is the baseline plus the best window's recovery.
- **Complexity:** Time `O(n)`, Space `O(1)`.
- python:
```python
def max_satisfied(customers: list[int], grumpy: list[int], minutes: int) -> int:
    baseline = sum(c for c, g in zip(customers, grumpy) if g == 0)

    window_bonus = sum(c for c, g in zip(customers[:minutes], grumpy[:minutes]) if g == 1)
    best_bonus = window_bonus

    for right in range(minutes, len(customers)):
        if grumpy[right] == 1:
            window_bonus += customers[right]
        left = right - minutes
        if grumpy[left] == 1:
            window_bonus -= customers[left]
        best_bonus = max(best_bonus, window_bonus)

    return baseline + best_bonus
```
- Common mistakes: forgetting to separate the "always satisfied" baseline from the "recoverable during the suppression window" bonus, and instead trying to track total satisfied customers directly inside the sliding window — mixing the two makes the window's add/remove logic far more error-prone than necessary.
- Alternative approaches: none simpler — this baseline-plus-fixed-window-bonus decomposition is the standard, cleanest approach.

---

---

<!-- nav:bottom -->
**◀ Previous:** [Sliding Window — Practice](04-practice.md) · **Next ▶:** [Stack — Basics](../04-stack/01-basics.md)
