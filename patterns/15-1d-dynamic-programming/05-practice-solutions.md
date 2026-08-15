[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [1D Dynamic Programming — Practice](04-practice.md) · **Next ▶:** [2D Dynamic Programming — Basics](../16-2d-dynamic-programming/01-basics.md)

## 15. 1D Dynamic Programming

---

### Climbing Stairs (LC 70) — Easy

- **Pattern identification:** Bottom-Up Tabulation (§15.2), the plain Fibonacci-shaped recurrence.
- **Recognition clues:** "how many distinct ways to climb n stairs, taking 1 or 2 steps" — the number of ways to reach step `n` is the sum of the ways to reach the two steps that could have jumped to it.
- **Step-by-step reasoning:** `dp[i]` is the number of distinct ways to reach step `i`. The base cases are `dp[1] = 1` and `dp[2] = 2` (climb the single step, or take a direct 2-step jump). Every later step is `dp[i] = dp[i-1] + dp[i-2]`, since the last move to reach it was either a 1-step or a 2-step jump from one of those two prior steps.
- **Complexity:** Time `O(n)`, Space `O(1)` with rolling variables.
- python:
```python
def climb_stairs(n: int) -> int:
    if n <= 2:
        return n

    prev2, prev1 = 1, 2
    for _ in range(3, n + 1):
        prev2, prev1 = prev1, prev2 + prev1

    return prev1
```
- Common mistakes: trying to enumerate every distinct sequence of 1s and 2s explicitly (exponential) instead of recognizing that only the *count* matters, which collapses into the additive recurrence; off-by-one errors in the base cases for very small `n` (1 or 2 steps).
- Alternative approaches: a closed-form formula exists (related to Binet's formula for Fibonacci numbers) but involves floating-point rounding concerns that make the simple iterative version safer to implement correctly.

---

### House Robber (LC 198) — Medium

- **Pattern identification:** Bottom-Up Tabulation (§15.2) / Knapsack Basics (§15.3)-style "include or exclude."
- **Recognition clues:** "maximize value, no two adjacent items" is the defining include-or-exclude shape — including an item forecloses the option immediately next to it.
- **Step-by-step reasoning:** `dp[i]` is the best achievable total considering houses up to index `i`. At each house, either skip it (`dp[i-1]`, carrying forward the best result without this house) or rob it (`dp[i-2] + nums[i]`, since the immediately preceding house can't also be robbed) — take whichever is larger.
- **Complexity:** Time `O(n)`, Space `O(1)` with rolling variables.
- python:
```python
def rob(nums: list[int]) -> int:
    prev2, prev1 = 0, 0
    for num in nums:
        prev2, prev1 = prev1, max(prev1, prev2 + num)
    return prev1
```
- Common mistakes: trying to solve it greedily (always rob the higher-value option between two adjacent choices) — this genuinely needs both `dp[i-1]` and `dp[i-2]` compared, not a single locally-best decision; forgetting the rolling-variable shift, accidentally computing `max(prev1, prev1 + num)` instead of `max(prev1, prev2 + num)`.
- Alternative approaches: a full `dp` array (instead of two rolling variables) is easier to trace by hand while first learning the recurrence, and can be optimized down to `O(1)` space once the logic is solid.

---

### House Robber II (LC 213) — Medium

- **Pattern identification:** Bottom-Up Tabulation (§15.2), reduced to two House Robber (linear) subproblems.
- **Recognition clues:** "houses in a circle, adjacent ones can't both be robbed" is House Robber with one added wraparound constraint.
- **Step-by-step reasoning:** the circular constraint only matters because the first and last houses are "adjacent" through the wraparound. Solve House Robber on houses `[0, n-2]` and separately on `[1, n-1]`, and take the maximum of the two results — this covers every valid configuration, since any valid robbery plan either excludes the first house or excludes the last (or both).
- **Complexity:** Time `O(n)`, Space `O(1)`.
- python:
```python
def rob(nums: list[int]) -> int:
    if len(nums) == 1:
        return nums[0]

    def rob_linear(houses: list[int]) -> int:
        prev, curr = 0, 0
        for value in houses:
            prev, curr = curr, max(curr, prev + value)
        return curr

    return max(rob_linear(nums[:-1]), rob_linear(nums[1:]))
```
- Common mistakes: forgetting the single-house edge case, where slicing off "the first or last house" would incorrectly leave an empty range or double-exclude the only house; trying to solve the circular case with a single unified DP pass instead of the simpler two-linear-subproblems reduction.
- Alternative approaches: a single DP pass tracking four states (robbed/not-robbed × first house included/excluded) is possible but considerably more complex than the reduction used above.

---

### Decode Ways (LC 91) — Medium

- **Pattern identification:** Bottom-Up Tabulation (§15.2), Fibonacci-shaped recurrence with validity conditions.
- **Recognition clues:** "count the number of ways to decode" with each step either consuming one or two digits is structurally identical to Climbing Stairs, with added validity rules (a leading zero is never decodable; two-digit codes must be between 10 and 26).
- **Step-by-step reasoning:** `dp[i]` represents the number of ways to decode the first `i` characters. `dp[i]` gains a contribution from `dp[i-1]` if the single digit at position `i-1` is decodable (non-zero), and from `dp[i-2]` if the two-digit substring ending at position `i-1` is decodable (between "10" and "26").
- **Complexity:** Time `O(n)`, Space `O(1)` with rolling variables.
- python:
```python
def num_decodings(s: str) -> int:
    if not s or s[0] == "0":
        return 0

    prev2, prev1 = 1, 1   # dp[i-2], dp[i-1]; dp[0] = 1 (empty prefix)

    for i in range(1, len(s)):
        current = 0
        if s[i] != "0":
            current += prev1
        two_digit = int(s[i - 1:i + 1])
        if 10 <= two_digit <= 26:
            current += prev2
        prev2, prev1 = prev1, current

    return prev1
```
- Common mistakes: forgetting that a `"0"` can never stand alone (it must always be the second digit of a valid two-digit code like "10" or "20"), which silently allows invalid decodings if not checked; off-by-one errors between `dp[i]` meaning "first `i` characters" versus "up to index `i`."
- Alternative approaches: a top-down memoized recursion expressing the same two choices (consume one digit or two) is equally valid and can be more intuitive to derive first, before converting to the bottom-up version above.

---

### Word Break (LC 139) — Medium

- **Pattern identification:** Bottom-Up Tabulation (§15.2), boolean reachability over string prefixes.
- **Recognition clues:** "can this string be segmented into dictionary words" needs to try every possible split point, which is the signature of a boolean `dp[i]` = "is the prefix of length `i` fully segmentable."
- **Step-by-step reasoning:** `dp[i]` is `True` if the first `i` characters of `s` can be fully split into dictionary words, with `dp[0] = True` (an empty prefix trivially needs no words). For each `i`, scan every earlier split point `j < i`: if `dp[j]` is already `True` *and* the substring `s[j:i]` is itself a dictionary word, then `dp[i]` is `True` too — a valid split exists via that boundary.
- **Complexity:** Time `O(n² )` for the double loop (substring slicing/hashing adds a further `O(n)` factor per check in the worst case), Space `O(n)`.
- python:
```python
def word_break(s: str, word_dict: list[str]) -> bool:
    words = set(word_dict)
    n = len(s)
    dp = [False] * (n + 1)
    dp[0] = True

    for i in range(1, n + 1):
        for j in range(i):
            if dp[j] and s[j:i] in words:
                dp[i] = True
                break

    return dp[n]
```
- Common mistakes: only checking whether the *whole* remaining suffix is a dictionary word instead of trying every split point `j`, which misses valid multi-word segmentations; forgetting the `break` (a minor efficiency detail, not a correctness bug — once `dp[i]` is `True`, no further `j` needs checking).
- Alternative approaches: top-down memoized recursion (trying every prefix length as a first word, recursing on the remainder) expresses the identical logic and is often the more natural way to first derive the recurrence before converting to the bottom-up table shown here.

---

### Coin Change (LC 322) — Medium

- **Pattern identification:** Knapsack Basics (§15.3), unbounded variant.
- **Recognition clues:** "fewest coins to make an amount," with coins reusable without limit, is the canonical unbounded knapsack shape.
- **Step-by-step reasoning:** `dp[a]` represents the minimum coins needed to make amount `a`. For each amount from `1` to the target, try every coin `<= a`, taking `1 + dp[a - coin]` if it improves on the current best. Initialize `dp[0] = 0` and every other entry to infinity (unreachable, until proven otherwise).
- **Complexity:** Time `O(amount * len(coins))`, Space `O(amount)`.
- python:
```python
def coin_change(coins: list[int], amount: int) -> int:
    dp = [0] + [float("inf")] * amount

    for a in range(1, amount + 1):
        for coin in coins:
            if coin <= a:
                dp[a] = min(dp[a], dp[a - coin] + 1)

    return dp[amount] if dp[amount] != float("inf") else -1
```
- Common mistakes: initializing `dp[a] = 0` for unreachable amounts instead of infinity, which corrupts the `min()` comparisons; iterating amounts before coins (versus coins before amounts) doesn't actually matter for correctness here since coins can repeat freely, but getting the two nested loops' roles reversed conceptually (treating coins as a "used once" dimension) breaks the unbounded-reuse property.
- Alternative approaches: BFS treating each amount as a graph node (edges to `amount - coin` for each coin) also solves this correctly, since the answer is a shortest-path count in an unweighted sense, but is typically less efficient than the direct DP table.

---

### Combination Sum IV (LC 377) — Medium

- **Pattern identification:** Knapsack Basics (§15.3), unbounded variant, counting *ordered* combinations instead of minimizing count.
- **Recognition clues:** "count combinations that sum to target, numbers reusable, different orderings count separately" is unbounded knapsack's shape, but summing counts instead of taking a `min` — and critically, the loop order flips versus Coin Change, since order matters here.
- **Step-by-step reasoning:** `dp[t]` is the number of distinct ordered sequences of numbers (each reusable) summing to exactly `t`, with `dp[0] = 1` (the empty sequence sums to 0). For each target `t` from `1` upward, sum `dp[t - num]` over every number in `nums` that fits — the *outer* loop must be over the target and the *inner* loop over the numbers (the reverse of what a "count unordered combinations" version would need), since this ordering lets the same total be reached via every possible *order* of numbers, not just every unordered multiset.
- **Complexity:** Time `O(target * len(nums))`, Space `O(target)`.
- python:
```python
def combination_sum4(nums: list[int], target: int) -> int:
    dp = [0] * (target + 1)
    dp[0] = 1

    for t in range(1, target + 1):
        for num in nums:
            if num <= t:
                dp[t] += dp[t - num]

    return dp[target]
```
- Common mistakes: swapping the loop nesting (numbers outer, target inner) — that ordering counts each *unordered* combination once (the Partition/Subset-Sum-Count shape), not each *ordered* sequence, which is what this problem actually asks for; forgetting `dp[0] = 1`, which would leave every other `dp[t]` stuck at 0 since nothing could ever "complete" a sequence.
- Alternative approaches: top-down memoized recursion (at each target, try every number as the *next* one to add, recursing on the remainder) expresses the same ordered-sequence counting directly, and can be easier to convince yourself is correct before converting to the bottom-up table.

---

### Maximum Product Subarray (LC 152) — Medium

- **Pattern identification:** Bottom-Up Tabulation (§15.2), Kadane's Algorithm (`12-greedy` §12.3) adapted for multiplication, tracking both a running max *and* min.
- **Recognition clues:** "contiguous subarray with the largest product" looks like Kadane's Algorithm at first glance, but multiplication's sign-flipping behavior (a negative number can turn the *smallest* running product into the *largest* one) means a single running best is no longer sufficient.
- **Step-by-step reasoning:** at each position, track both `cur_max` (the largest product of a subarray ending here) and `cur_min` (the smallest, i.e. most negative). Extending with the current number, the new `cur_max` is the largest of three candidates: the number alone (restart), `cur_max * num`, or `cur_min * num` — that last option matters because a very negative `cur_min` multiplied by a negative `num` can become the new largest product. `cur_min` is computed symmetrically, taking the smallest of the same three candidates. The overall answer is the maximum `cur_max` seen across the whole scan.
- **Complexity:** Time `O(n)`, Space `O(1)`.
- python:
```python
def max_product(nums: list[int]) -> int:
    result = nums[0]
    cur_max = cur_min = nums[0]

    for num in nums[1:]:
        candidates = (num, cur_max * num, cur_min * num)
        cur_max, cur_min = max(candidates), min(candidates)
        result = max(result, cur_max)

    return result
```
- Common mistakes: tracking only a running maximum (the plain Kadane's approach), which silently misses cases where a negative number flips a very negative running product into the new best — a classic case being an array ending in two negative numbers after a long non-negative run; computing `cur_min` from the *already-updated* `cur_max` instead of from the values before this iteration's update, which corrupts one of the two running values.
- Alternative approaches: splitting the array at every zero and separately tracking prefix/suffix products within each zero-free segment is a valid alternative framing, but is more bookkeeping than the running max/min approach shown here.

---

### Longest Increasing Subsequence (LC 300) — Medium

- **Pattern identification:** Bottom-Up Tabulation (§15.2), `O(n²)` DP, with an `O(n log n)` binary-search optimization (`05-binary-search`).
- **Recognition clues:** "longest strictly increasing subsequence" is the defining LIS problem; both the `O(n²)` and `O(n log n)` solutions are standard to know.
- **Step-by-step reasoning:** `dp[i]` is the length of the longest increasing subsequence ending exactly at index `i`, computed as `1 + max(dp[j] for j < i if nums[j] < nums[i])`, or `1` if no such `j` exists. The final answer is `max(dp)`. The faster approach instead maintains a list `tails`, where `tails[k]` is the smallest possible tail value of any increasing subsequence of length `k + 1`; each new number either extends `tails` (if it's larger than everything in it) or replaces the first entry it's `<=`, found via binary search.
- **Complexity:** Time `O(n²)` for the direct DP, `O(n log n)` for the binary-search version; Space `O(n)` for either.
- python:
```python
import bisect

def length_of_lis(nums: list[int]) -> int:
    tails = []
    for num in nums:
        idx = bisect.bisect_left(tails, num)
        if idx == len(tails):
            tails.append(num)          # num extends the longest subsequence so far
        else:
            tails[idx] = num           # num replaces the first tail >= it, keeping tails minimal
    return len(tails)
```
- Common mistakes: misinterpreting `tails` as an actual valid subsequence (it isn't — it only tracks the smallest possible tail per length, which is sufficient for computing the *length* of the LIS, but not for reconstructing the actual subsequence without extra bookkeeping); using `bisect_right` instead of `bisect_left`, which would incorrectly allow equal values to extend a *strictly* increasing subsequence.
- Alternative approaches: the `O(n²)` DP is simpler to derive and prove correct first; reach for the binary-search optimization once the direct DP is understood and the input size demands better than quadratic time.

---

### Partition Equal Subset Sum (LC 416) — Medium

- **Pattern identification:** Knapsack Basics (§15.3), 0/1 variant, boolean "can we reach exactly this sum" framing.
- **Recognition clues:** "split into two subsets of equal sum" reduces to "does some subset sum to exactly `total / 2`," a boolean 0/1 knapsack (each number used at most once).
- **Step-by-step reasoning:** if the total sum is odd, an equal split is impossible immediately. Otherwise, compute a boolean `dp[s]` meaning "is sum `s` achievable using some subset of the numbers seen so far." For each number, update reachable sums from high to low (to avoid reusing the same number twice within one pass, the 0/1 knapsack space-optimization rule from §15.3).
- **Complexity:** Time `O(n * target)`, Space `O(target)`.
- python:
```python
def can_partition(nums: list[int]) -> bool:
    total = sum(nums)
    if total % 2 != 0:
        return False

    target = total // 2
    dp = [False] * (target + 1)
    dp[0] = True

    for num in nums:
        for s in range(target, num - 1, -1):    # high to low: avoid reusing num twice
            dp[s] = dp[s] or dp[s - num]

    return dp[target]
```
- Common mistakes: iterating the sum range from low to high instead of high to low, which allows the same number to be used multiple times within a single pass — turning this into an (incorrect, for this problem) unbounded knapsack instead of 0/1.
- Alternative approaches: a 2D `dp[i][s]` table (explicit item dimension) is easier to reason about for beginners and avoids the iteration-direction subtlety entirely, at the cost of `O(n * target)` space instead of `O(target)`.

---

<!-- nav:bottom -->
**◀ Previous:** [1D Dynamic Programming — Practice](04-practice.md) · **Next ▶:** [2D Dynamic Programming — Basics](../16-2d-dynamic-programming/01-basics.md)
