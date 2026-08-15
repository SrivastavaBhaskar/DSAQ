[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [1D Dynamic Programming — Basics](01-basics.md) · **Next ▶:** [1D Dynamic Programming — Guided Solutions](03-guided-solutions.md)

## 15. 1D Dynamic Programming

Dynamic programming applies whenever a problem breaks into overlapping subproblems with optimal substructure — the optimal answer to a bigger problem can be built from optimal answers to smaller versions of the same problem. The three sub-patterns here are really one idea (avoid recomputing subproblems) expressed three ways: top-down with a cache, bottom-up with a table, and the specific bottom-up shape used by knapsack-style "include or exclude" problems.

---

### 15.1 Top-Down Memoization

**Recognition clues**
- A recursive solution is correct but slow due to recomputing the same subproblems repeatedly.
- The recursive structure is more natural to express than an iterative one (e.g. problems with complex branching or multiple recursive calls per state).

**Intuition**
The recursive structure of the brute-force solution is already correct — the only problem is redundant work. Caching each subproblem's result the first time it's computed, and returning that cached value on every subsequent call with the same arguments, turns exponential re-computation into linear (or polynomial) work, without changing the recursive logic itself.

**Generic algorithm**
1. Identify what uniquely defines a subproblem (usually one or two integer parameters, like an index or remaining capacity).
2. Write the natural recursive solution, with a base case and a recursive case.
3. Before doing any work, check a cache (dict or array) for this subproblem's key — if present, return it immediately.
4. After computing the result, store it in the cache before returning.

**Python template**
```python
def solve(n: int, memo: dict = None) -> int:
    if memo is None:
        memo = {}
    if n in memo:
        return memo[n]
    if n <= 1:            # base case
        return n

    result = solve(n - 1, memo) + solve(n - 2, memo)   # combine smaller subproblems
    memo[n] = result
    return result
```

Python also offers a decorator shortcut for the exact same idea:
```python
from functools import lru_cache

@lru_cache(maxsize=None)
def solve(n: int) -> int:
    if n <= 1:
        return n
    return solve(n - 1) + solve(n - 2)
```

**Time complexity** `O(number of distinct subproblems * work per subproblem)` — typically `O(n)` or `O(n * m)` for a two-parameter state.
**Space complexity** `O(number of distinct subproblems)` for the cache, plus `O(depth)` for the recursion stack.

**Common mistakes**
- Using a mutable default argument (`def f(n, memo={})`) instead of `None` with a fresh dict created inside — mutable defaults persist *across separate top-level calls* in Python, silently corrupting results.
- Forgetting to check the cache *before* doing any recursive work, which defeats the purpose entirely.
- Caching on the wrong key (e.g. only `n` when the subproblem actually depends on `n` *and* some other parameter).

**Variations**
- Multi-parameter memoization (a tuple key, or a 2D array) when a subproblem depends on more than one changing value.
- `@lru_cache` is convenient but requires all arguments to be hashable — doesn't work directly on mutable arguments like lists.

**Related patterns**
- [15.2 Bottom-Up Tabulation](#152-bottom-up-tabulation)
- `07-trees` §7.1 DFS, since memoized recursion has the identical recursive shape, just with a cache added.

---

### 15.2 Bottom-Up Tabulation

**Recognition clues**
- You already have a working top-down solution and want to avoid recursion overhead (or Python's recursion limit).
- The subproblems have a clear, small-to-large dependency order that can be filled in with a simple loop.

**Intuition**
Instead of starting from the big problem and recursing down to base cases, start from the base cases and iteratively build up to the big problem — filling in a table where each entry only depends on entries already computed earlier in the loop. This avoids function-call overhead and recursion-depth limits entirely.

**Generic algorithm**
1. Determine the table's dimensions (usually indexed by the same parameters that defined a subproblem's memoization key).
2. Initialize the base cases directly in the table.
3. Loop through the table in an order that guarantees each cell's dependencies are already filled before it's computed.
4. The final answer is (usually) the last cell filled, or the maximum/minimum across the table, depending on the problem.

**Python template**
```python
def solve(n: int) -> int:
    if n <= 1:
        return n

    dp = [0] * (n + 1)
    dp[1] = 1
    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]

    return dp[n]
```

**Time complexity** Same as the equivalent memoized version — `O(number of subproblems * work per subproblem)`.
**Space complexity** `O(number of subproblems)` for the table — often reducible to `O(1)` or `O(k)` if only the last few entries are ever needed (rolling variables instead of a full array).

**Common mistakes**
- Filling the table in the wrong order, referencing a cell that hasn't been computed yet.
- Off-by-one errors in table size — a table indexed `0..n` needs size `n + 1`, a detail that's easy to get wrong under time pressure.
- Not recognizing when a full `dp` array can be collapsed into a couple of rolling variables, missing an easy space optimization.

**Variations**
- Space-optimized tabulation: when `dp[i]` only depends on the last one or two entries, replace the full array with a fixed number of variables (as in the Fibonacci example in `01-basics.md`).
- Reconstructing the actual solution (not just its value/count) by tracking choices made at each cell, then walking the table backward from the final answer.

**Related patterns**
- [15.1 Top-Down Memoization](#151-top-down-memoization)
- [15.3 Knapsack Basics](#153-knapsack-basics)

---

### 15.3 Knapsack Basics

**Recognition clues**
- The problem involves choosing a subset of items (each used at most once, or with unlimited reuse) to optimize a value subject to a capacity/target constraint.
- Phrases like "can you make exactly this sum," "minimum coins to reach this total," or "maximum value within this weight limit."

**Intuition**
Every item creates a binary choice: include it or don't. Framing the DP state as `dp[i][capacity]` — "considering only the first `i` items, what's the best achievable result using at most `capacity`?" — lets each cell be computed from two possibilities: skip the current item (`dp[i-1][capacity]`), or take it (`dp[i-1][capacity - weight] + value`, if it fits) — take whichever is better.

**Generic algorithm (0/1 knapsack — each item used at most once)**
1. Define `dp[i][c]` as the best value achievable using the first `i` items with capacity `c`.
2. Base case: `dp[0][c] = 0` for all `c` (no items, no value).
3. For each item `i` and capacity `c`: `dp[i][c] = dp[i-1][c]` (skip), or if the item fits, also consider `dp[i-1][c - weight[i]] + value[i]` (take) — keep the better option.
4. The answer is `dp[n][capacity]`.

**Python template**
```python
def knapsack(weights: list[int], values: list[int], capacity: int) -> int:
    n = len(weights)
    dp = [[0] * (capacity + 1) for _ in range(n + 1)]

    for i in range(1, n + 1):
        for c in range(capacity + 1):
            dp[i][c] = dp[i - 1][c]                       # skip item i-1
            if weights[i - 1] <= c:
                dp[i][c] = max(
                    dp[i][c],
                    dp[i - 1][c - weights[i - 1]] + values[i - 1],   # take item i-1
                )

    return dp[n][capacity]
```

**Time complexity** `O(n * capacity)`.
**Space complexity** `O(n * capacity)`, reducible to `O(capacity)` with a 1D rolling array (iterating capacity in reverse when items can't repeat, forward when they can — see Common mistakes).

**Common mistakes**
- When space-optimizing to a 1D array, iterating the capacity loop in the wrong direction: for 0/1 knapsack (no reuse), you must iterate `c` from high to low to avoid using an item twice in the same pass; for unbounded knapsack (unlimited reuse, like Coin Change), you iterate `c` from low to high on purpose.
- Confusing "0/1 knapsack" (each item once) with "unbounded knapsack" (unlimited reuse) — they look nearly identical in code, but the loop direction (or whether the item index dimension exists at all) differs.

**Variations**
- Unbounded knapsack (Coin Change): items can be reused, so the recurrence references `dp[c - weight]` from the *same* row/pass, not the previous one.
- Subset-sum / partition problems (Partition Equal Subset Sum): a boolean variant of knapsack, asking "can capacity `c` be reached exactly," rather than "what's the maximum value."

**Related patterns**
- [15.2 Bottom-Up Tabulation](#152-bottom-up-tabulation)
- `16-2d-dynamic-programming`, whose grid/string DP problems use the same "table built from smaller sub-tables" idea in two dimensions.

---

<!-- nav:bottom -->
**◀ Previous:** [1D Dynamic Programming — Basics](01-basics.md) · **Next ▶:** [1D Dynamic Programming — Guided Solutions](03-guided-solutions.md)
