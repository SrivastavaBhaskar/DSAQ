[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Tries — Practice Solutions](../08-tries/05-practice-solutions.md) · **Next ▶:** [Heap / Priority Queue — Pattern](02-pattern.md)

# Basics — Heap / Priority Queue

## Where this fits

1. **`01-basics.md`** (this file) — the Python knowledge this topic needs.
2. **`02-pattern.md`** — the general technique.
3. **`03-guided-solutions.md`** — classic problems, explained.
4. **`04-practice.md`** — problems with no hints.
5. **`05-practice-solutions.md`** — the answer key.

## Before you start

> No new data structure to build by hand this time — Python's standard library provides a heap implementation (`heapq`) that operates directly on a plain `list`. You should be comfortable with lists from [`01-arrays-and-hashing`](../01-arrays-and-hashing/01-basics.md).

## What a heap gives you: fast access to the smallest item

A heap (specifically, a *min-heap*) keeps a collection where you can always retrieve the smallest element in `O(1)`, and adding/removing an element costs only `O(log n)` — much better than sorting the whole collection (`O(n log n)`) every time it changes.

```python
import heapq

heap = []
heapq.heappush(heap, 5)
heapq.heappush(heap, 1)
heapq.heappush(heap, 3)

print(heap[0])            # => 1   (the smallest, always at index 0)
print(heapq.heappop(heap))  # => 1  (removes and returns the smallest)
print(heap[0])            # => 3   (next smallest is now on top)
```

Python's `heapq` module only provides a **min-heap**. There's no separate "max-heap" type — the standard trick is to push negated values.

## Simulating a max-heap

```python
max_heap = []
for num in [5, 1, 3, 9]:
    heapq.heappush(max_heap, -num)     # push the negation

largest = -heapq.heappop(max_heap)     # negate again on the way out
print(largest)   # => 9
```

Remember to negate on the way in *and* the way out — forgetting either one is the most common heap bug you'll write.

## Turning a whole list into a heap at once

```python
nums = [5, 1, 3, 9, 2]
heapq.heapify(nums)      # rearranges the list in place, O(n)
print(nums[0])            # => 1
```

`heapify` is faster than pushing elements one at a time (`O(n)` instead of `O(n log n)`) when you already have all the data up front.

## Pushing tuples: sorting by a custom key

Heaps in Python compare tuples element by element, which is how you sort by a custom priority — put the priority first in the tuple.

```python
tasks = []
heapq.heappush(tasks, (2, "write report"))
heapq.heappush(tasks, (1, "fix urgent bug"))
heapq.heappush(tasks, (3, "clean desk"))

priority, task = heapq.heappop(tasks)
print(task)   # => "fix urgent bug"   (lowest priority number popped first)
```

## Breaking ties when the tuple's later elements aren't comparable

Heaps compare tuples element by element: if the first elements tie, Python moves on to compare the second, then the third, and so on. That's fine for `(priority, name)` tuples of strings, but push `(priority, some_object)` where two priorities tie, and Python is forced to compare `some_object` directly — which crashes if that type has no natural ordering:

```python
class Node:
    def __init__(self, val):
        self.val = val

heap = []
heapq.heappush(heap, (5, Node(1)))
heapq.heappush(heap, (5, Node(2)))   # same priority as the entry above
# heapq.heappop(heap)   # TypeError: '<' not supported between instances of 'Node' and 'Node'
```

Both entries tie on priority `5`, so Python tries to break the tie by comparing the two `Node` objects — and `Node` defines no `__lt__`, so it crashes. The fix is a middle tie-breaker that's always comparable and never ties itself, most simply an ever-increasing counter:

```python
import itertools

counter = itertools.count()      # yields 0, 1, 2, 3, ... forever
heap = []
heapq.heappush(heap, (5, next(counter), Node(1)))
heapq.heappush(heap, (5, next(counter), Node(2)))    # tie broken by the counter; Node is never compared
```

Because the counter strictly increases with every push, no two entries can ever tie on it — Python's tuple comparison always resolves at the counter and never reaches the `Node`. An index into a source list works just as well as a counter when one's already available (see the `(value, list_idx, elem_idx)` tuples in [`02-pattern.md`'s Merge K Sorted](02-pattern.md#93-merge-k-sorted)).

## Shortcuts: `heapq.nlargest` and `heapq.nsmallest`

For a one-off top-K query — no need to keep the heap around afterward — `heapq` provides helpers that do the "build a heap, pop K times" work internally:

```python
nums = [5, 1, 3, 9, 2, 8]
print(heapq.nlargest(3, nums))       # => [9, 8, 5]
print(heapq.nsmallest(2, nums))      # => [1, 2]

points = [(1, 1), (3, 3), (0, 2)]
print(heapq.nsmallest(2, points, key=lambda p: p[0] ** 2 + p[1] ** 2))
# => [(0, 2), (1, 1)]   (2 points closest to the origin, by squared distance)
```

`nlargest`/`nsmallest` accept a `key` function exactly like `sorted()`, so you rarely need to build `(priority, item)` tuples by hand just to answer a single top-K question. Reach for a manual `heappush`/`heappop` loop instead once the collection becomes a stream you update repeatedly (see [`02-pattern.md`](02-pattern.md)) — `nlargest`/`nsmallest` re-scan their entire input on every call, which is wasteful if you'd be calling them again after every new element.

## `heappushpop` and `heapreplace` — push and pop in one call

Maintaining a size-K heap (the core of Top-K Elements, see [`02-pattern.md`](02-pattern.md#91-top-k-elements)) usually means "push the new item, then pop if the heap grew past K" — two separate `O(log n)` calls. When the heap is already exactly at size K, `heapq` offers combined versions that do both in a single call:

```python
heap = [3, 5, 9]      # already a valid heap, already at the target size

heapq.heappushpop(heap, 4)    # pushes 4, THEN pops+returns the smallest
heapq.heapreplace(heap, 1)    # pops+returns the smallest FIRST, then pushes 1
```

The difference is order. `heappushpop` pushes before popping, so an item smaller than everything already in the heap gets popped straight back out without ever really entering it — this matches the usual "keep the K largest" logic, since such an item was never a top-K candidate anyway. `heapreplace` pops before pushing, so the new item always ends up in the heap, even if it's the smallest thing there — useful when you specifically want to guarantee the new item is included (e.g. always replacing the oldest entry in a fixed-size window).

## Try it yourself

- Push `[7, 2, 5, 1]` onto a heap one at a time, then pop everything off — what order do they come out in?
- Build a max-heap from `[4, 8, 1, 6]` using the negation trick, and pop the largest three values.
- Push `(priority, name)` tuples for three "patients" with different urgency levels, and pop them in priority order.
- Push three `(5, Node(...))` tuples with a tied priority and no tie-breaker, confirm it crashes, then fix it with an `itertools.count()` counter.
- Compare `heapq.nlargest(3, nums)` against manually pushing every element and popping down to size 3 — confirm they agree.

## ✅ You're ready when you can…

- [ ] Use `heapq.heappush` and `heapq.heappop` on a plain Python list.
- [ ] Explain why `heap[0]` is always the smallest element in a min-heap.
- [ ] Simulate a max-heap by negating values on push and pop.
- [ ] Push tuples onto a heap to sort by a custom priority.
- [ ] Explain why a tied priority can crash a heap push, and fix it with a strictly-increasing tie-breaker.
- [ ] Use `heapq.nlargest`/`nsmallest` for a one-off top-K query, and know when a manual loop is the better choice instead.
- [ ] Explain the ordering difference between `heappushpop` and `heapreplace`.

When those feel natural, move on to [`02-pattern.md`](02-pattern.md).

---

<!-- nav:bottom -->
**◀ Previous:** [Tries — Practice Solutions](../08-tries/05-practice-solutions.md) · **Next ▶:** [Heap / Priority Queue — Pattern](02-pattern.md)
