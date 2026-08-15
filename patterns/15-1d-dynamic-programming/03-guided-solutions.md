[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [1D Dynamic Programming — Pattern](02-pattern.md) · **Next ▶:** [1D Dynamic Programming — Practice](04-practice.md)

## 15. 1D Dynamic Programming

Each entry below ends with a short **Sketch** — enough code to see the shape of the idea, not a full annotated walkthrough (that's what `05-practice-solutions.md` is for).

---

### Climbing Stairs (LC 70)

- **Why this problem matters:** it's Fibonacci in disguise, and the gentlest possible introduction to recognizing a DP recurrence hiding inside a word problem.
- **Which new idea it introduces:** translating "how many distinct ways" into a recurrence — the number of ways to reach step `n` is the sum of the ways to reach the two steps just before it, since those are the only two steps you could have jumped from.
- **What to focus on while reading the solution:** notice that once you see the recurrence `dp[n] = dp[n-1] + dp[n-2]`, this is mechanically identical to the Fibonacci examples in `01-basics.md` and `02-pattern.md` — the "new" part of this problem is entirely in deriving that recurrence, not in the DP mechanics themselves.
- **Key takeaway:** the hardest part of many DP problems is finding the recurrence, not implementing it — practice explicitly writing out "what smaller subproblems does this state depend on, and how do they combine?" before writing any code.
- **Common mistakes:** trying to brute-force enumerate every path (exponential) instead of recognizing that only the *count* of ways matters, which collapses into a simple additive recurrence.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def climb_stairs(n: int) -> int:
    if n <= 2:
        return n

    prev2, prev1 = 1, 2      # ways to reach step 1, ways to reach step 2
    for _ in range(3, n + 1):
        prev2, prev1 = prev1, prev2 + prev1

    return prev1
```

---

### House Robber (LC 198)

- **Why this problem matters:** it's the first "include or exclude" DP problem in this topic, directly previewing the knapsack shape from §15.3.
- **Which new idea it introduces:** the recurrence `dp[i] = max(dp[i-1], dp[i-2] + nums[i])` — at each house, either skip it (carry forward the best result without it) or rob it (add its value to the best result from two houses back, since the adjacent house can't also be robbed).
- **What to focus on while reading the solution:** notice this is structurally the same "extend or restart" decision as Kadane's Algorithm (`12-greedy` §12.3), but here it's *not* safe to solve greedily — you truly need both `dp[i-1]` and `dp[i-2]` remembered, not just a single running value, because the "adjacent house" constraint creates real interdependence between choices.
- **Key takeaway:** "include or exclude with a constraint on what including costs you later" is the core knapsack-style shape, and this problem is its simplest possible expression.
- **Common mistakes:** trying to solve it greedily (e.g. "always rob the higher-value adjacent house") — unlike Kadane's, this constraint genuinely requires comparing two DP states, not just one.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def rob(nums: list[int]) -> int:
    prev2, prev1 = 0, 0       # dp[i-2], dp[i-1]
    for num in nums:
        prev2, prev1 = prev1, max(prev1, prev2 + num)
    return prev1
```

---

### House Robber II (LC 213)

- **Why this problem matters:** it shows how a small structural change (houses arranged in a circle instead of a line) can be handled by *reducing* the new problem to two instances of a problem you've already solved, rather than designing a new DP from scratch.
- **Which new idea it introduces:** splitting the circular constraint into two separate linear sub-problems — "rob houses 0 to n-2" (excluding the last) and "rob houses 1 to n-1" (excluding the first) — then taking the better of the two, since a circular arrangement's only real constraint is that the first and last houses can't both be robbed.
- **What to focus on while reading the solution:** notice no new recurrence is needed at all — this problem is entirely about the reduction (circular → two linear cases), with House Robber's exact logic reused unchanged inside each case.
- **Key takeaway:** before designing a new DP recurrence for a problem, check whether it can be reduced to running an already-solved simpler version multiple times with adjusted boundaries.
- **Common mistakes:** trying to handle the circular wraparound directly inside a single DP pass (possible, but far more error-prone than the two-linear-subproblems reduction).
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def rob_circular(nums: list[int]) -> int:
    if len(nums) == 1:
        return nums[0]

    def rob_linear(houses: list[int]) -> int:
        prev2, prev1 = 0, 0
        for value in houses:
            prev2, prev1 = prev1, max(prev1, prev2 + value)
        return prev1

    return max(rob_linear(nums[:-1]), rob_linear(nums[1:]))
```

---

### Coin Change (LC 322)

- **Why this problem matters:** it's the canonical unbounded knapsack problem — coins can be reused without limit, which distinguishes it structurally from House Robber's "use once" constraint.
- **Which new idea it introduces:** the recurrence `dp[amount] = min(dp[amount - coin] + 1 for coin in coins if coin <= amount)` — since coins can repeat, the reference is to a *smaller amount in the same table*, not a "previous item" dimension.
- **What to focus on while reading the solution:** notice the loop order — iterating amounts from small to large, and for each amount trying every coin — naturally allows the same coin to be used multiple times across different amounts, which is exactly the unbounded-reuse behavior the problem requires.
- **Key takeaway:** "unlimited reuse" DP problems reference smaller states within the *same* pass/row, while "use once" DP problems (House Robber, 0/1 knapsack) reference the *previous* item's row — recognizing which one a problem needs is the key modeling decision.
- **Common mistakes:** initializing `dp[amount]` to `0` instead of infinity (or an explicit "unreachable" sentinel), which breaks the `min()` comparison for amounts that can't be exactly reached by any coin combination.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def coin_change(coins: list[int], amount: int) -> int:
    dp = [0] + [float("inf")] * amount

    for a in range(1, amount + 1):
        for coin in coins:
            if coin <= a:
                dp[a] = min(dp[a], dp[a - coin] + 1)

    return dp[amount] if dp[amount] != float("inf") else -1
```

---

### Longest Increasing Subsequence (LC 300)

- **Why this problem matters:** it's the capstone 1D DP problem in this topic, and the first to require considering *all* previous states (not just the last one or two) when computing each new state.
- **Which new idea it introduces:** the recurrence `dp[i] = 1 + max(dp[j] for j < i if nums[j] < nums[i])`, where `dp[i]` represents "the length of the longest increasing subsequence ending exactly at index `i`" — and the `O(n log n)` binary-search-based optimization that replaces the `O(n²)` nested-loop version.
- **What to focus on while reading the solution:** first understand the `O(n²)` DP fully — every `dp[i]` depends on scanning all `j < i` — before looking at the `O(n log n)` patience-sorting-style optimization, which maintains a separate array of "smallest tail value for each achievable subsequence length" and uses binary search (`05-binary-search`) to place each new element.
- **Key takeaway:** not every DP problem's state only depends on the *immediately preceding* one or two states — some genuinely need to consider a range of earlier states, which is a signal the brute-force DP will be at least `O(n²)`, and worth searching for a smarter formulation.
- **Common mistakes:** confusing `dp[i]` ("length of LIS ending at index i") with "length of LIS within the first i elements" — these are different quantities, and mixing them up breaks the recurrence.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def length_of_lis(nums: list[int]) -> int:
    dp = [1] * len(nums)          # O(n²) version: dp[i] = LIS length ending at i
    for i in range(len(nums)):
        for j in range(i):
            if nums[j] < nums[i]:
                dp[i] = max(dp[i], dp[j] + 1)
    return max(dp)
```

---

<!-- nav:bottom -->
**◀ Previous:** [1D Dynamic Programming — Pattern](02-pattern.md) · **Next ▶:** [1D Dynamic Programming — Practice](04-practice.md)
