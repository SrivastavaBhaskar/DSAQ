[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Sliding Window — Pattern](02-pattern.md) · **Next ▶:** [Sliding Window — Practice](04-practice.md)

## 3. Sliding Window

Each entry below ends with a short **Sketch** — enough code to see the shape of the idea, not a full annotated walkthrough (that's what `05-practice-solutions.md` is for).

---

### Best Time to Buy and Sell Stock (LC 121)

- **Why this problem matters:** it's a gentle, disguised sliding window — "buy low, sell high, one transaction" is really "track the minimum seen so far, and the best gap from it."
- **Which new idea it introduces:** a window that only ever grows on the right, where `left` conceptually represents "the best buy day so far," updated whenever a new minimum is found, rather than shrinking via a `while` loop.
- **What to focus on while reading the solution:** notice this doesn't use the classic two-pointer `while` shrink loop at all — it's a single pass tracking a running minimum and a running best profit, a simpler cousin of the general pattern.
- **Key takeaway:** not every "window" problem needs an explicit shrink loop; sometimes tracking one running extreme value is the whole window.
- **Common mistakes:** trying every pair of buy/sell days (`O(n²)`) instead of recognizing that only the minimum price *before* the current day ever matters.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def max_profit(prices: list[int]) -> int:
    min_price = prices[0]
    best_profit = 0
    for price in prices[1:]:
        min_price = min(min_price, price)
        best_profit = max(best_profit, price - min_price)
    return best_profit
```

---

### Longest Substring Without Repeating Characters (LC 3)

- **Why this problem matters:** it's the canonical dynamic-window problem — the condition ("no repeats") is checked with a set/map, and the window shrinks exactly until it's valid again.
- **Which new idea it introduces:** using a hash set (or map from character to its last seen index) as the window's "state," and shrinking from the left until the just-added character is no longer duplicated.
- **What to focus on while reading the solution:** compare the "shrink one at a time in a while loop" version against the "jump left directly using last-seen-index" optimization — both are `O(n)`, but the second avoids a nested loop entirely.
- **Key takeaway:** when the window's validity condition is "no duplicates," a map from character → last index lets you jump `left` forward directly instead of incrementing it one step at a time.
- **Common mistakes:** forgetting that when jumping `left` via a last-seen-index map, you must not move `left` *backward* — always take `max(left, last_seen[char] + 1)`.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def length_of_longest_substring(s: str) -> int:
    last_seen = {}
    left = 0
    best = 0
    for right, char in enumerate(s):
        if char in last_seen and last_seen[char] >= left:
            left = last_seen[char] + 1     # jump left directly, never backward
        last_seen[char] = right
        best = max(best, right - left + 1)
    return best
```

---

### Longest Repeating Character Replacement (LC 424)

- **Why this problem matters:** it introduces windows whose validity condition depends on a *derived* quantity (window length minus the count of the most frequent character) rather than a simple duplicate check.
- **Which new idea it introduces:** the validity condition `(window length - max frequency in window) <= k` — meaning "the window is valid if at most k characters need to change to make it uniform."
- **What to focus on while reading the solution:** notice the clever simplification where the window is allowed to *not shrink* even when the tracked max frequency becomes stale — the window's length only ever grows or stays the same, because a shorter valid window can never beat a longer one once you've already achieved a given max frequency.
- **Key takeaway:** the validity check doesn't have to be a hard boolean on raw window contents — it can be a formula over aggregated state (counts, a running max) that's cheap to maintain incrementally.
- **Common mistakes:** trying to keep `max_frequency` perfectly accurate after every shrink (expensive); the standard trick lets it go stale since it can only ever cause the window to be reported as one shorter than truly optimal at worst, which doesn't affect the final answer.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
from collections import defaultdict

def character_replacement(s: str, k: int) -> int:
    counts = defaultdict(int)
    left = 0
    max_freq = 0
    best = 0
    for right, char in enumerate(s):
        counts[char] += 1
        max_freq = max(max_freq, counts[char])
        if (right - left + 1) - max_freq > k:
            counts[s[left]] -= 1
            left += 1
        best = max(best, right - left + 1)
    return best
```

---

### Minimum Window Substring (LC 76)

- **Why this problem matters:** it's the hardest and most complete sliding-window problem in the standard set — a "shortest window satisfying a condition" problem with a multi-character frequency requirement.
- **Which new idea it introduces:** tracking *how many distinct required characters currently have their full required count* (a single integer, `formed`), instead of comparing entire frequency maps on every step, which would be too slow.
- **What to focus on while reading the solution:** the shrink loop here runs *while the window is valid*, trying to make it smaller, which is the mirror image of the "shrink while invalid" shape used for longest-window problems.
- **Key takeaway:** "shortest window satisfying X" flips the shrink condition compared to "longest window satisfying X" — shrink while valid, not while invalid, and record the best window right before it becomes invalid again.
- **Common mistakes:** comparing two full frequency dictionaries for equality on every step (correct but slow); the `formed == required` integer-counter trick keeps each step `O(1)`.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
from collections import Counter, defaultdict

def min_window(s: str, t: str) -> str:
    required = Counter(t)
    window_counts = defaultdict(int)
    formed, needed = 0, len(required)
    left = 0
    best_len, best_left = float("inf"), 0

    for right, char in enumerate(s):
        window_counts[char] += 1
        if char in required and window_counts[char] == required[char]:
            formed += 1
        while formed == needed:
            if right - left + 1 < best_len:
                best_len, best_left = right - left + 1, left
            window_counts[s[left]] -= 1
            if s[left] in required and window_counts[s[left]] < required[s[left]]:
                formed -= 1
            left += 1

    return "" if best_len == float("inf") else s[best_left:best_left + best_len]
```

---

### Fruit Into Baskets (LC 904)

- **Why this problem matters:** it's the cleanest "at most K distinct" dynamic-window problem — the fruit-basket framing is a disguise for "longest sub-array with at most 2 distinct values," a shape that generalizes directly to "at most K."
- **Which new idea it introduces:** using a frequency map's *size* (`len(counts)`, i.e. how many distinct keys currently have a non-zero count) as the validity condition, rather than a sum or a single max-frequency value.
- **What to focus on while reading the solution:** notice the shrink loop's exit condition is `len(counts) <= 2`, not a comparison against a running number — the "state" being tracked is fundamentally "which distinct keys are currently present," and the map's key count directly answers that.
- **Key takeaway:** "at most K distinct" is one of the most common dynamic-window validity conditions after simple sums — recognize it by the phrase "distinct" or "different types," and reach for a frequency map sized by its key count.
- **Common mistakes:** deleting a key from the map only when its count reaches exactly 0 is required — forgetting this leaves stale zero-count keys inflating `len(counts)` and reports the window as invalid when it's actually fine.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
from collections import defaultdict

def total_fruit(fruits: list[int]) -> int:
    counts = defaultdict(int)
    left = 0
    best = 0
    for right, fruit in enumerate(fruits):
        counts[fruit] += 1
        while len(counts) > 2:
            counts[fruits[left]] -= 1
            if counts[fruits[left]] == 0:
                del counts[fruits[left]]     # must remove, not just leave at 0
            left += 1
        best = max(best, right - left + 1)
    return best
```

---

### Max Consecutive Ones III (LC 1004)

- **Why this problem matters:** it's the "flip at most K zeros" variant, and a near-mirror of Longest Repeating Character Replacement's `(window length - max frequency) <= k` shape, but simplified to a binary (0/1) alphabet.
- **Which new idea it introduces:** the validity condition simplifies to "count of zeros in the window `<= k`," since with only two possible values, tracking "how many of the minority value are present" is enough — no need for a full frequency map.
- **What to focus on while reading the solution:** compare this problem's single-counter validity check against Longest Repeating Character Replacement's max-frequency-based one — both express "at most k characters need to change," but the binary alphabet here lets the state collapse to one integer instead of a map.
- **Key takeaway:** always look for ways a general technique (frequency-map-based validity) simplifies when the problem's alphabet or value space is small or binary — the underlying pattern doesn't change, but the implementation gets leaner.
- **Common mistakes:** shrinking the window down to *zero* zeros instead of *at most k* zeros, which under-counts the answer; forgetting the window never needs to shrink smaller than the best length already found (same non-shrinking-length argument as Longest Repeating Character Replacement).
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def longest_ones(nums: list[int], k: int) -> int:
    left = 0
    zero_count = 0
    best = 0
    for right, num in enumerate(nums):
        if num == 0:
            zero_count += 1
        while zero_count > k:
            if nums[left] == 0:
                zero_count -= 1
            left += 1
        best = max(best, right - left + 1)
    return best
```

---

<!-- nav:bottom -->
**◀ Previous:** [Sliding Window — Pattern](02-pattern.md) · **Next ▶:** [Sliding Window — Practice](04-practice.md)
