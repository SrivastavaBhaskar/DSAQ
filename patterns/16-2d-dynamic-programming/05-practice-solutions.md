[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [2D Dynamic Programming — Practice](04-practice.md) · **Next ▶:** [Bit Manipulation — Basics](../17-bit-manipulation/01-basics.md)

## 16. 2D Dynamic Programming

---

### Unique Paths (LC 62) — Medium

- **Pattern identification:** Grid DP (§16.1), the plain counting template.
- **Recognition clues:** "count distinct paths, moving only right or down" with no obstacles or costs is the cleanest possible Grid DP shape.
- **Step-by-step reasoning:** `dp[r][c]` is the number of ways to reach cell `(r, c)`. Every cell in the first row or first column has exactly one way to reach it (keep moving in the only available direction). Every other cell sums the ways from above and from the left, since those are the only two cells a path could have just arrived from.
- **Complexity:** Time `O(m * n)`, Space `O(n)` with a rolling 1D row.
- python:
```python
def unique_paths(m: int, n: int) -> int:
    dp = [1] * n

    for _ in range(1, m):
        for c in range(1, n):
            dp[c] += dp[c - 1]

    return dp[-1]
```
- Common mistakes: forgetting to initialize the *entire* first row (or column) to 1, not just the corner cell — every cell in that first row/column depends on this being correct; in the rolling-array version, updating `dp[c]` in the wrong order (must go left to right, since `dp[c]` needs the *already-updated* `dp[c-1]` for this row, while `dp[c]` itself still holds last row's value until overwritten).
- Alternative approaches: a closed-form combinatorial formula (`C(m+n-2, m-1)`, choosing which of the total moves are "down") computes the answer directly without a table, but requires care with large factorials/overflow in some languages (less of a concern in Python).

---

### Unique Paths II (LC 63) — Medium

- **Pattern identification:** Grid DP (§16.1), with obstacles blocking specific cells.
- **Recognition clues:** "count paths, avoiding obstacles" is Unique Paths with one added rule: an obstacle cell contributes zero paths, regardless of what its neighbors say.
- **Step-by-step reasoning:** same recurrence as Unique Paths, but before summing a cell's neighbors, check whether the cell itself is an obstacle — if so, force `dp[r][c] = 0` (no path can end there), overriding whatever the sum would otherwise have been. The starting cell needs the same check: if it's itself an obstacle, the answer is immediately 0.
- **Complexity:** Time `O(m * n)`, Space `O(n)` with a rolling 1D row.
- python:
```python
def unique_paths_with_obstacles(obstacle_grid: list[list[int]]) -> int:
    rows, cols = len(obstacle_grid), len(obstacle_grid[0])
    dp = [0] * cols
    dp[0] = 1 if obstacle_grid[0][0] == 0 else 0

    for r in range(rows):
        for c in range(cols):
            if obstacle_grid[r][c] == 1:
                dp[c] = 0                  # obstacle: no path can end here
            elif c > 0:
                dp[c] += dp[c - 1]

    return dp[-1]
```
- Common mistakes: checking for an obstacle only in the base-case row/column and forgetting to check it for every interior cell too, which lets paths silently pass through an obstacle in the middle of the grid; not resetting `dp[c]` to 0 on an obstacle cell in the rolling-array version, which leaves the previous row's stale value sitting there instead.
- Alternative approaches: a full 2D table (instead of a rolling 1D row) makes the obstacle-zeroing logic easier to trace visually while first learning the pattern, at the cost of `O(m * n)` space instead of `O(n)`.

---

### Longest Common Subsequence (LC 1143) — Medium

- **Pattern identification:** String DP (§16.2), the LCS template.
- **Recognition clues:** "longest subsequence common to two strings" is the defining LCS problem statement.
- **Step-by-step reasoning:** build a `(len(a)+1) x (len(b)+1)` table. On a character match, extend diagonally (`dp[i-1][j-1] + 1`); on a mismatch, take the best of skipping a character from either string (`max(dp[i-1][j], dp[i][j-1])`).
- **Complexity:** Time `O(m * n)`, Space `O(m * n)` (reducible to `O(min(m, n))`).
- python:
```python
def longest_common_subsequence(text1: str, text2: str) -> int:
    m, n = len(text1), len(text2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i - 1] == text2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

    return dp[m][n]
```
- Common mistakes: indexing the strings with `i`/`j` directly instead of `i-1`/`j-1`, an off-by-one that silently shifts every comparison.
- Alternative approaches: a space-optimized version keeping only two rows (current and previous) reduces space to `O(n)`, useful when only the length (not the actual subsequence) is needed.

---

### Coin Change II (LC 518) — Medium

- **Pattern identification:** Knapsack Basics (`15-1d-dynamic-programming` §15.3), unbounded, counting combinations.
- **Recognition clues:** "number of combinations to make up an amount," with unlimited coin reuse, is unbounded knapsack in its counting form.
- **Step-by-step reasoning:** `dp[amount]` counts the number of combinations reaching that amount using coins considered so far. Process coins in the *outer* loop and amounts in the *inner* loop — this ordering ensures each combination of coins is counted once regardless of order, rather than counting every permutation separately.
- **Complexity:** Time `O(len(coins) * amount)`, Space `O(amount)`.
- python:
```python
def change(amount: int, coins: list[int]) -> int:
    dp = [0] * (amount + 1)
    dp[0] = 1

    for coin in coins:
        for a in range(coin, amount + 1):
            dp[a] += dp[a - coin]

    return dp[amount]
```
- Common mistakes: swapping the loop order (amounts outer, coins inner), which counts ordered permutations instead of unordered combinations, inflating the result.
- Alternative approaches: a full 2D `dp[i][amount]` table (explicit coin-index dimension) makes the "process one coin at a time" logic more visually obvious, at the cost of extra space versus the 1D rolling version above.

---

### Target Sum (LC 494) — Medium

- **Pattern identification:** Knapsack Basics (`15-1d-dynamic-programming` §15.3), 0/1 variant reframed via a math transformation into a subset-sum counting problem.
- **Recognition clues:** "assign +/- to each number to reach a target" can be algebraically transformed: if `P` is the sum of positively-signed numbers and `N` the sum of negatively-signed numbers, then `P - N = target` and `P + N = total`, so `P = (target + total) / 2` — reducing the problem to "count subsets summing to `P`," the exact shape of Partition Equal Subset Sum.
- **Step-by-step reasoning:** compute `P` from the algebraic identity above (returning 0 immediately if it isn't a valid non-negative integer). Then run the standard 0/1 knapsack counting DP: `dp[s]` counts the number of ways to reach sum `s` using the numbers processed so far, iterating each number's contribution from high sums to low to avoid reuse.
- **Complexity:** Time `O(n * total)`, Space `O(total)`.
- python:
```python
def find_target_sum_ways(nums: list[int], target: int) -> int:
    total = sum(nums)
    if (total + target) % 2 != 0 or total < abs(target):
        return 0

    p = (total + target) // 2
    dp = [0] * (p + 1)
    dp[0] = 1

    for num in nums:
        for s in range(p, num - 1, -1):
            dp[s] += dp[s - num]

    return dp[p]
```
- Common mistakes: forgetting the feasibility checks (`(total + target)` must be even and non-negative) before computing `p`, which can otherwise silently produce a wrong or nonsensical target sum; iterating sums low-to-high instead of high-to-low, which double-counts each number.
- Alternative approaches: a direct top-down memoized recursion over `(index, current_sum)` is more intuitive to derive first and is equally correct, just less space-efficient than the transformed subset-counting DP above.

---

### Best Time to Buy and Sell Stock with Cooldown (LC 309) — Medium

- **Pattern identification:** State Machine DP (§16.3).
- **Recognition clues:** "maximize profit, but a sale is followed by a mandatory one-day cooldown before buying again" needs more than a simple "holding or not" toggle — the cooldown requires a third, distinct state.
- **Step-by-step reasoning:** track three states per day: `hold` (currently holding a share), `sold` (just sold *today*, so tomorrow is forced into cooldown), and `rest` (not holding, and free to buy — either never bought, or it's been at least a day since selling). Each day's new `hold` comes from staying `hold` or buying from `rest` (paying the price); `sold` comes only from `hold` plus today's price (selling); `rest` comes from staying `rest` or transitioning in from yesterday's `sold` (cooldown has now elapsed). The answer is the better of ending in `sold` or `rest` — ending while still `hold`ing would mean an incomplete, unrealized trade.
- **Complexity:** Time `O(n)`, Space `O(1)`.
- python:
```python
def max_profit(prices: list[int]) -> int:
    hold, sold, rest = float("-inf"), 0, 0

    for price in prices:
        hold, sold, rest = max(hold, rest - price), hold + price, max(rest, sold)

    return max(sold, rest)
```
- Common mistakes: using only two states (holding/not holding), which has no way to represent "just sold, must wait one more day" — this silently allows buying back in the very next day, violating the cooldown; forgetting that all three next-day values must be computed from the *previous* day's three values simultaneously (tuple assignment handles this correctly, since the whole right-hand side is evaluated before any reassignment).
- Alternative approaches: a full `dp[day][state]` table (three columns, one row per day) makes the state transitions easier to trace by hand while first learning the recurrence, before collapsing to the three rolling variables shown above.

---

### Longest Palindromic Substring (LC 5) — Medium

- **Pattern identification:** Palindromic Substrings (Interval DP) (§16.4).
- **Recognition clues:** "longest contiguous palindromic substring" within a single string is the defining interval-DP problem — a range's palindrome status depends on a strictly smaller nested range.
- **Step-by-step reasoning:** `dp[i][j]` is `True` if `s[i:j+1]` is a palindrome. Every single character is trivially a palindrome. For longer ranges, `s[i:j+1]` is a palindrome exactly when its outer characters match *and* the inner range `s[i+1:j]` is also a palindrome — so the table must be filled by increasing length, not row order, since `dp[i][j]` depends on the strictly smaller `dp[i+1][j-1]`. Track the longest range found to be `True` while filling.
- **Complexity:** Time `O(n²)`, Space `O(n²)`.
- python:
```python
def longest_palindrome(s: str) -> str:
    n = len(s)
    dp = [[False] * n for _ in range(n)]
    start, max_len = 0, 1
    for i in range(n):
        dp[i][i] = True

    for length in range(2, n + 1):
        for i in range(n - length + 1):
            j = i + length - 1
            if s[i] == s[j] and (length == 2 or dp[i + 1][j - 1]):
                dp[i][j] = True
                if length > max_len:
                    start, max_len = i, length

    return s[start:start + max_len]
```
- Common mistakes: iterating `i` and `j` in ordinary nested-loop order instead of by increasing `length`, which can reference `dp[i+1][j-1]` before it's been filled in; forgetting the `length == 2` short-circuit, which would otherwise index an inverted, meaningless range for two-character substrings.
- Alternative approaches: center-expansion (trying every possible palindrome center, including "between two characters" for even-length palindromes, and expanding outward while characters match) solves this in `O(n²)` time but only `O(1)` space, since it never needs the full table — a common follow-up optimization once the DP version is understood.

---

### Longest Palindromic Subsequence (LC 516) — Medium

- **Pattern identification:** Palindromic Substrings (Interval DP) (§16.4), the subsequence (non-contiguous) counting variant.
- **Recognition clues:** "longest palindromic subsequence" (characters don't need to be contiguous) is Longest Palindromic Substring's counting cousin — the table shape is identical, but the recurrence tracks a *length* instead of a boolean, and allows skipping characters from either end.
- **Step-by-step reasoning:** `dp[i][j]` is the length of the longest palindromic subsequence within `s[i:j+1]`. If the outer characters match, they can both be included around whatever palindrome the inner range achieves: `dp[i][j] = dp[i+1][j-1] + 2`. If they don't match, the best is whichever of "drop the left character" or "drop the right character" achieves more: `dp[i][j] = max(dp[i+1][j], dp[i][j-1])`. As with the substring variant, the table must be filled by increasing length.
- **Complexity:** Time `O(n²)`, Space `O(n²)`.
- python:
```python
def longest_palindrome_subseq(s: str) -> int:
    n = len(s)
    dp = [[0] * n for _ in range(n)]
    for i in range(n):
        dp[i][i] = 1

    for length in range(2, n + 1):
        for i in range(n - length + 1):
            j = i + length - 1
            if s[i] == s[j]:
                dp[i][j] = dp[i + 1][j - 1] + 2 if length > 2 else 2
            else:
                dp[i][j] = max(dp[i + 1][j], dp[i][j - 1])

    return dp[0][n - 1]
```
- Common mistakes: confusing this with the substring variant and requiring contiguity (checking `dp[i+1][j-1]` as a boolean instead of accumulating a length); forgetting the `length > 2` guard before indexing `dp[i+1][j-1]`, which for `length == 2` would reference an inverted range exactly like the substring version.
- Alternative approaches: comparing `s` against its own reversed string and running Longest Common Subsequence (§16.2) on the pair produces the identical answer, since any common subsequence between a string and its reverse is, by construction, a palindrome.

---

### Edit Distance (LC 72) — Medium

- **Pattern identification:** String DP (§16.2), the Edit Distance extension of LCS.
- **Recognition clues:** "minimum operations to convert one string into another" with insert/delete/substitute operations is the canonical Edit Distance problem.
- **Step-by-step reasoning:** `dp[i][j]` is the minimum operations to convert the first `i` characters of `word1` into the first `j` characters of `word2`. On a character match, no operation is needed (`dp[i-1][j-1]`); on a mismatch, take `1 + min(delete, insert, substitute)` corresponding to `dp[i-1][j]`, `dp[i][j-1]`, and `dp[i-1][j-1]` respectively. Base cases: converting to/from an empty string costs one operation per remaining character.
- **Complexity:** Time `O(m * n)`, Space `O(m * n)` (reducible to `O(min(m, n))`).
- python:
```python
def min_distance(word1: str, word2: str) -> int:
    m, n = len(word1), len(word2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(m + 1):
        dp[i][0] = i
    for j in range(n + 1):
        dp[0][j] = j

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i - 1] == word2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1]
            else:
                dp[i][j] = 1 + min(
                    dp[i - 1][j],       # delete from word1
                    dp[i][j - 1],       # insert into word1
                    dp[i - 1][j - 1],   # substitute
                )

    return dp[m][n]
```
- Common mistakes: forgetting the base-case rows/columns (`dp[i][0] = i`, `dp[0][j] = j`), which represent "converting to/from an empty string"; mixing up which of the three neighbors corresponds to insert versus delete (they're symmetric in cost but conceptually distinct — worth being able to explain both correctly).
- Alternative approaches: a top-down memoized recursion mirrors the same recurrence and is often easier to derive first, before converting to the bottom-up table above.

---

### Longest Increasing Path in a Matrix (LC 329) — Hard

- **Pattern identification:** Top-Down Memoization (`15-1d-dynamic-programming` §15.1) applied over a 2D grid, combined with DFS (`13-graphs` §13.1).
- **Recognition clues:** "longest strictly increasing path" through a grid, moving to adjacent cells, is naturally a DFS from every cell — but with heavy overlapping subproblems (many paths pass through the same cells), making memoization essential to avoid exponential blowup.
- **Step-by-step reasoning:** define `dp[r][c]` as the length of the longest increasing path *starting* at cell `(r, c)`. Recursively compute it as `1 + max(dp[neighbor] for neighbors with a strictly greater value)`, memoizing each cell's result the first time it's computed (no cell needs to be recomputed, since the grid has no cycles when only strictly-increasing moves are allowed). The answer is the maximum `dp` value across the whole grid.
- **Complexity:** Time `O(rows * cols)` (each cell computed once, thanks to memoization), Space `O(rows * cols)` for the memo table and recursion stack.
- python:
```python
from functools import lru_cache

def longest_increasing_path(matrix: list[list[int]]) -> int:
    rows, cols = len(matrix), len(matrix[0])

    @lru_cache(maxsize=None)
    def dfs(r: int, c: int) -> int:
        best = 1
        for dr, dc in [(-1, 0), (1, 0), (0, -1), (0, 1)]:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and matrix[nr][nc] > matrix[r][c]:
                best = max(best, 1 + dfs(nr, nc))
        return best

    return max(dfs(r, c) for r in range(rows) for c in range(cols))
```
- Common mistakes: not memoizing at all (a naive DFS re-explores the same cells repeatedly through different starting points, causing exponential blowup); using a mutable `visited` set for cycle prevention instead of relying on the "strictly increasing" constraint, which actually already guarantees no cycles are possible (a path can never revisit a cell, since values must strictly increase), making a separate `visited` set both unnecessary and (if reused across different DFS calls) a source of bugs.
- Alternative approaches: topological-sort-style processing (treat each cell's out-degree as "number of strictly-greater neighbors," process cells with out-degree 0 first, working backward) achieves the same result without recursion, useful if recursion depth on very large grids is a concern.

---

<!-- nav:bottom -->
**◀ Previous:** [2D Dynamic Programming — Practice](04-practice.md) · **Next ▶:** [Bit Manipulation — Basics](../17-bit-manipulation/01-basics.md)
