[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [2D Dynamic Programming — Basics](01-basics.md) · **Next ▶:** [2D Dynamic Programming — Guided Solutions](03-guided-solutions.md)

## 16. 2D Dynamic Programming

2D DP is 1D DP (`15-1d-dynamic-programming`) with a second changing dimension — either a second position in a grid, or a position in a second string. The recurrence still expresses "this cell's answer is built from a small number of already-computed neighboring cells," just with two indices to track instead of one.

---

### 16.1 Grid DP

**Recognition clues**
- The problem is framed on a 2D grid, and you need to count paths, find a minimum/maximum cost path, or otherwise aggregate a value while moving through it (usually only right/down, or with simple obstacles).
- Moving through the grid one step at a time, the value at each cell only depends on a small, fixed set of previously visited cells (typically above and/or left).

**Intuition**
Because movement is usually restricted to one or two directions (e.g. only right or down), the number of ways to reach — or the best cost to reach — any cell depends on only a couple of neighboring cells that are guaranteed to be filled in first if you process the grid in reading order (row by row, left to right).

**Generic algorithm**
1. Create a `dp` table matching the grid's dimensions (often with an extra row/column for clean boundary handling).
2. Fill in the base cases (usually the first row and/or first column, or a single starting cell).
3. Loop through the remaining cells in an order that guarantees dependencies are filled first (typically top-to-bottom, left-to-right).
4. Each cell's value combines its dependency cells according to the problem (sum for path counting, min/max for path cost).
5. The final answer is usually the bottom-right cell.

**Python template**
```python
def min_path_sum(grid: list[list[int]]) -> int:
    rows, cols = len(grid), len(grid[0])
    dp = [[0] * cols for _ in range(rows)]
    dp[0][0] = grid[0][0]

    for r in range(rows):
        for c in range(cols):
            if r == 0 and c == 0:
                continue
            from_top = dp[r - 1][c] if r > 0 else float("inf")
            from_left = dp[r][c - 1] if c > 0 else float("inf")
            dp[r][c] = grid[r][c] + min(from_top, from_left)

    return dp[rows - 1][cols - 1]
```

**Time complexity** `O(rows * cols)`.
**Space complexity** `O(rows * cols)`, reducible to `O(cols)` with a rolling 1D array when each row only depends on the row directly above it.

**Common mistakes**
- Building the 2D table with `[[0] * cols] * rows` instead of a list comprehension, which shares one inner list across every row (see `01-basics.md`).
- Forgetting boundary handling for the first row/column, where one of the two usual dependency directions doesn't exist.

**Variations**
- Grids with obstacles: a cell blocked by an obstacle has `dp[r][c] = 0` (for path counting) regardless of its neighbors' values.
- Unique Paths-style counting (sum neighbors) versus Minimum Path Sum-style optimization (min/max neighbors) — same table structure, different combining operation.

**Related patterns**
- [16.2 String DP (LCS / Edit Distance)](#162-string-dp-lcs--edit-distance)
- `15-1d-dynamic-programming` §15.2 Bottom-Up Tabulation, the 1D ancestor of this exact structure.

---

### 16.2 String DP (LCS / Edit Distance)

**Recognition clues**
- The problem compares two strings/sequences and asks for a length, count, or minimum number of operations relating them (longest common subsequence, edit distance, number of distinct subsequences).
- The natural recursive definition compares the two strings' current characters and recurses on smaller prefixes/suffixes of both.

**Intuition**
Define `dp[i][j]` as the answer considering only the first `i` characters of string A and the first `j` characters of string B. Comparing the characters at positions `i-1` and `j-1` (0-indexed) gives exactly two cases: they match (extend a previous smaller solution), or they don't (the recurrence branches into the problem-specific alternatives, like "skip a character from A," "skip a character from B," or "substitute one for the other").

**Generic algorithm (Longest Common Subsequence)**
1. Create a `(len(a) + 1) x (len(b) + 1)` table, initialized to 0 (matching an empty prefix always gives 0).
2. For each `i` from 1 to `len(a)`, each `j` from 1 to `len(b)`:
3. If `a[i-1] == b[j-1]`, this character extends the LCS found in the smaller prefixes: `dp[i][j] = dp[i-1][j-1] + 1`.
4. Otherwise, take the best of skipping a character from either string: `dp[i][j] = max(dp[i-1][j], dp[i][j-1])`.
5. The answer is `dp[len(a)][len(b)]`.

**Python template**
```python
def longest_common_subsequence(a: str, b: str) -> int:
    m, n = len(a), len(b)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if a[i - 1] == b[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

    return dp[m][n]
```

**Time complexity** `O(m * n)`.
**Space complexity** `O(m * n)`, reducible to `O(min(m, n))` with a rolling 1D array since each row only depends on the row directly above it.

**Common mistakes**
- Off-by-one errors between the string index (`i - 1`, 0-indexed into the string) and the table index (`i`, 1-indexed, representing "first `i` characters") — this is the single most common bug in string DP.
- For Edit Distance specifically, forgetting that the "substitute" operation still costs 1 even when the characters happen to differ, and that a "match" costs 0 — mixing these up shifts every answer by a constant amount.

**Variations**
- Edit Distance: three operations instead of two (insert, delete, substitute), so the recurrence takes a `min()` of three previous cells plus one, when characters don't match.
- Distinct Subsequences (count how many ways string B appears as a subsequence of string A): a counting recurrence (`+=`) instead of an optimization recurrence (`max`/`min`).
- Longest Palindromic Substring/Subsequence: a "two indices into the *same* string" variant, where `dp[i][j]` represents a property of the substring/subsequence between those two positions.

**Related patterns**
- [16.1 Grid DP](#161-grid-dp)
- `15-1d-dynamic-programming` §15.3 Knapsack Basics, whose 2D `dp[item][capacity]` table has the identical shape as string DP's `dp[i][j]`, just with a different meaning for each dimension.

---

### 16.3 State Machine DP

**Recognition clues**
- The problem evolves over a sequence (often days), and at each step you're in one of a small, fixed set of named situations — not a grid cell, not a position in a second string.
- Buy/sell/hold-style stock problems, or anything phrased as "choose an action at each step that moves you between a small set of states," with different actions carrying different costs or gains.

**Intuition**
Instead of indexing `dp` by two positions, index it by `(step, state)`, where "state" is a small enumerated set (e.g. holding an asset vs. not, or on cooldown vs. free to act). Each state's best value at a given step is computed from whichever other states are legally allowed to transition into it, plus whatever that specific transition costs or earns — exactly the same "combine from allowed dependencies" idea as grid DP, just with "neighboring cell" replaced by "state that can transition here."

**Generic algorithm**
1. Enumerate every possible state the process can be in at any step.
2. Define `dp[step][state]` as the best achievable value at this step, given you're currently in this state.
3. Draw the transition diagram: for each state, which other states (including itself) can transition into it, and what does each transition cost or earn?
4. Initialize step 0's states according to what's achievable before any input has been processed.
5. For each following step, compute every state's new value from its legal incoming transitions, applied to the *previous* step's values.
6. The final answer is the best value among whichever ending state(s) make sense for the problem.

**Python template**
```python
def max_value_with_states(values: list[int]) -> int:
    not_holding, holding = 0, float("-inf")

    for value in values:
        not_holding, holding = (
            max(not_holding, holding + value),   # stay not_holding, or transition in from holding
            max(holding, not_holding - value),   # stay holding, or transition in from not_holding
        )

    return not_holding
```

**Time complexity** `O(n * states)`, which is `O(n)` for a small fixed number of states.
**Space complexity** `O(states)` with rolling variables (one per state), or `O(n * states)` if the full history is needed.

**Common mistakes**
- Missing a legal transition into some state — an incomplete transition diagram produces a plausible-looking but silently wrong recurrence, since the DP simply never considers a path it should have.
- Updating a state's variable using an *already-updated* value from the same step instead of the previous step's values — like grid DP referencing a not-yet-computed cell, this corrupts the result. Python's simultaneous tuple assignment (`a, b = f(a, b), g(a, b)`) avoids this automatically, since the whole right-hand side is evaluated before any assignment happens.
- Not drawing the state diagram before coding — this problem family is far more error-prone to write directly than to sketch out on paper first.

**Variations**
- Adding a transaction fee: identical states, subtract the fee once per completed transition into a specific state.
- Limiting the number of transitions allowed (e.g. "at most k transactions"): add a third dimension — transitions used so far — to the state.
- A cooldown constraint (must skip a step before re-entering a state) needs an extra state distinct from the plain "available" state, to represent "just left, not yet eligible to re-enter."

**Related patterns**
- [16.1 Grid DP](#161-grid-dp), whose "combine from allowed dependency cells" structure this pattern reuses with states instead of grid neighbors.
- `12-greedy` §12.3 Kadane's Algorithm, which suffices for the simplest unconstrained version of this problem family (no cooldown, no fee, unlimited transitions) — state machine DP becomes necessary once such constraints are added.

---

### 16.4 Palindromic Substrings (Interval DP)

**Recognition clues**
- The problem asks about palindromic substrings or subsequences *within a single string*, needing to reason about a range `[i, j]`, not compare two separate strings.
- "Longest palindromic substring," "longest palindromic subsequence," "count palindromic substrings," or "minimum cuts to partition a string into palindromes" (which uses this table as a precomputed lookup — see `10-backtracking` §10.4).

**Intuition**
A range `s[i:j+1]` is a palindrome exactly when its two outer characters match *and* the range one step smaller on both sides (`s[i+1:j]`) is also a palindrome — so `dp[i][j]` depends on `dp[i+1][j-1]`, a strictly *smaller* range nested inside it, rather than a neighboring row or column. Filling the table by increasing range length (not row-by-row) guarantees every smaller range is finished before any larger range that needs it.

**Generic algorithm**
1. Create an `n x n` boolean table, `dp[i][j]` meaning "is `s[i:j+1]` a palindrome."
2. Base cases: every single character is a palindrome (`dp[i][i] = True`); a two-character range is a palindrome exactly when both characters match.
3. For each length from `3` to `n`, for each valid starting index `i` (with `j = i + length - 1`): `dp[i][j] = s[i] == s[j] and dp[i+1][j-1]`.
4. Track whatever aggregate the problem needs (longest span, total count of `True` cells, etc.) while filling.

**Python template**
```python
def longest_palindromic_substring(s: str) -> str:
    n = len(s)
    dp = [[False] * n for _ in range(n)]
    start, max_len = 0, 1
    for i in range(n):
        dp[i][i] = True

    for length in range(2, n + 1):          # fill by increasing length
        for i in range(n - length + 1):
            j = i + length - 1
            if s[i] == s[j] and (length == 2 or dp[i + 1][j - 1]):
                dp[i][j] = True
                if length > max_len:
                    start, max_len = i, length

    return s[start:start + max_len]
```

**Time complexity** `O(n²)`.
**Space complexity** `O(n²)`, though some variants (like just finding the longest palindrome, via center-expansion instead of a full table) can reduce this to `O(1)`.

**Common mistakes**
- Filling the table in ordinary row-by-row or column-by-column order instead of by increasing length — `dp[i][j]` depends on `dp[i+1][j-1]`, which isn't guaranteed to be filled yet under a naive nested-loop order whenever `j - i` is large.
- Forgetting the explicit `length == 2` short-circuit, which would otherwise index `dp[i+1][j-1]` with `i+1 > j-1` (an inverted, meaningless range) for two-character substrings.

**Variations**
- Longest Palindromic *Subsequence* (not required to be contiguous) uses a counting recurrence instead — `dp[i][j] = dp[i+1][j-1] + 2` on a match, else `max(dp[i+1][j], dp[i][j-1])` — and can equivalently be solved as a String DP (§16.2) problem by comparing the string against its own reverse.
- Counting all palindromic substrings sums up every `True` cell in the table instead of tracking just the longest one.
- Palindrome Partitioning (`10-backtracking` §10.4) uses this table as an `O(1)` palindrome-check lookup during a backtracking search for valid cut points.

**Related patterns**
- [16.2 String DP (LCS / Edit Distance)](#162-string-dp-lcs--edit-distance), which the subsequence variant of this pattern reduces to.
- `10-backtracking` §10.4 Constraint Pruning, whose Palindrome Partitioning problem is dramatically sped up by precomputing this table first.

---

<!-- nav:bottom -->
**◀ Previous:** [2D Dynamic Programming — Basics](01-basics.md) · **Next ▶:** [2D Dynamic Programming — Guided Solutions](03-guided-solutions.md)
