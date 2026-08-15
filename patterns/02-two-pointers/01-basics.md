[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Arrays & Hashing — Practice Solutions](../01-arrays-and-hashing/05-practice-solutions.md) · **Next ▶:** [Two Pointers — Pattern](02-pattern.md)

# Basics — Two Pointers

## Where this fits

1. **`01-basics.md`** (this file) — the Python knowledge this topic needs.
2. **`02-pattern.md`** — the general technique.
3. **`03-guided-solutions.md`** — classic problems, explained.
4. **`04-practice.md`** — problems with no hints.
5. **`05-practice-solutions.md`** — the answer key.

## Before you start

> This builds directly on [`01-arrays-and-hashing`](../01-arrays-and-hashing/01-basics.md) — you should be comfortable indexing and slicing lists. If you haven't read [`00-foundations.md`](../00-foundations.md) yet, do that first for the `O(n)` vocabulary used throughout.

## Two variables tracking two positions

Everything in this topic comes down to keeping **two index variables** alive at once and moving them independently, instead of using a single loop variable.

```python
nums = [1, 3, 5, 7, 9]
left = 0
right = len(nums) - 1

while left < right:
    print(nums[left], nums[right])
    left += 1
    right -= 1
```

```
1 9
3 7
```

The loop stops the moment `left` and `right` meet or cross — that's the natural termination condition for two pointers moving toward each other.

## Moving pointers independently

The two indices don't have to move in lockstep. A common shape is: advance one pointer, and only sometimes advance the other, based on a condition.

```python
def count_pairs_summing_to(nums: list[int], target: int) -> int:
    left, right = 0, len(nums) - 1
    count = 0
    while left < right:
        total = nums[left] + nums[right]
        if total == target:
            count += 1
            left += 1
            right -= 1
        elif total < target:
            left += 1     # need a bigger sum, move the smaller side inward
        else:
            right -= 1    # need a smaller sum, move the larger side inward
    return count
```

This only works correctly when `nums` is **sorted** — the decision "move left or move right" depends on knowing which direction increases or decreases the sum, which requires order.

## Tracing it by hand: why this beats a nested loop

It's worth watching this run step by step to see *why* it's correct, not just that it is. Trace `count_pairs_summing_to([1, 2, 3, 4, 6], 6)`:

| `left` | `right` | `nums[left]` | `nums[right]` | `total` | comparison | action |
|---|---|---|---|---|---|---|
| 0 | 4 | 1 | 6 | 7 | `7 > 6` | move `right` left |
| 0 | 3 | 1 | 4 | 5 | `5 < 6` | move `left` right |
| 1 | 3 | 2 | 4 | 6 | match! | count it, move both |
| 2 | 2 | — | — | — | `left == right` | loop ends |

Only 3 comparisons were needed to check every relevant pair. A brute-force nested loop checking every pair of the 5 elements would make `5 * 4 / 2 = 10` comparisons — and the gap only grows as the list gets longer, since two pointers do `O(n)` total work while nested loops do `O(n²)`. The reason two pointers can skip so many comparisons safely is that each move throws away an entire category of pairs at once: moving `right` left after `total > target` rules out *every* pair involving that `right` value and anything to its left (they'd only make the sum bigger or the same), not just the one pair just checked.

## Two pointers moving the same direction

Pointers don't always start at opposite ends. Sometimes both start at the front and move at different speeds — one pointer scans ahead while the other only advances when a condition is met (useful for in-place array edits, or cycle detection on linked structures in `06-linked-list`).

```python
def remove_duplicates(nums: list[int]) -> int:
    if not nums:
        return 0
    slow = 0
    for fast in range(1, len(nums)):
        if nums[fast] != nums[slow]:
            slow += 1
            nums[slow] = nums[fast]
    return slow + 1   # new length of the de-duplicated prefix
```

Here `slow` marks the boundary of "cleaned up so far," and `fast` explores ahead of it.

## Two pointers on strings: the same idea, different data

Strings support indexing and slicing exactly like lists, so everything above transfers directly — checking whether a string reads the same forwards and backwards is opposite-ends two pointers with a character comparison instead of a sum:

```python
def is_palindrome(s: str) -> bool:
    left, right = 0, len(s) - 1
    while left < right:
        if s[left] != s[right]:
            return False
        left += 1
        right -= 1
    return True

print(is_palindrome("racecar"))   # => True
print(is_palindrome("hello"))     # => False
```

## Two pointers across two different sequences

So far both pointers have walked the *same* collection. A closely related shape uses one pointer per collection, walking two sequences side by side to check whether one is "contained in order" within the other:

```python
def is_subsequence(sub: str, full: str) -> bool:
    i = 0   # pointer into sub
    j = 0   # pointer into full
    while i < len(sub) and j < len(full):
        if sub[i] == full[j]:
            i += 1              # matched — advance both
        j += 1                  # always advance the "full" pointer
    return i == len(sub)        # did we match every character of sub?

print(is_subsequence("ace", "abcde"))   # => True  (a_c_e, in order)
print(is_subsequence("aec", "abcde"))   # => False (wrong order)
```

Notice `j` (the pointer into `full`) advances on *every* iteration, while `i` (the pointer into `sub`) only advances on a match — an asymmetric movement rule, but still just two independent index variables moving forward, never backward.

## Try it yourself

- Given a sorted list, use opposite-end pointers to check if it contains two numbers that sum to exactly 10.
- Modify the `count_pairs_summing_to` example to also handle negative numbers correctly (it already does — convince yourself why).
- Write a fast/slow loop that counts how many elements in a list are *not* equal to the element immediately before them.
- Trace `is_palindrome("level")` by hand, writing down `left` and `right` at each step.
- Modify `is_subsequence` to also return the matched indices in `full`, not just `True`/`False`.
- By hand, count how many comparisons a nested-loop brute force would need to check every pair in a 6-element list, and compare that to how many an opposite-ends two-pointer scan would need in the worst case.

## ✅ You're ready when you can…

- [ ] Maintain two index variables in a single `while` loop and move them independently.
- [ ] Explain why opposite-end two pointers require a sorted (or otherwise ordered) input.
- [ ] Distinguish "pointers starting at both ends, closing inward" from "pointers starting together, moving at different speeds."
- [ ] Write the loop termination condition for each shape without off-by-one errors.
- [ ] Explain, using a concrete example, why moving one pointer after a comparison safely eliminates more than just the one pair just checked.
- [ ] Apply opposite-ends two pointers to a string (not just a numeric list).
- [ ] Write a two-pointer loop where each pointer walks a *different* collection, with an asymmetric advance rule.

When those feel natural, move on to [`02-pattern.md`](02-pattern.md).

---

<!-- nav:bottom -->
**◀ Previous:** [Arrays & Hashing — Practice Solutions](../01-arrays-and-hashing/05-practice-solutions.md) · **Next ▶:** [Two Pointers — Pattern](02-pattern.md)
