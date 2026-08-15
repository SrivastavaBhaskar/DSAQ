[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [1D Dynamic Programming — Practice Solutions](../15-1d-dynamic-programming/05-practice-solutions.md) · **Next ▶:** [2D Dynamic Programming — Pattern](02-pattern.md)

# Basics — 2D Dynamic Programming

## Where this fits

1. **`01-basics.md`** (this file) — the Python knowledge this topic needs.
2. **`02-pattern.md`** — the general technique.
3. **`03-guided-solutions.md`** — classic problems, explained.
4. **`04-practice.md`** — problems with no hints.
5. **`05-practice-solutions.md`** — the answer key.

## Before you start

> Make sure top-down memoization and bottom-up tabulation from [`15-1d-dynamic-programming`](../15-1d-dynamic-programming/01-basics.md) are comfortable — this topic is the exact same ideas, just with a `dp` table indexed by **two** changing values instead of one.

## Building a 2D table in Python

```python
rows, cols = 3, 4
dp = [[0] * cols for _ in range(rows)]
dp[1][2] = 5
print(dp)
# => [[0, 0, 0, 0], [0, 0, 5, 0], [0, 0, 0, 0]]
```

Note the list comprehension `[0] * cols for _ in range(rows)` — writing `[[0] * cols] * rows` instead is a classic bug, since that repeats *references* to the same inner list, so editing one row edits every row.

```python
# The buggy version:
broken = [[0] * cols] * rows
broken[0][0] = 9
print(broken)   # => every row shows the 9, not just the first!
```

## A 2D recurrence: each cell depends on cells above/left of it

The most common 2D DP shape is a grid where each cell's value depends on the cell above it and the cell to its left — common in grid-path and two-string comparison problems.

```python
def count_grid_paths(rows: int, cols: int) -> int:
    dp = [[0] * cols for _ in range(rows)]

    for r in range(rows):
        for c in range(cols):
            if r == 0 or c == 0:
                dp[r][c] = 1                     # only one way to reach any edge cell
            else:
                dp[r][c] = dp[r - 1][c] + dp[r][c - 1]   # from above, or from the left

    return dp[rows - 1][cols - 1]

print(count_grid_paths(3, 3))   # => 6
```

## A 2D recurrence over two strings

When comparing two strings, the table is indexed by a position in *each* string — `dp[i][j]` usually means "considering the first `i` characters of string A and the first `j` characters of string B."

```python
def longest_common_prefix_length(a: str, b: str) -> int:
    dp = [[0] * (len(b) + 1) for _ in range(len(a) + 1)]

    for i in range(1, len(a) + 1):
        for j in range(1, len(b) + 1):
            if a[i - 1] == b[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            # else: dp[i][j] stays 0 (this toy example only tracks a running match)

    return max(max(row) for row in dp)
```

Notice the table has size `(len(a) + 1) x (len(b) + 1)` — the extra row/column represents "zero characters considered," which is the base case, exactly like the extra slot in a 1D prefix-sum array from `01-arrays-and-hashing`.

## A table where `dp[i][j]` depends on a *smaller range*, not a neighbor

Not every 2D table is filled row by row. When `dp[i][j]` describes a property of the range `[i, j]` *within a single sequence* (rather than two separate positions in two different sequences), it typically depends on the range one step smaller on *both* sides at once — `dp[i+1][j-1]` — which means the fill order has to go by increasing range length, not by row:

```python
def is_palindrome_table(s: str) -> list[list[bool]]:
    n = len(s)
    dp = [[False] * n for _ in range(n)]

    for i in range(n):
        dp[i][i] = True                 # every single character is a palindrome

    for length in range(2, n + 1):      # fill by INCREASING length, not row/column order
        for i in range(n - length + 1):
            j = i + length - 1
            if s[i] == s[j] and (length == 2 or dp[i + 1][j - 1]):
                dp[i][j] = True

    return dp
```

Filling `dp[i][j]` correctly requires `dp[i+1][j-1]` (a *shorter* range) to already be filled in — and a plain nested `for i in range(n): for j in range(n)` loop, filling in row order, would reach `dp[i][j]` before `dp[i+1][j-1]` is ready whenever `j - i` is large. Looping by `length` first guarantees every shorter range is finished before any longer one needs it.

## A "second dimension" that's a state, not a position

The second index of a `dp` table doesn't have to be a position in a grid or a second string — it can just as easily be a small, named situation you could currently be in, evolving over a single sequence (like days):

```python
def dp_by_state(values: list[int]) -> int:
    not_holding, holding = 0, float("-inf")     # dp[0][not_holding], dp[0][holding]
    for value in values:
        not_holding, holding = max(not_holding, holding + value), max(holding, not_holding - value)
    return not_holding

print(dp_by_state([7, 1, 5, 3, 6, 4]))   # => 7  (best achievable by switching states at the right values)
```

Here the "row" dimension is still the sequence position (`values`), but the "column" dimension is just two labeled possibilities (`not_holding`, `holding`) instead of a second string's position. Each state's new value is computed from *whichever* previous states are allowed to transition into it — `not_holding` can come from staying `not_holding`, or from `holding` plus the current value (a state-B-to-state-A transition); `holding` can come from staying `holding`, or from `not_holding` minus the current value — exactly like a grid cell is computed from its allowed neighbors, just with "neighbor" now meaning "state that could transition here" instead of "cell above/to the left."

## Try it yourself

- Build a `4x4` grid of zeros correctly (avoiding the reference-sharing bug) and set `dp[2][3] = 7`, confirming no other cell changed.
- Trace `count_grid_paths(2, 2)` by hand, filling in the table cell by cell.
- Modify `longest_common_prefix_length` to print the full table for `a = "abc"`, `b = "abd"`, and explain what each cell represents.
- Trace `is_palindrome_table("aba")` by hand — in what order do `dp[0][0]`, `dp[1][1]`, `dp[2][2]`, `dp[0][2]` get filled in, and why does `dp[0][2]` need `dp[1][1]` already computed?
- Explain, in your own words, why a range-based table like `is_palindrome_table` can't be filled in simple row-by-row order the way grid DP can.

## ✅ You're ready when you can…

- [ ] Correctly build a 2D list in Python without the shared-reference bug.
- [ ] Fill a 2D `dp` table where each cell depends on the cell above and/or to the left.
- [ ] Explain what `dp[i][j]` represents in a two-string DP table, including why the table is sized `(len(a)+1) x (len(b)+1)`.
- [ ] Explain why a range-based table (`dp[i][j]` depending on `dp[i+1][j-1]`) must be filled by increasing length, not row order.
- [ ] Recognize when a table's second dimension represents a small set of named states rather than a position.

When those feel natural, move on to [`02-pattern.md`](02-pattern.md).

---

<!-- nav:bottom -->
**◀ Previous:** [1D Dynamic Programming — Practice Solutions](../15-1d-dynamic-programming/05-practice-solutions.md) · **Next ▶:** [2D Dynamic Programming — Pattern](02-pattern.md)
