[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Two Pointers — Practice Solutions](../02-two-pointers/05-practice-solutions.md) · **Next ▶:** [Sliding Window — Pattern](02-pattern.md)

# Basics — Sliding Window

## Where this fits

1. **`01-basics.md`** (this file) — the Python knowledge this topic needs.
2. **`02-pattern.md`** — the general technique.
3. **`03-guided-solutions.md`** — classic problems, explained.
4. **`04-practice.md`** — problems with no hints.
5. **`05-practice-solutions.md`** — the answer key.

## Before you start

> Sliding Window is a specialized descendant of [`02-two-pointers`](../02-two-pointers/01-basics.md) — both pointers move in the same direction, but here they define the boundaries of a contiguous sub-range ("the window") rather than searching from both ends. Make sure fast/slow same-direction two pointers (§2.2 in that folder) already feels comfortable.

## A window is just two indices and what's between them

```python
nums = [2, 1, 5, 1, 3, 2]
left = 0
for right in range(len(nums)):
    window = nums[left:right + 1]
    print(window)
```

```
[2]
[2, 1]
[2, 1, 5]
[2, 1, 5, 1]
[2, 1, 5, 1, 3]
[2, 1, 5, 1, 3, 2]
```

Right now `left` never moves, so the window only grows. The pattern becomes useful once `left` moves too — shrinking the window from the front when some condition is violated.

## Growing and shrinking

```python
def longest_window_under_sum(nums: list[int], max_sum: int) -> int:
    left = 0
    window_sum = 0
    best = 0

    for right in range(len(nums)):
        window_sum += nums[right]              # grow: include nums[right]

        while window_sum > max_sum:            # shrink while invalid
            window_sum -= nums[left]
            left += 1

        best = max(best, right - left + 1)      # window is valid here

    return best

print(longest_window_under_sum([2, 1, 5, 1, 3, 2], 8))  # => 3  ([1,5,1] or [5,1,3])
```

Notice the shape: an outer loop that only ever moves `right` forward (grow), and an inner `while` loop that moves `left` forward whenever the window becomes invalid (shrink). Both pointers only ever move forward — neither resets — which is exactly why the total work stays `O(n)` even though there's a loop inside a loop.

## Tracing it by hand: why the nested loop is still `O(n)`

Trace `longest_window_under_sum([2, 1, 5, 1, 3, 2], 8)` step by step:

| `right` | `nums[right]` | `window_sum` after grow | shrink? | `left` after shrink | `window_sum` after shrink | window | `best` |
|---|---|---|---|---|---|---|---|
| 0 | 2 | 2 | no | 0 | 2 | `[2]` | 1 |
| 1 | 1 | 3 | no | 0 | 3 | `[2,1]` | 2 |
| 2 | 5 | 8 | no | 0 | 8 | `[2,1,5]` | 3 |
| 3 | 1 | 9 | yes (`9 > 8`) | 1 | 7 | `[1,5,1]` | 3 |
| 4 | 3 | 10 | yes (`10 > 8`) | 2 | 6 | `[5,1,3]` | 3 |
| 5 | 2 | 8 | no | 2 | 8 | `[5,1,3,2]` | **4** |

Even though there's a `while` loop nested inside the `for` loop, `left` only ever moves *forward* — across the entire run, `left` advances from `0` to at most `n`, the same as `right`. Add those two pointers' total movement together and you get at most `2n` steps overall, not `n * n`. This "each pointer only ever moves forward, never resets" argument is the reason sliding window is `O(n)` and not `O(n²)`, and it's worth being able to restate confidently — it's the single most common question asked about this pattern's complexity.

## Tracking window state incrementally

The efficiency of sliding window comes from **updating** state as the window changes, rather than recomputing it from scratch each time. Above, `window_sum` is adjusted by adding/subtracting single elements instead of calling `sum(window)` every iteration. The same idea applies to a frequency `dict` tracking characters in a window — increment on grow, decrement on shrink.

```python
from collections import defaultdict

def window_char_counts(s: str) -> None:
    left = 0
    counts = defaultdict(int)
    for right in range(len(s)):
        counts[s[right]] += 1          # grow: add the new character
        # ... check some condition on counts here ...
        if right - left + 1 > 3:
            counts[s[left]] -= 1       # shrink: remove the old character
            left += 1
```

## A complete fixed-size window example

When the window size is a fixed constant `k` (instead of growing/shrinking based on a condition), the loop is even simpler — there's no `while` needed at all, since sliding forward by one position always means "add one new element, remove exactly one old element":

```python
def max_fixed_window_sum(nums: list[int], k: int) -> int:
    window_sum = sum(nums[:k])     # the first window, computed directly
    best = window_sum

    for right in range(k, len(nums)):
        window_sum += nums[right]           # add the new element entering the window
        window_sum -= nums[right - k]       # remove the element leaving the window
        best = max(best, window_sum)

    return best

print(max_fixed_window_sum([2, 1, 5, 1, 3, 2], 3))  # => 9  (the window [5, 1, 3])
```

`nums[right - k]` is always exactly the element that's about to fall outside a window of size `k` ending at `right` — worth pausing on until that indexing feels automatic, since it's the one place this pattern most commonly produces an off-by-one bug.

## Try it yourself

- Modify `longest_window_under_sum` to track the *shortest* window whose sum is at least a target (instead of longest under a max).
- Write a loop that slides a fixed-size window of length 3 across a list and prints the sum of each window, then check your output against `max_fixed_window_sum`.
- Trace through `window_char_counts("abcabc")` by hand and write down what `counts` looks like after each step.
- By hand, add up the total number of times `left` and `right` move across the full trace table above — confirm the total is at most `2 * len(nums)`.

## ✅ You're ready when you can…

- [ ] Write a loop where `right` grows the window every iteration and `left` shrinks it inside a nested `while`.
- [ ] Explain, using the "each pointer only ever moves forward" argument, why total pointer movement stays `O(n)` even with a loop nested inside a loop.
- [ ] Update a running sum or frequency count incrementally instead of recomputing it each iteration.
- [ ] Distinguish a fixed-size window (right - left + 1 is constant) from a dynamic-size window (grows/shrinks based on a condition).
- [ ] Write a fixed-size window loop using the `nums[right] - nums[right - k]` add/remove idiom without off-by-one errors.

When those feel natural, move on to [`02-pattern.md`](02-pattern.md).

---

<!-- nav:bottom -->
**◀ Previous:** [Two Pointers — Practice Solutions](../02-two-pointers/05-practice-solutions.md) · **Next ▶:** [Sliding Window — Pattern](02-pattern.md)
