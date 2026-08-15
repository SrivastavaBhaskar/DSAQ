[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Greedy — Practice](04-practice.md) · **Next ▶:** [Graphs — Basics](../13-graphs/01-basics.md)

## 12. Greedy

---

### Jump Game (LC 55) — Medium

- **Pattern identification:** Greedy Reachability (§12.4), the plain "is the end reachable at all" variant.
- **Recognition clues:** "can you reach the last index" with a per-index max-jump value is the base reachability shape, without the added "in how many jumps" counting Jump Game II asks for.
- **Step-by-step reasoning:** maintain `farthest`, the farthest index reachable using any combination of jumps seen so far. Scan left to right; if the current index ever exceeds `farthest`, nothing seen so far can reach this far, so the end is unreachable. Otherwise update `farthest = max(farthest, i + nums[i])`. Reaching the end of the scan without that failure means the last index was always within `farthest`.
- **Complexity:** Time `O(n)`, Space `O(1)`.
- python:
```python
def can_jump(nums: list[int]) -> bool:
    farthest = 0
    for i, num in enumerate(nums):
        if i > farthest:
            return False
        farthest = max(farthest, i + num)
    return True
```
- Common mistakes: checking `i >= farthest` instead of `i > farthest`, which incorrectly rejects the index that exactly reaches the current frontier (landing exactly on `farthest` is still valid — it's the boundary case, not a failure); trying to simulate every jump sequence instead of tracking the single running maximum.
- Alternative approaches: working backward from the last index, checking whether each preceding index can "absorb" it into a new provisional goal, arrives at the same answer but is less direct than the forward scan.

---

### Jump Game II (LC 45) — Medium

- **Pattern identification:** Greedy Reachability (§12.4), the minimum-steps variant with a level-boundary counter layered on top of plain reachability.
- **Recognition clues:** "minimum jumps to reach the end" with reachability determined by `nums[i]` at each index.
- **Step-by-step reasoning:** scan the array maintaining `current_end` (the farthest index reachable using the jumps counted so far) and `farthest` (the farthest index reachable with one more jump from anything seen so far). When the scan reaches `current_end`, a new jump is required — increment the counter and advance `current_end` to `farthest`.
- **Complexity:** Time `O(n)`, Space `O(1)`.
- python:
```python
def jump(nums: list[int]) -> int:
    jumps = 0
    current_end = 0
    farthest = 0

    for i in range(len(nums) - 1):
        farthest = max(farthest, i + nums[i])
        if i == current_end:
            jumps += 1
            current_end = farthest

    return jumps
```
- Common mistakes: iterating through the full array including the last index in the "trigger a jump" check, which can cause one extra unnecessary jump count at the very end.
- Alternative approaches: BFS treating each index as a graph node (edges to every reachable index) works conceptually but is far slower in practice than the greedy linear scan.

---

### Gas Station (LC 134) — Medium

- **Pattern identification:** Exchange Argument (§12.2), single-pass elimination.
- **Recognition clues:** "find the starting station enabling a full circuit" with a global feasibility guarantee (`sum(gas) >= sum(cost)`) is the signature of this sub-pattern.
- **Step-by-step reasoning:** if total gas is less than total cost, no solution exists. Otherwise, scan once, tracking a running total (`gas[i] - cost[i]`). Whenever the running total goes negative, none of the starting points since the last reset could have worked, so reset the candidate start to the next index and zero the running total. The final candidate start is guaranteed valid given the feasibility check passed.
- **Complexity:** Time `O(n)`, Space `O(1)`.
- python:
```python
def can_complete_circuit(gas: list[int], cost: list[int]) -> int:
    if sum(gas) < sum(cost):
        return -1

    total = 0
    start = 0
    for i in range(len(gas)):
        total += gas[i] - cost[i]
        if total < 0:
            start = i + 1
            total = 0

    return start
```
- Common mistakes: trying every starting index with a full `O(n)` simulation each, giving `O(n²)` instead of the intended `O(n)`; forgetting the upfront feasibility check (though the loop actually still produces a correct `start` value even without it, the check is what confirms a solution *exists* at all).
- Alternative approaches: none simpler — this single-pass elimination is the standard optimal solution.

---

### Boats to Save People (LC 881) — Medium

- **Pattern identification:** Exchange Argument (§12.2), via a sorted two-pointer pairing rule.
- **Recognition clues:** "pair at most two people per boat under a weight limit, minimize boats" with each person needing exactly one boat is a matching problem where always pairing the heaviest remaining person with the lightest remaining person is the provably optimal rule.
- **Step-by-step reasoning:** sort by weight. Use two pointers, one at the lightest remaining person and one at the heaviest. If the lightest and heaviest can share a boat (their combined weight fits the limit), pair them and advance both pointers; otherwise the heaviest person must go alone, advancing only that pointer. Either way, one boat is used per iteration. The exchange argument: the heaviest remaining person needs a boat regardless, so pairing them with *someone* is never worse than sending them alone, and the lightest remaining person is the safest possible partner (least likely to make the pair exceed the limit).
- **Complexity:** Time `O(n log n)` for the sort, Space `O(1)` extra.
- python:
```python
def num_rescue_boats(people: list[int], limit: int) -> int:
    people.sort()
    i, j = 0, len(people) - 1
    boats = 0

    while i <= j:
        if people[i] + people[j] <= limit:
            i += 1           # lightest can share this boat with the heaviest
        j -= 1                # the heaviest always leaves on this boat, paired or not
        boats += 1

    return boats
```
- Common mistakes: incrementing `boats` inside the `if` branch only, forgetting that a boat is used on *every* iteration regardless of whether a pair was formed; trying to pair the heaviest with the second-heaviest (or any rule other than heaviest-with-lightest), which doesn't minimize boats in general.
- Alternative approaches: a greedy simulation using a two-ended deque after sorting achieves the same result with equivalent complexity — the core idea (heaviest always paired with lightest-that-fits) doesn't change.

---

### Merge Triplets to Form Target Triplet (LC 1899) — Medium

- **Pattern identification:** greedy filtering — discard any candidate that could never contribute, then check whether what's left can cover every position.
- **Recognition clues:** "merge some subset of triplets (taking the max at each position) to exactly form a target" means any triplet with a component *larger* than the target's corresponding component can never be used — it would always push that position's merged max past the target.
- **Step-by-step reasoning:** for each triplet, if any of its three values exceeds the target's value at that same position, discard it entirely — merging it in would overshoot the target on that position and can never be undone (merging only ever takes a max, never reduces). Among the remaining (safe) triplets, track which of the target's three positions have been *exactly* matched by at least one safe triplet. If all three positions get matched by some combination of safe triplets, the target is achievable.
- **Complexity:** Time `O(n)`, Space `O(1)`.
- python:
```python
def merge_triplets(triplets: list[list[int]], target: list[int]) -> bool:
    achievable = [False, False, False]

    for triplet in triplets:
        if any(triplet[i] > target[i] for i in range(3)):
            continue          # would overshoot the target on some position; unusable

        for i in range(3):
            if triplet[i] == target[i]:
                achievable[i] = True

    return all(achievable)
```
- Common mistakes: trying to actually simulate merging triplets together (tracking a running merged triplet) instead of recognizing that only *safe* triplets matter, and only whether each target position gets matched by *some* safe triplet — a full merge simulation is unnecessary extra work; forgetting to discard triplets with an overshooting component, which can make an unreachable target look achievable.
- Alternative approaches: none structurally different — every efficient solution reduces to "filter out triplets that overshoot, then check position coverage among what remains."

---

### Hand of Straights (LC 846) — Medium

- **Pattern identification:** greedy grouping, smallest-remaining-first, backed by a frequency map and sorted keys.
- **Recognition clues:** "group into consecutive runs of size W" needs a canonical, forced choice of where each group starts — always the smallest remaining card.
- **Step-by-step reasoning:** build a frequency count. Repeatedly take the smallest remaining card as the start of a new group, and greedily consume `W` consecutive values from it, decrementing counts (and removing exhausted values). If any required consecutive value is unavailable, the hand can't be grouped.
- **Complexity:** Time `O(n log n)` for sorting distinct values (using a min-heap or sorted keys), Space `O(n)`.
- python:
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
                return False        # missing a required consecutive card
            counts[card] -= 1

    return True
```
- Common mistakes: not handling the case where the smallest remaining key's count has dropped to zero but it's still sitting at the top of the heap (must be popped/skipped, not treated as available); forgetting the divisibility check (`len(hand) % group_size != 0`) as a fast up-front rejection.
- Alternative approaches: using `sorted(counts)` instead of a heap works identically since the full key set is known up front and doesn't need incremental insertion — a heap is more natural when values might stream in, but a sorted list is equally valid here.

---

### Partition Labels (LC 763) — Medium

- **Pattern identification:** Boundary Extension Partitioning (§12.5).
- **Recognition clues:** "each letter appears in only one part" combined with "maximize the number of parts" is a greedy boundary-extension problem — a part can only end once every occurrence of every letter inside it has been accounted for.
- **Step-by-step reasoning:** precompute the last occurrence index of every character. Scan the string, extending the current partition's end to `max(current_end, last_occurrence[char])` for each character seen. When the scan index reaches `current_end`, the partition is complete — record its length and start a new one.
- **Complexity:** Time `O(n)`, Space `O(1)` (bounded alphabet for the last-occurrence map).
- python:
```python
def partition_labels(s: str) -> list[int]:
    last_occurrence = {char: i for i, char in enumerate(s)}

    result = []
    start = end = 0
    for i, char in enumerate(s):
        end = max(end, last_occurrence[char])
        if i == end:
            result.append(end - start + 1)
            start = i + 1

    return result
```
- Common mistakes: forgetting that `end` must track the *maximum* last-occurrence seen so far within the current partition, not just the current character's last occurrence — a partition can't close until every character inside it is fully accounted for.
- Alternative approaches: none simpler — this greedy boundary-extension scan is the standard, optimal solution.

---

### Candy (LC 135) — Hard

- **Pattern identification:** Exchange Argument (§12.2), applied via two independent one-directional greedy passes instead of a single scan.
- **Recognition clues:** "every child with a higher rating than a neighbor must get more candy than that neighbor" is a *local* constraint that has to hold simultaneously on both sides of every child — a single left-to-right (or right-to-left) pass alone can't satisfy both directions at once.
- **Step-by-step reasoning:** start every child with 1 candy (the minimum possible). In a left-to-right pass, whenever a child's rating exceeds their left neighbor's, give them one more candy than that neighbor — this satisfies the "higher than left neighbor" constraint everywhere. In a right-to-left pass, whenever a child's rating exceeds their right neighbor's, they need *at least* one more candy than that neighbor too — take the `max` of what the left pass already gave them and what the right constraint now requires, rather than overwriting. Summing the final per-child candy counts gives the minimum total.
- **Complexity:** Time `O(n)`, Space `O(n)` for the candy counts.
- python:
```python
def candy(ratings: list[int]) -> int:
    n = len(ratings)
    candies = [1] * n

    for i in range(1, n):
        if ratings[i] > ratings[i - 1]:
            candies[i] = candies[i - 1] + 1

    for i in range(n - 2, -1, -1):
        if ratings[i] > ratings[i + 1]:
            candies[i] = max(candies[i], candies[i + 1] + 1)

    return sum(candies)
```
- Common mistakes: overwriting `candies[i]` in the right-to-left pass instead of taking the `max` with what the left-to-right pass already assigned — overwriting can silently violate the left-neighbor constraint that the first pass had already correctly satisfied; running only one directional pass, which can't simultaneously satisfy both a child's left and right constraints.
- Alternative approaches: a single-pass solution using slope-tracking (counting the length of the current ascending/descending run and applying a triangular-number formula) achieves `O(1)` extra space, but is significantly trickier to get right than the two-pass version shown here.

---

### Valid Parenthesis String (LC 678) — Medium

- **Pattern identification:** greedy range-tracking, an extension of Basic Stack (`04-stack` §4.1) validity checking to handle a wildcard.
- **Recognition clues:** "'*' can be '(', ')', or empty" means a single stack-based balance count no longer works — instead, track a *range* of possible balances.
- **Step-by-step reasoning:** maintain `lo` (the minimum possible number of unmatched open parens, treating every `*` as `)` or empty when it helps minimize) and `hi` (the maximum possible, treating every `*` as `(` when it helps maximize). If `hi` ever drops below 0, no assignment of `*` can keep the string valid — fail immediately. At the end, the string is valid if `lo` can reach exactly 0 (clamp `lo` at 0 throughout, since a negative low is never actually achievable, just "already covered").
- **Complexity:** Time `O(n)`, Space `O(1)`.
- python:
```python
def check_valid_string(s: str) -> bool:
    lo = hi = 0     # range of possible open-paren counts

    for char in s:
        if char == "(":
            lo += 1
            hi += 1
        elif char == ")":
            lo -= 1
            hi -= 1
        else:  # '*'
            lo -= 1    # treat as ')'
            hi += 1    # treat as '('

        if hi < 0:
            return False    # too many ')' even in the best case
        lo = max(lo, 0)     # can't have negative unmatched opens; clamp

    return lo == 0
```
- Common mistakes: forgetting to clamp `lo` at 0, which can cause a false negative later when `*` could have been used as empty to "absorb" an excess close-paren interpretation; not returning `False` early when `hi < 0`, missing a clear invalidity signal as soon as it's detected.
- Alternative approaches: a DP solution tracking all achievable balance values in a set at each position is more obviously correct to prove but strictly more expensive (`O(n²)`) than the greedy range-tracking approach.

---

<!-- nav:bottom -->
**◀ Previous:** [Greedy — Practice](04-practice.md) · **Next ▶:** [Graphs — Basics](../13-graphs/01-basics.md)
