[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [2D Dynamic Programming — Pattern](02-pattern.md) · **Next ▶:** [2D Dynamic Programming — Practice](04-practice.md)

## 16. 2D Dynamic Programming

Each entry below ends with a short **Sketch** — enough code to see the shape of the idea, not a full annotated walkthrough (that's what `05-practice-solutions.md` is for).

---

### Unique Paths (LC 62)

- **Why this problem matters:** it's the introductory Grid DP problem, and the cleanest possible "count paths" recurrence with no obstacles or costs to complicate it.
- **Which new idea it introduces:** the summing recurrence `dp[r][c] = dp[r-1][c] + dp[r][c-1]`, and recognizing the first row and first column as base cases (exactly one way to reach any edge cell — keep moving in the only available direction).
- **What to focus on while reading the solution:** notice this is structurally identical to Climbing Stairs (`15-1d-dynamic-programming`) extended to two dimensions — both are "how many ways" counting problems with an additive recurrence.
- **Key takeaway:** grid path-counting problems reduce to filling a table where each cell sums its top and left neighbors — get this base shape memorized before adding obstacles or costs.
- **Common mistakes:** forgetting to initialize the entire first row and first column to 1 (not just `dp[0][0]`), which breaks every cell that depends on them.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def unique_paths(m: int, n: int) -> int:
    dp = [1] * n                    # first row: exactly one way to reach any cell in it

    for _ in range(1, m):
        for c in range(1, n):
            dp[c] += dp[c - 1]      # from above (dp[c], not yet overwritten) + from the left

    return dp[-1]
```

---

### Longest Common Subsequence (LC 1143)

- **Why this problem matters:** it's the foundational String DP problem, and the template every other two-string DP problem in this topic builds on.
- **Which new idea it introduces:** the two-case recurrence (characters match → extend diagonally; characters don't match → take the best of skipping from either string) that defines almost all subsequence-comparison DP.
- **What to focus on while reading the solution:** carefully trace the index relationship between `dp[i][j]` (1-indexed, "first i/j characters") and `a[i-1]`/`b[j-1]` (0-indexed, actual string characters) — this off-by-one mapping is the single most error-prone detail in the entire topic.
- **Key takeaway:** once this recurrence is second nature, Edit Distance, Distinct Subsequences, and many other two-string problems are recognizable as small variations on the same table shape.
- **Common mistakes:** mixing up `dp[i-1][j-1]` (diagonal, used on a match) with `dp[i-1][j]` or `dp[i][j-1]` (used on a mismatch) — draw the table out on paper for a small example until the three-neighbor relationship is automatic.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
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

---

### Coin Change II (LC 518)

- **Why this problem matters:** it's the 2D-table version of the unbounded knapsack idea from `15-1d-dynamic-programming` §15.3, applied to *counting combinations* rather than minimizing coins.
- **Which new idea it introduces:** a `dp[i][amount]` table where `i` ranges over which coins have been "considered so far" — processing coins as the outer loop and amounts as the inner loop (rather than the reverse) is what correctly counts *combinations* (order doesn't matter) instead of *permutations* (order would matter).
- **What to focus on while reading the solution:** compare this problem's loop order (coins outer, amounts inner) against Coin Change's (amounts outer, coins inner) — the difference in loop order is the entire difference between counting minimum coins and counting distinct combinations.
- **Key takeaway:** in counting-based DP, the order you nest your loops in isn't just a style choice — it can change what's actually being counted (combinations vs. permutations), so always double check which the problem wants.
- **Common mistakes:** nesting amounts as the outer loop, which (for this specific problem) ends up counting ordered permutations instead of unordered combinations, producing an inflated answer.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def change(amount: int, coins: list[int]) -> int:
    dp = [0] * (amount + 1)
    dp[0] = 1

    for coin in coins:                       # coins OUTER: each coin considered once
        for a in range(coin, amount + 1):
            dp[a] += dp[a - coin]

    return dp[amount]
```

---

### Best Time to Buy and Sell Stock with Cooldown (LC 309)

- **Why this problem matters:** it shows a DP state that isn't a simple grid or two-string comparison, but a small set of named *states* per day (holding a stock, not holding and free to buy, not holding and in cooldown) — a more abstract but very common DP shape.
- **Which new idea it introduces:** defining `dp` not by two array positions, but by (day, state), where "state" is a small enumerated set of situations you could be in — a generalization of the grid/string DP idea to any finite state machine evolving over time (§16.3).
- **What to focus on while reading the solution:** draw out the state transition diagram (which states can transition to which other states, and what each transition costs/earns) before writing any recurrence — this problem is much easier once the state machine is explicit.
- **Key takeaway:** "2D DP" doesn't only mean grids or two strings — any DP indexed by (position, small enumerated state) has the same underlying structure and is worth recognizing as the same family of technique.
- **Common mistakes:** forgetting the cooldown constraint specifically (you can't buy the day immediately after selling), which requires an explicit "cooldown" state distinct from "free to buy," rather than just two states (holding/not holding).
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def max_profit(prices: list[int]) -> int:
    hold, sold, rest = float("-inf"), 0, 0   # holding / just sold today / resting (free or cooling down)

    for price in prices:
        hold, sold, rest = max(hold, rest - price), hold + price, max(rest, sold)

    return max(sold, rest)
```

---

### Edit Distance (LC 72)

- **Why this problem matters:** it's the capstone String DP problem, extending LCS's two-case recurrence to three possible operations.
- **Which new idea it introduces:** the mismatch case now takes a `min()` over *three* previous cells (insert, delete, substitute) instead of LCS's two (skip from A, skip from B), each representing a different edit operation's cost.
- **What to focus on while reading the solution:** map each of the three recurrence terms back to its real-world meaning — `dp[i-1][j] + 1` is "delete a character from A," `dp[i][j-1] + 1` is "insert a character to match B," and `dp[i-1][j-1] + 1` is "substitute a character" — this mapping is what makes the recurrence memorable instead of arbitrary.
- **Key takeaway:** once you can explain *why* each term in a DP recurrence corresponds to a specific real operation, the recurrence becomes something you can re-derive under pressure instead of something you have to memorize verbatim.
- **Common mistakes:** forgetting that a matching character still requires checking `dp[i-1][j-1]` (with no `+1`, since no operation is needed) as a *fourth*, cost-free case, separate from the three edit operations.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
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
                dp[i][j] = 1 + min(dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1])

    return dp[m][n]
```

---

<!-- nav:bottom -->
**◀ Previous:** [2D Dynamic Programming — Pattern](02-pattern.md) · **Next ▶:** [2D Dynamic Programming — Practice](04-practice.md)
