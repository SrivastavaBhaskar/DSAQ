[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Backtracking — Practice Solutions](../10-backtracking/05-practice-solutions.md) · **Next ▶:** [Intervals — Pattern](02-pattern.md)

# Basics — Intervals

## Where this fits

1. **`01-basics.md`** (this file) — the Python knowledge this topic needs.
2. **`02-pattern.md`** — the general technique.
3. **`03-guided-solutions.md`** — classic problems, explained.
4. **`04-practice.md`** — problems with no hints.
5. **`05-practice-solutions.md`** — the answer key.

## Before you start

> The only new tool here is sorting with a custom key, layered on top of the list basics from [`01-arrays-and-hashing`](../01-arrays-and-hashing/01-basics.md). No new data structure is required.

## An interval is just a `[start, end]` pair

```python
intervals = [[1, 3], [2, 6], [8, 10], [15, 18]]
for start, end in intervals:
    print(f"starts at {start}, ends at {end}")
```

## Sorting with a custom key

By default, `sorted()` on a list of lists sorts by the first element, then the second, which happens to already be exactly what most interval problems need (sort by start time):

```python
intervals = [[8, 10], [1, 3], [2, 6]]
intervals.sort()   # sorts in place, by start (then end) automatically
print(intervals)   # => [[1, 3], [2, 6], [8, 10]]
```

When you need to sort by something else (like end time), pass a `key` function:

```python
intervals.sort(key=lambda interval: interval[1])   # sort by end time
print(intervals)   # => [[1, 3], [2, 6], [8, 10]]
```

## Checking whether two intervals overlap

Two intervals `[a_start, a_end]` and `[b_start, b_end]` overlap exactly when neither one entirely precedes the other:

```python
def overlaps(a: list[int], b: list[int]) -> bool:
    return a[0] <= b[1] and b[0] <= a[1]

print(overlaps([1, 5], [4, 8]))   # => True
print(overlaps([1, 5], [6, 8]))   # => False
```

It's often easier to think about the *opposite* condition first — "a ends before b starts, or b ends before a starts" — and then negate it, which is exactly what the expression above does.

## Merging two overlapping intervals

```python
def merge_pair(a: list[int], b: list[int]) -> list[int]:
    return [min(a[0], b[0]), max(a[1], b[1])]

print(merge_pair([1, 5], [4, 8]))   # => [1, 8]
```

## Checking whether a point falls inside an interval

A slightly different question than "do two intervals overlap" — "is this single point covered by this interval":

```python
def contains_point(interval: list[int], point: int) -> bool:
    return interval[0] <= point <= interval[1]

print(contains_point([5, 10], 7))    # => True
print(contains_point([5, 10], 12))   # => False
```

This shows up whenever a problem asks about *queries* against a set of intervals ("which interval(s) contain this value?") rather than comparing intervals to each other.

## Walking two sorted interval lists together

When you have two *separate* lists of intervals, each already sorted and non-overlapping *within itself*, a single merged scan (two pointers, one per list) is enough to compare them — no need to flatten both lists together and re-sort:

```python
def total_coverage(a: list[list[int]], b: list[list[int]]) -> int:
    i, j = 0, 0
    covered = 0
    while i < len(a) and j < len(b):
        # whichever interval ends first can't matter to anything further in the other list
        if a[i][1] < b[j][1]:
            i += 1
        else:
            j += 1
        covered += 1
    return covered
```

The key move is deciding *which* pointer to advance: always the one whose current interval ends earlier, since that interval has now been compared against everything in the other list it could possibly still interact with, and nothing later in the other list can reach back and interact with it. This is the same "advance the side that's behind" idea from merging two sorted arrays in [`02-two-pointers`](../02-two-pointers/01-basics.md), just comparing interval *end times* instead of raw values.

## Try it yourself

- Sort `[[5, 6], [1, 2], [3, 9]]` by start time, then again by end time — compare the results.
- Write a loop that checks whether *any* two intervals in a list overlap (brute-force, comparing every pair).
- Given `[1, 10]` and `[3, 5]`, determine whether one interval fully contains the other, and generalize the condition.
- Given `intervals = [[1, 4], [6, 8]]` and `point = 7`, write a one-liner that checks whether *any* interval in the list contains the point.
- Trace the two-pointer walk over `a = [[1, 3], [5, 8]]` and `b = [[2, 4], [6, 9]]` by hand — which pointer advances at each step, and why?

## ✅ You're ready when you can…

- [ ] Sort a list of `[start, end]` pairs by start time or by a custom key.
- [ ] Write and explain the overlap-check condition for two intervals.
- [ ] Merge two overlapping intervals into one.
- [ ] Explain why sorting is usually the first step in an interval problem.
- [ ] Check whether a point falls inside an interval.
- [ ] Explain why, when walking two sorted interval lists together, you always advance the pointer whose interval ends earlier.

When those feel natural, move on to [`02-pattern.md`](02-pattern.md).

---

<!-- nav:bottom -->
**◀ Previous:** [Backtracking — Practice Solutions](../10-backtracking/05-practice-solutions.md) · **Next ▶:** [Intervals — Pattern](02-pattern.md)
