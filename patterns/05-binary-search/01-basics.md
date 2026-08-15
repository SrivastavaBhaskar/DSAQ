[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Stack — Practice Solutions](../04-stack/05-practice-solutions.md) · **Next ▶:** [Binary Search — Pattern](02-pattern.md)

# Basics — Binary Search

## Where this fits

1. **`01-basics.md`** (this file) — the Python knowledge this topic needs.
2. **`02-pattern.md`** — the general technique.
3. **`03-guided-solutions.md`** — classic problems, explained.
4. **`04-practice.md`** — problems with no hints.
5. **`05-practice-solutions.md`** — the answer key.

## Before you start

> You already saw a first glimpse of binary search in [`00-foundations.md`](../00-foundations.md)'s `O(log n)` example — reread that if it's fuzzy. This topic turns that sketch into a reliable, reusable template.

## The halving loop

Binary search repeatedly cuts the space you're searching in half, using a `mid` point to decide which half to keep.

```python
def binary_search(nums: list[int], target: int) -> int:
    lo, hi = 0, len(nums) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            lo = mid + 1     # target must be to the right
        else:
            hi = mid - 1     # target must be to the left
    return -1

nums = [1, 3, 5, 7, 9, 11]
print(binary_search(nums, 7))   # => 3
print(binary_search(nums, 4))   # => -1
```

Two details matter every time you write this loop:

- The loop condition is `lo <= hi`, not `lo < hi` — using the wrong one skips checking the last remaining candidate.
- `mid = (lo + hi) // 2` uses integer (floor) division, so `mid` always lands on a valid index.

## Why it only works on sorted (or "sorted enough") data

Binary search's core move — "compare the middle, discard half" — is only valid when you can guarantee everything on one side of `mid` is definitely wrong. That guarantee comes from order: in a sorted array, if `nums[mid] < target`, every value to the left of `mid` is also less than `target`, so the entire left half can be discarded safely.

## Tracing it by hand

Trace `binary_search([1, 3, 5, 7, 9, 11], 9)`:

| `lo` | `hi` | `mid` | `nums[mid]` | comparison | action |
|---|---|---|---|---|---|
| 0 | 5 | 2 | 5 | `5 < 9` | `lo = 3` |
| 3 | 5 | 4 | 9 | match! | return `4` |

Only 2 comparisons were needed to find the target among 6 elements — a linear scan could need up to 6. Now trace a *miss*, `binary_search([1, 3, 5, 7, 9, 11], 4)`:

| `lo` | `hi` | `mid` | `nums[mid]` | comparison | action |
|---|---|---|---|---|---|
| 0 | 5 | 2 | 5 | `5 > 4` | `hi = 1` |
| 0 | 1 | 0 | 1 | `1 < 4` | `lo = 1` |
| 1 | 1 | 1 | 3 | `3 < 4` | `lo = 2` |
| 2 | 1 | — | — | `lo > hi` | loop ends, return `-1` |

Notice where the loop ends: `lo = 2` and `hi = 1`. If `4` *had* been in the array, it would belong right at index `2` — this is exactly what the next section's exercise asks you to exploit.

## What `lo` means when the search fails

When the loop ends without finding a match, `lo` has a precise meaning: it's the index where `target` *would* need to be inserted to keep the array sorted. This isn't a coincidence — every time `lo` advances (`lo = mid + 1`), it's because everything up to and including `mid` is confirmed too small; every time `hi` retreats (`hi = mid - 1`), it's because everything from `mid` onward is confirmed too large. By the time `lo > hi`, `lo` sits exactly on the boundary between "too small" and "too large" — which is precisely where the target belongs. Python's own `bisect` module (`bisect.bisect_left`) is built entirely around this fact, and you'll use it directly in later topics (e.g. `15-1d-dynamic-programming`'s Longest Increasing Subsequence).

## Try it yourself

- Trace `binary_search([2, 4, 6, 8, 10], 10)` by hand, writing down `lo`, `hi`, `mid` at each step.
- Modify `binary_search` to return the index where `target` *should* be inserted if it isn't found (hint: what does `lo` equal when the loop ends?), then check your answer against `bisect.bisect_left`.
- Write a loop that finds the smallest `x` such that `x * x >= 25`, searching over integers `0` to `25` with the same halving idea.
- Trace `binary_search([5], 5)` and `binary_search([], 5)` by hand — these single-element and empty-array edge cases are the ones most likely to expose an off-by-one bug.

## ✅ You're ready when you can…

- [ ] Write the binary search loop from memory, including the `lo <= hi` condition and the `mid + 1` / `mid - 1` updates.
- [ ] Explain why binary search requires sorted (or monotonic) data.
- [ ] Trace through the loop by hand and predict `lo`, `hi`, and `mid` at each step, for both a hit and a miss.
- [ ] Explain what `lo` (or `hi`) represents at the moment the loop ends, including why it equals the correct insertion point on a miss.

When those feel natural, move on to [`02-pattern.md`](02-pattern.md).

---

<!-- nav:bottom -->
**◀ Previous:** [Stack — Practice Solutions](../04-stack/05-practice-solutions.md) · **Next ▶:** [Binary Search — Pattern](02-pattern.md)
