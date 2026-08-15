[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Heap / Priority Queue — Practice Solutions](../09-heap-priority-queue/05-practice-solutions.md) · **Next ▶:** [Backtracking — Pattern](02-pattern.md)

# Basics — Backtracking

## Where this fits

1. **`01-basics.md`** (this file) — the Python knowledge this topic needs.
2. **`02-pattern.md`** — the general technique.
3. **`03-guided-solutions.md`** — classic problems, explained.
4. **`04-practice.md`** — problems with no hints.
5. **`05-practice-solutions.md`** — the answer key.

## Before you start

> This builds directly on recursion from [`07-trees`](../07-trees/01-basics.md) — if "trust the recursion" isn't comfortable yet, revisit that first. Backtracking is recursion with one added habit: undo your choice before returning.

## Recursion that explores every choice, then undoes it

Backtracking builds up a solution one choice at a time, and when a path doesn't pan out (or once it's been fully explored), it undoes that choice and tries the next option — exactly like trying on outfits and putting each one back before trying the next.

```python
def print_all_choices(options: list[str], path: list[str]) -> None:
    if len(path) == 2:              # base case: path is "complete"
        print(path)
        return

    for option in options:
        path.append(option)          # make a choice
        print_all_choices(options, path)   # explore further with this choice made
        path.pop()                   # undo the choice (backtrack)

print_all_choices(["A", "B"], [])
```

```
['A', 'A']
['A', 'B']
['B', 'A']
['B', 'B']
```

The `path.pop()` after the recursive call is the entire idea of "backtracking" — without it, `path` would keep growing across every branch instead of accurately representing "the choices made so far, on this branch."

## Why undo matters

```python
def broken_version(options: list[str], path: list[str]) -> None:
    if len(path) == 2:
        print(path)
        return
    for option in options:
        path.append(option)
        broken_version(options, path)
        # missing path.pop() here!
```

Without the `pop()`, every recursive call keeps appending to the *same* growing list — by the time you're exploring the second option at any level, `path` still has leftover entries from the first option's exploration. Always pair `append`/`pop` (or their equivalent) around a recursive call.

## Avoiding repeated work: only consider valid next choices

Real backtracking problems usually skip invalid choices rather than trying everything and checking after the fact:

```python
def subsets_starting_at(nums: list[int], start: int, path: list[int], result: list[list[int]]) -> None:
    result.append(path[:])          # every path is a valid subset, record it
    for i in range(start, len(nums)):
        path.append(nums[i])
        subsets_starting_at(nums, i + 1, path, result)   # only look forward, avoid repeats
        path.pop()

result = []
subsets_starting_at([1, 2, 3], 0, [], result)
print(result)
# => [[], [1], [1, 2], [1, 2, 3], [1, 3], [2], [2, 3], [3]]
```

Note `path[:]` (a copy) when appending to `result` — appending `path` itself would later be mutated by the ongoing `pop()`/`append()` calls, corrupting every previously saved answer.

## Stopping at the first answer, instead of collecting every answer

Every example so far explores the *entire* search tree and records every valid path along the way. Plenty of backtracking problems only need to know whether *any* valid path exists — for those, the recursion should stop the instant one is found, instead of wastefully continuing to explore.

```python
def path_exists(grid: list[list[int]], r: int, c: int, target_len: int, path_len: int = 0) -> bool:
    if path_len == target_len:
        return True
    if r < 0 or c < 0 or r >= len(grid) or c >= len(grid[0]) or grid[r][c] == 0:
        return False

    grid[r][c] = 0                       # mark visited (the "choice")
    found = (
        path_exists(grid, r + 1, c, target_len, path_len + 1)
        or path_exists(grid, r - 1, c, target_len, path_len + 1)
        or path_exists(grid, r, c + 1, target_len, path_len + 1)
        or path_exists(grid, r, c - 1, target_len, path_len + 1)
    )
    grid[r][c] = 1                       # undo the choice regardless of the outcome

    return found
```

Two things changed from the "collect everything" shape: the function now *returns* a value instead of appending to a shared `result` list, and `or` chains the recursive calls so Python short-circuits — the moment one direction returns `True`, the remaining `or` operands are never evaluated, and the search stops immediately rather than continuing to explore sibling branches that can no longer change the answer. Notice the undo (`grid[r][c] = 1`) still runs unconditionally, on the line *after* the `or` chain — backtracking always undoes its choice before returning, whether that choice led to success or failure.

## Undoing isn't always `list.pop()`

Every example above undoes a choice by popping from a `path` list, but "undo" just means "restore the state to what it was before this choice was made" — the specific mechanism depends on what kind of state the problem tracks:

```python
used = set()

def choose(item):
    used.add(item)      # make the choice
    # ... recurse ...
    used.discard(item)  # undo the choice

grid = [[1, 1], [1, 1]]

def visit(r, c):
    grid[r][c] = 0      # make the choice: mark visited in place
    # ... recurse ...
    grid[r][c] = 1      # undo the choice: restore the original value
```

A `set.add`/`set.discard` pair, or temporarily overwriting and then restoring a grid cell, undoes a choice exactly as validly as `path.append`/`path.pop()` does — what matters is that *whatever* state the choice modified gets put back before the function returns, so sibling branches see the search space exactly as it was before this branch started exploring it.

## Try it yourself

- Trace `print_all_choices(["X", "Y", "Z"], [])` by hand — how many total outputs do you expect, and why?
- Modify `subsets_starting_at` to only build subsets of exactly length 2.
- Explain, in your own words, why `result.append(path[:])` uses a copy instead of `result.append(path)`.
- Modify `path_exists` to also return the actual path found (as a list of coordinates), not just `True`/`False` — what has to change about how the undo step works?
- Rewrite the `used = set()` snippet above using a plain `list` and `in`/`.remove()` instead of a `set` — what's the complexity trade-off?

## ✅ You're ready when you can…

- [ ] Write a recursive function that appends a choice, recurses, then pops it (undoing the choice).
- [ ] Explain why forgetting to undo a choice corrupts later branches of the search.
- [ ] Explain why saving a *copy* of a mutable path (not a reference to it) is necessary when recording results.
- [ ] Predict, for a small example, all the combinations a backtracking function will produce.
- [ ] Write a backtracking search that stops at the first valid answer using `return`/`or`, instead of collecting every answer.
- [ ] Explain why the undo step still has to run even after a successful branch is found, when short-circuiting.
- [ ] Recognize that "undo" can mean restoring a grid cell or removing from a set, not just `list.pop()`.

When those feel natural, move on to [`02-pattern.md`](02-pattern.md).

---

<!-- nav:bottom -->
**◀ Previous:** [Heap / Priority Queue — Practice Solutions](../09-heap-priority-queue/05-practice-solutions.md) · **Next ▶:** [Backtracking — Pattern](02-pattern.md)
