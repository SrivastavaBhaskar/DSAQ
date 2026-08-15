[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Advanced Graphs — Practice Solutions](../14-advanced-graphs/05-practice-solutions.md) · **Next ▶:** [1D Dynamic Programming — Pattern](02-pattern.md)

# Basics — 1D Dynamic Programming

## Where this fits

1. **`01-basics.md`** (this file) — the Python knowledge this topic needs.
2. **`02-pattern.md`** — the general technique.
3. **`03-guided-solutions.md`** — classic problems, explained.
4. **`04-practice.md`** — problems with no hints.
5. **`05-practice-solutions.md`** — the answer key.

## Before you start

> This builds on recursion from [`07-trees`](../07-trees/01-basics.md) and the "extend or restart" greedy reasoning from [`12-greedy`](../12-greedy/01-basics.md)'s Kadane's Algorithm — DP is what you get when a greedy single choice per step isn't provably safe, so instead you remember *every* subproblem's answer.

## The problem with plain recursion: repeated work

```python
def fib(n: int) -> int:
    if n <= 1:
        return n
    return fib(n - 1) + fib(n - 2)

print(fib(5))   # => 5
```

This looks fine, but `fib(5)` calls `fib(3)` twice, `fib(2)` three times, and so on — the same subproblems get recomputed over and over. For `fib(35)`, this becomes millions of redundant calls.

## Memoization: remember what you've already computed

```python
def fib_memo(n: int, memo: dict = None) -> int:
    if memo is None:
        memo = {}
    if n in memo:
        return memo[n]           # already computed, reuse it
    if n <= 1:
        return n

    memo[n] = fib_memo(n - 1, memo) + fib_memo(n - 2, memo)
    return memo[n]

print(fib_memo(35))   # instant, instead of taking seconds
```

The shape barely changed — one `if n in memo: return` check, and one line saving the result before returning it. This is called **top-down** DP: it's still recursion, just recursion that never repeats work.

## Tabulation: build the answer bottom-up instead

The same idea, without recursion, filling in a table from the smallest subproblem up:

```python
def fib_tab(n: int) -> int:
    if n <= 1:
        return n

    dp = [0] * (n + 1)
    dp[1] = 1
    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]

    return dp[n]

print(fib_tab(10))   # => 55
```

`dp[i]` means "the answer to the subproblem of size `i`." Every entry is built from smaller entries already computed earlier in the loop — no recursion, no repeated work, and (bonus) no risk of hitting Python's recursion limit on large inputs.

## Collapsing a full table into a couple of rolling variables

Once `dp[i]` only ever depends on the last one or two entries (not the whole table), keeping the entire array around is wasted memory — a couple of plain variables, updated each iteration, hold exactly as much information:

```python
def fib_rolling(n: int) -> int:
    if n <= 1:
        return n

    prev2, prev1 = 0, 1     # dp[i-2], dp[i-1]
    for _ in range(2, n + 1):
        prev2, prev1 = prev1, prev2 + prev1   # both variables shift forward together

    return prev1

print(fib_rolling(10))   # => 55, same answer as fib_tab, O(1) space instead of O(n)
```

The tuple assignment `prev2, prev1 = prev1, prev2 + prev1` is doing two things in one line: computing the new value (`prev2 + prev1`, which becomes the new `prev1`) *and* shifting the window forward (the old `prev1` becomes the new `prev2`) — both using the *old* values of `prev2`/`prev1`, since Python evaluates the entire right-hand side before assigning anything on the left. This "roll the window forward" shape is the single most common space optimization in 1D DP, and shows up constantly once a `dp[i] = f(dp[i-1], dp[i-2])`-style recurrence is recognized.

## Infinity as a placeholder for "not yet reachable"

Many DP problems ask for a *minimum* (fewest coins, shortest path, cheapest way), where some states genuinely can't be reached by any combination of choices. `float("inf")` is the standard sentinel for "not yet known to be reachable," since it loses every `min()` comparison against any real number automatically:

```python
dp = [0] + [float("inf")] * 5   # dp[0] = 0 (base case); the rest are "unreachable" until proven otherwise

dp[1] = min(dp[1], dp[0] + 1)    # dp[0] is reachable (0), so dp[1] correctly becomes 1
print(dp)   # => [0, 1, inf, inf, inf, inf]
```

Using `0` instead of `inf` as the initial value would be a bug here — it would make every unreached state look like it's already the *best possible* answer (zero cost), so a real, worse-but-actually-achievable value would never be able to overwrite it. At the end, checking `dp[target] == float("inf")` is how you detect "this target was never actually reachable" and return whatever sentinel value the problem expects (often `-1`).

## Try it yourself

- Trace `fib_memo(5)` by hand — count how many times the *un-memoized* version would call `fib(2)`, versus the memoized version.
- Rewrite `fib_tab` using only two variables instead of a full `dp` array (hint: you only ever need the last two values) — then compare it to `fib_rolling` above.
- Predict what `fib_tab(0)` and `fib_tab(1)` return before running them.
- Trace `dp = [0] + [float("inf")] * 3` through the updates `dp[1] = min(dp[1], dp[0]+1)`, `dp[2] = min(dp[2], dp[1]+1)` — what does `dp` look like afterward?
- Explain why initializing every entry to `0` instead of `float("inf")` would silently break a "minimum coins to make this amount" DP.

## ✅ You're ready when you can…

- [ ] Explain why plain recursion on overlapping subproblems can be exponentially slow.
- [ ] Add memoization to a recursive function with a `dict` cache.
- [ ] Write the same solution bottom-up with a `dp` array/table instead of recursion.
- [ ] Explain the difference between "top-down" (memoized recursion) and "bottom-up" (tabulation) DP.
- [ ] Collapse a `dp` array into rolling variables when each entry only depends on the last one or two.
- [ ] Explain why `float("inf")` (not `0`) is the correct initial value for an unreached state in a minimization DP.

When those feel natural, move on to [`02-pattern.md`](02-pattern.md).

---

<!-- nav:bottom -->
**◀ Previous:** [Advanced Graphs — Practice Solutions](../14-advanced-graphs/05-practice-solutions.md) · **Next ▶:** [1D Dynamic Programming — Pattern](02-pattern.md)
