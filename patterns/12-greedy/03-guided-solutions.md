[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Greedy — Pattern](02-pattern.md) · **Next ▶:** [Greedy — Practice](04-practice.md)

## 12. Greedy

Each entry below ends with a short **Sketch** — enough code to see the shape of the idea, not a full annotated walkthrough (that's what `05-practice-solutions.md` is for).

---

### Maximum Subarray (LC 53)

- **Why this problem matters:** it's the direct introduction to Kadane's Algorithm, and one of the most-cited "aha" moments in algorithm learning.
- **Which new idea it introduces:** the "extend or restart" decision at every position, and the proof sketch for why a negative running sum should always be discarded.
- **What to focus on while reading the solution:** work through *why* `current = max(num, current + num)` is correct — specifically, why it's never beneficial to keep a negative-sum prefix attached to a future subarray.
- **Key takeaway:** this exact recurrence — "extend if it helps, otherwise restart here" — reappears constantly, and understanding *why* it's greedy-correct (not just memorizing the line) makes many DP problems easier to recognize later.
- **Common mistakes:** resetting `current` to `0` instead of `num` when starting fresh, which silently allows an empty "subarray" to compete for the best sum even when all numbers are negative.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def max_sub_array(nums: list[int]) -> int:
    current = best = nums[0]
    for num in nums[1:]:
        current = max(num, current + num)   # extend, or restart here
        best = max(best, current)
    return best
```

---

### Jump Game (LC 55)

- **Why this problem matters:** it introduces a different flavor of greedy — instead of a running sum, you track the farthest reachable index, updated as you scan.
- **Which new idea it introduces:** the greedy invariant "the farthest index reachable so far" only ever grows, and the moment the current index exceeds it, the goal is provably unreachable.
- **What to focus on while reading the solution:** notice you never need to know the *exact path* taken to reach any index — only the running maximum of `i + nums[i]` across every index reachable so far.
- **Key takeaway:** many greedy reachability problems reduce to maintaining one running "how far can I possibly get" value, updated as you scan, rather than simulating every possible path.
- **Common mistakes:** trying to simulate actual jumps (backtracking or recursion) instead of recognizing the single running-maximum greedy invariant, leading to unnecessary exponential blowup.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def can_jump(nums: list[int]) -> bool:
    farthest = 0
    for i, num in enumerate(nums):
        if i > farthest:
            return False           # this index was never reachable
        farthest = max(farthest, i + num)
    return True
```

---

### Jump Game II (LC 45)

- **Why this problem matters:** it extends Jump Game's reachability idea to counting the *minimum number of jumps*, introducing an implicit BFS-by-levels flavor to the greedy scan.
- **Which new idea it introduces:** tracking two boundaries — the current jump's reachable range (`current_end`) and the farthest reachable with one more jump (`farthest`) — and incrementing the jump count only when the scan crosses `current_end`.
- **What to focus on while reading the solution:** notice the structure mirrors BFS level-order traversal (`07-trees` §7.2) — each "jump" is analogous to processing one level, and `current_end` is like the boundary of the current level.
- **Key takeaway:** greedy reachability problems that also ask "in how many steps" often hide a level-by-level (BFS-like) structure, even when implemented as a single linear scan.
- **Common mistakes:** incrementing the jump counter on every index update to `farthest` instead of only when `i` reaches `current_end`, which overcounts jumps.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def jump(nums: list[int]) -> int:
    jumps = 0
    current_end = farthest = 0

    for i in range(len(nums) - 1):
        farthest = max(farthest, i + nums[i])
        if i == current_end:            # forced to jump to stay in range
            jumps += 1
            current_end = farthest

    return jumps
```

---

### Gas Station (LC 134)

- **Why this problem matters:** it's the canonical exchange-argument problem, and shows how a global feasibility check plus a local greedy reset together solve what looks like it should need brute-force checking of every starting point.
- **Which new idea it introduces:** the insight that if the total gas is at least the total cost, a valid starting point is *guaranteed* to exist, and any segment where the running total goes negative can't contain a valid start — so you can safely jump past the whole segment at once.
- **What to focus on while reading the solution:** convince yourself why, once `total < 0` at some index `i`, none of the starting points between the last reset and `i` could possibly work either — this is the exchange-argument-style reasoning that makes the single-pass solution valid.
- **Key takeaway:** greedy correctness proofs often rely on showing "an entire range of candidates can be eliminated at once," not just "this one candidate is worse than that one."
- **Common mistakes:** checking every possible starting index with an `O(n)` simulation each (`O(n²)` total) instead of recognizing the single-pass elimination argument.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def can_complete_circuit(gas: list[int], cost: list[int]) -> int:
    if sum(gas) < sum(cost):
        return -1

    total = 0
    start = 0
    for i in range(len(gas)):
        total += gas[i] - cost[i]
        if total < 0:
            start = i + 1        # nothing since the last reset could work either
            total = 0

    return start
```

---

### Hand of Straights (LC 846)

- **Why this problem matters:** it combines greedy with a frequency map and a heap/sorted-order requirement, showing how greedy problems often need a supporting data structure, not just a loop.
- **Which new idea it introduces:** always starting a new group from the *smallest* remaining card — the greedy justification is that the smallest remaining card can only ever be the start of a group (nothing smaller than it remains to need it as a middle/end card).
- **What to focus on while reading the solution:** notice why processing cards from smallest to largest, and always trying to build a consecutive run starting exactly at the current smallest remaining card, is forced, not just convenient — any other choice risks stranding the smallest card unusable later.
- **Key takeaway:** when a greedy problem involves "grouping" or "using up" items, look for a always-uniquely-determined starting point (like "the smallest remaining value") that removes ambiguity about which choice to make.
- **Common mistakes:** not decrementing (or removing) a card's count from the frequency map after using it, which causes incorrect group counts on inputs with duplicate values.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
from collections import Counter
import heapq

def is_n_straight_hand(hand: list[int], group_size: int) -> bool:
    if len(hand) % group_size != 0:
        return False

    counts = Counter(hand)
    min_heap = list(counts.keys())
    heapq.heapify(min_heap)

    while min_heap:
        start = min_heap[0]
        if counts[start] == 0:
            heapq.heappop(min_heap)
            continue
        for card in range(start, start + group_size):
            if counts[card] == 0:
                return False
            counts[card] -= 1

    return True
```

---

<!-- nav:bottom -->
**◀ Previous:** [Greedy — Pattern](02-pattern.md) · **Next ▶:** [Greedy — Practice](04-practice.md)
