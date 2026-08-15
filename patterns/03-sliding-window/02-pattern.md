[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Sliding Window — Basics](01-basics.md) · **Next ▶:** [Sliding Window — Guided Solutions](03-guided-solutions.md)

## 3. Sliding Window

Sliding Window turns "check every contiguous sub-range" — naively `O(n²)` or `O(n³)` — into `O(n)` by maintaining a window's state incrementally as its boundaries move, instead of recomputing that state from scratch for every sub-range.

---

### 3.1 Fixed-Size Window

**Recognition clues**
- The problem gives you an explicit window length `k` (e.g. "every sub-array of size k").
- You need a value (sum, max, average, count) for every contiguous window of that fixed length.

**Intuition**
Since the window size never changes, sliding it forward by one position means adding exactly one new element and removing exactly one old element — a constant amount of work per step, regardless of `k`.

**Generic algorithm**
1. Compute the initial window's state (e.g. sum) for indices `[0, k-1]`.
2. Record/compare that state as your current best.
3. Slide forward: for each new `right` from `k` to `n-1`, add `nums[right]` and remove `nums[right - k]` from the running state.
4. Update your best after each slide.

**Python template**
```python
def max_fixed_window_sum(nums: list[int], k: int) -> int:
    window_sum = sum(nums[:k])
    best = window_sum

    for right in range(k, len(nums)):
        window_sum += nums[right] - nums[right - k]   # add new, remove old
        best = max(best, window_sum)

    return best
```

**Worked example**
Trace `max_fixed_window_sum([2, 1, 5, 1, 3, 2], 3)`:

| step | window | `window_sum` | `best` |
|---|---|---|---|
| initial | `[2, 1, 5]` (indices 0-2) | `2+1+5=8` | 8 |
| `right=3` | `[1, 5, 1]` | `8 + nums[3] - nums[0] = 8 + 1 - 2 = 7` | 8 |
| `right=4` | `[5, 1, 3]` | `7 + nums[4] - nums[1] = 7 + 3 - 1 = 9` | **9** |
| `right=5` | `[1, 3, 2]` | `9 + nums[5] - nums[2] = 9 + 2 - 5 = 6` | 9 |

Each slide does exactly one addition and one subtraction — the window's sum is never recomputed from scratch, which is what keeps each step `O(1)` regardless of how large `k` is.

**Time complexity** `O(n)`.
**Space complexity** `O(1)` extra (or `O(k)`/`O(alphabet)` if tracking a frequency map instead of a single number).

**Common mistakes**
- Recomputing `sum(window)` from scratch on every slide instead of adjusting incrementally — this silently reintroduces `O(n * k)` time.
- Off-by-one errors on the "remove" index — it's `right - k`, not `right - k + 1` or `left`.

**Variations**
- Tracking a frequency `dict` instead of a sum, for character-based fixed windows (e.g. "does this window contain the same letters as another string?").
- Maintaining a max/min over the window with a monotonic deque — see [3.3 Monotonic Deque for Window Extremes](#33-monotonic-deque-for-window-extremes).

**Related patterns**
- [3.2 Dynamic / Variable-Size Window](#32-dynamic--variable-size-window)
- [3.3 Monotonic Deque for Window Extremes](#33-monotonic-deque-for-window-extremes)

---

### 3.2 Dynamic / Variable-Size Window

**Recognition clues**
- The problem asks for the longest or shortest contiguous sub-range satisfying some condition, with no fixed length given.
- The condition can be checked incrementally (e.g. "at most K distinct characters," "sum at least target," "no repeating characters").

**Intuition**
Grow the window by moving `right` forward until the condition breaks (or, for "shortest" problems, until it's satisfied); then shrink from `left` until it's valid again (or, for "shortest," until it just barely breaks). Because both pointers only ever move forward and never reset, the total movement across the whole run is bounded by `2n`, giving `O(n)` overall — even though there's a `while` loop nested inside a `for` loop.

**Generic algorithm**
1. Set `left = 0` and initialize whatever running state the condition needs (a sum, a frequency map, a count of distinct keys, etc.).
2. For each `right` from `0` to `n-1`: add `nums[right]`/`s[right]` into the running state.
3. While the window state violates the condition (for "longest" problems) — or, for "shortest" problems, while it satisfies the condition — remove `nums[left]`/`s[left]` from the state and advance `left`.
4. Update the best answer using the current window boundaries at the appropriate point (after the shrink loop for "longest"; inside/after satisfying the condition for "shortest").

**Python template**
```python
def longest_valid_window(nums: list[int], is_valid) -> int:
    left = 0
    best = 0
    state = {}  # whatever running state `is_valid` needs

    for right in range(len(nums)):
        # add nums[right] into state here

        while not is_valid(state):
            # remove nums[left] from state here
            left += 1

        best = max(best, right - left + 1)

    return best
```

**Worked example**
Trace `longest_valid_window` with `is_valid(state) := window_sum <= 8` on `[2, 1, 5, 1, 3, 2]` (this is exactly the `longest_window_under_sum` function from `01-basics.md`):

| `right` | after grow | valid? | shrink? | window after shrink | `best` |
|---|---|---|---|---|---|
| 0 | sum=2 | yes | no | `[2]` | 1 |
| 1 | sum=3 | yes | no | `[2,1]` | 2 |
| 2 | sum=8 | yes | no | `[2,1,5]` | 3 |
| 3 | sum=9 | no | yes → sum=7 | `[1,5,1]` | 3 |
| 4 | sum=10 | no | yes → sum=6 | `[5,1,3]` | 3 |
| 5 | sum=8 | yes | no | `[5,1,3,2]` | **4** |

Notice `left` only ever moves forward — it goes `0 → 0 → 0 → 1 → 2 → 2` across the run, never resetting, which is exactly the `O(n)` total-movement argument from `01-basics.md`.

**Time complexity** `O(n)` — each element is added to the window once and removed at most once.
**Space complexity** `O(k)` where `k` is the number of distinct keys tracked (often `O(1)` for a fixed alphabet, `O(n)` in the worst case).

**Common mistakes**
- Resetting `left` back to `0` on each new `right` instead of letting it only move forward — this reintroduces `O(n²)` behavior and defeats the entire point of the pattern.
- For "longest" problems, updating `best` *inside* the shrink loop instead of after it, which can record an invalid window.
- For "at most K" style conditions, confusing "at most K" with "exactly K" — "exactly K" is often solved as `atMost(K) - atMost(K - 1)`.

**Variations**
- Two-sided shrinking conditions for "shortest sub-array satisfying X" problems, where the window shrinks as much as possible *while still valid*, rather than only when invalid.
- Windows over two different collections at once (e.g. matching a window in one string against a frequency signature from another).

**Related patterns**
- [3.1 Fixed-Size Window](#31-fixed-size-window)
- `02-two-pointers` §2.2 Fast / Slow (Same Direction), the more general ancestor of this pattern.

---

### 3.3 Monotonic Deque for Window Extremes

**Recognition clues**
- You need the maximum (or minimum) value within every window as it slides, not just a sum or count.
- The window is fixed-size (§3.1) or dynamically sized, but recomputing the max by scanning the whole window on every slide would be too slow (`O(n * k)`).

**Intuition**
A plain running sum can be updated in `O(1)` by adding/subtracting the entering/leaving element — but a running *maximum* can't, because the max might be the element that just left, and there's no `O(1)` way to know the new max without looking at what remains. A monotonic deque solves this by only ever keeping candidates that could *still* become the max later: whenever a new, larger element arrives, every smaller element currently in the deque can be discarded immediately, since the new element is both more recent (will stay in the window longer) and larger (beats them on value too) — they can never win again.

**Generic algorithm**
1. Maintain a deque of *indices*, kept so that the values at those indices are in strictly decreasing order from front to back.
2. When a new index `right` arrives, pop from the **back** any indices whose values are less than `nums[right]` — they're now useless.
3. Push `right` onto the back.
4. Pop from the **front** any index that has fallen outside the current window (`index <= right - window_size`).
5. The front of the deque is always the current window's maximum.

**Python template**
```python
from collections import deque

def sliding_window_maximum(nums: list[int], k: int) -> list[int]:
    dq = deque()      # stores indices, values strictly decreasing front-to-back
    result = []

    for i, num in enumerate(nums):
        while dq and nums[dq[-1]] < num:
            dq.pop()                    # smaller values can never be the max again
        dq.append(i)

        if dq[0] <= i - k:
            dq.popleft()                # fell outside the window

        if i >= k - 1:
            result.append(nums[dq[0]])  # front of deque = current window's max

    return result
```

**Worked example**
Trace `sliding_window_maximum([1, 3, -1, -3, 5], k=3)`:

| `i` | `num` | pop from back (smaller values) | deque after push | pop from front (out of window)? | window max (once `i >= k-1`) |
|---|---|---|---|---|---|
| 0 | 1 | — | `[0]` | no | — |
| 1 | 3 | pop index 0 (`1 < 3`) | `[1]` | no | — |
| 2 | -1 | — | `[1, 2]` | no | `nums[1] = 3` |
| 3 | -3 | — | `[1, 2, 3]` | no | `nums[1] = 3` |
| 4 | 5 | pop 3, pop 2, pop 1 (all `< 5`) | `[4]` | no | `nums[4] = 5` |

The result is `[3, 3, 5]` — and notice the deque never grows larger than the window itself, since every index is pushed once and popped at most once across the whole run.

**Time complexity** `O(n)` — despite the nested `while`, each index is pushed and popped from the deque at most once (the same amortized argument as a monotonic stack).
**Space complexity** `O(k)` for the deque, in the worst case.

**Common mistakes**
- Using a regular `list` instead of `collections.deque` — popping from the *front* of a `list` is `O(n)`, which would quietly reintroduce quadratic behavior.
- Storing values instead of indices, which makes it impossible to detect when the front of the deque has fallen outside the current window.
- Forgetting the front-eviction check (`dq[0] <= i - k`), which lets a stale, out-of-window index linger and be incorrectly reported as the max.

**Variations**
- Minimum instead of maximum: keep the deque strictly *increasing* instead of decreasing, and pop from the back whenever a new, smaller element arrives.
- Combining with a dynamic (non-fixed) window when the "window" boundaries are determined by some other condition, not just a constant `k`.

**Related patterns**
- [3.1 Fixed-Size Window](#31-fixed-size-window)
- `04-stack` §4.2 Monotonic Stack, the single-ended (no eviction from the front) ancestor of this exact idea.

---

<!-- nav:bottom -->
**◀ Previous:** [Sliding Window — Basics](01-basics.md) · **Next ▶:** [Sliding Window — Guided Solutions](03-guided-solutions.md)
