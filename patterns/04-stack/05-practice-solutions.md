[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Stack — Practice](04-practice.md) · **Next ▶:** [Binary Search — Basics](../05-binary-search/01-basics.md)

## 4. Stack

---

### Evaluate Reverse Polish Notation (LC 150) — Medium

- **Pattern identification:** Basic Stack (§4.1), expression evaluation.
- **Recognition clues:** postfix ("reverse Polish") notation is defined by "operator comes after its operands," which a stack evaluates in one linear pass.
- **Step-by-step reasoning:** scan tokens left to right. Numbers get pushed. An operator pops the top two numbers — the second-popped is the left operand, the first-popped is the right operand — computes the result, and pushes it back. After the last token, exactly one value remains: the answer.
- **Complexity:** Time `O(n)`, Space `O(n)`.
- python:
```python
def eval_rpn(tokens: list[str]) -> int:
    stack = []
    ops = {
        "+": lambda a, b: a + b,
        "-": lambda a, b: a - b,
        "*": lambda a, b: a * b,
        "/": lambda a, b: int(a / b),   # truncate toward zero, per problem spec
    }

    for token in tokens:
        if token in ops:
            b = stack.pop()              # right operand (pushed second)
            a = stack.pop()              # left operand (pushed first)
            stack.append(ops[token](a, b))
        else:
            stack.append(int(token))

    return stack[-1]
```
- Common mistakes: using `a // b` for division, which rounds toward negative infinity in Python instead of truncating toward zero as the problem requires for negative results; swapping `a` and `b` on subtraction/division.
- Alternative approaches: a recursive expression-tree evaluator works too, but is strictly more code for an already-linear postfix format.

---

### Generate Parentheses (LC 22) — Medium

- **Pattern identification:** Basic Stack (§4.1) used as the "current path" of choices, combined with backtracking (see `10-backtracking`).
- **Recognition clues:** "all combinations of well-formed parentheses" needs every valid string built incrementally, tracking open/close counts the same way a validity-checking stack would.
- **Step-by-step reasoning:** build strings character by character, choosing to add `(` whenever the open-count is below `n`, and `)` whenever the close-count is below the open-count (mirroring exactly the validity rule a matching stack enforces). A path is complete once its length reaches `2n`.
- **Complexity:** Time `O(4ⁿ / √n)` (the count of valid sequences, Catalan-number bound), Space `O(n)` for recursion depth per path.
- python:
```python
def generate_parenthesis(n: int) -> list[str]:
    result = []

    def backtrack(path: list[str], open_count: int, close_count: int) -> None:
        if len(path) == 2 * n:
            result.append("".join(path))
            return
        if open_count < n:
            path.append("(")
            backtrack(path, open_count + 1, close_count)
            path.pop()                          # undo, try the other choice
        if close_count < open_count:
            path.append(")")
            backtrack(path, open_count, close_count + 1)
            path.pop()

    backtrack([], 0, 0)
    return result
```
- Common mistakes: allowing `)` whenever `close_count < n` instead of `close_count < open_count` — the latter is what guarantees every prefix stays valid (never more closers than openers), which is the stack-balance invariant from Valid Parentheses.
- Alternative approaches: iteratively building up strings level by level (BFS-style) works too, but uses more memory holding all partial strings at once.

---

### Daily Temperatures (LC 739) — Medium

- **Pattern identification:** Monotonic Stack (§4.2), "next greater element as a distance."
- **Recognition clues:** "days until a warmer temperature" is next-greater-element phrased as an index distance.
- **Step-by-step reasoning:** maintain a stack of indices whose temperatures are not yet resolved, kept in decreasing order of temperature. When the current day's temperature exceeds the temperature at the stack's top index, that's the answer for the popped index — set `result[popped] = current_index - popped`. Push the current index and continue.
- **Complexity:** Time `O(n)`, Space `O(n)`.
- python:
```python
def daily_temperatures(temperatures: list[int]) -> list[int]:
    result = [0] * len(temperatures)
    stack = []  # indices, temperatures decreasing from bottom to top

    for i, temp in enumerate(temperatures):
        while stack and temperatures[stack[-1]] < temp:
            prev_index = stack.pop()
            result[prev_index] = i - prev_index
        stack.append(i)

    return result
```
- Common mistakes: storing temperatures instead of indices, which loses the ability to compute a distance; using `O(n²)` brute force by scanning forward from each day.
- Alternative approaches: scanning right-to-left while maintaining "next warmer day for each possible temperature value" in an array of size 101 (temperatures are bounded) is a neat `O(n)` alternative that avoids an explicit stack.

---

### Car Fleet (LC 853) — Medium

- **Pattern identification:** Basic Stack (§4.1) used to merge/absorb slower-arriving groups, after sorting by position.
- **Recognition clues:** "cars form a fleet if a faster car catches up to a slower one ahead" combined with "how many fleets reach the destination" is a stack-of-unresolved-groups problem once sorted by starting position.
- **Step-by-step reasoning:** sort cars by position, closest to the target last, since a car can only be caught by cars *behind* it. Process from the car closest to the target backward; compute each car's arrival time. If the current car's arrival time is greater than the time on top of the stack, it can never catch up (it forms its own new fleet, so push its time). Otherwise, it merges into the fleet ahead of it (don't push — it arrives at the same time as that fleet or sooner, so it's absorbed).
- **Complexity:** Time `O(n log n)` for the sort, Space `O(n)`.
- python:
```python
def car_fleet(target: int, position: list[int], speed: list[int]) -> int:
    cars = sorted(zip(position, speed), reverse=True)  # closest to target first
    stack = []  # arrival times of fleets already formed

    for pos, spd in cars:
        arrival_time = (target - pos) / spd
        if not stack or arrival_time > stack[-1]:
            stack.append(arrival_time)   # this car forms a new fleet
        # else: it catches up to the fleet ahead, merges, doesn't push

    return len(stack)
```
- Common mistakes: sorting in the wrong direction (must process from closest-to-target to farthest, since a fleet's speed is capped by the slowest, closest car it merges into); comparing with `>=` instead of `>`, which would incorrectly merge two cars arriving at exactly the same time as if only one were faster (arriving at the same time still means no fleet was actually formed and it should merge — worth tracing by hand).
- Alternative approaches: none simpler — the sort-then-single-pass-with-a-stack structure is the standard solution.

---

### Largest Rectangle in Histogram (LC 84) — Hard

- **Pattern identification:** Monotonic Stack (§4.2), area computation on pop.
- **Recognition clues:** "largest rectangle" over a sequence of bar heights, with an `O(n)`-or-better expectation, is the signature use case for a monotonic stack that computes areas at pop time.
- **Step-by-step reasoning:** maintain a stack of indices with strictly increasing heights. When a shorter bar arrives, pop taller bars — each popped bar's rectangle has its height fixed (the popped bar's height), its right boundary at the current index, and its left boundary at whatever index is now exposed on top of the stack (or the very start, if the stack becomes empty). Compute and track the max area at each pop. Appending a sentinel height of `0` at the end forces every remaining bar to be resolved.
- **Complexity:** Time `O(n)`, Space `O(n)`.
- python:
```python
def largest_rectangle_area(heights: list[int]) -> int:
    stack = []  # indices, heights strictly increasing
    max_area = 0

    for i, h in enumerate(heights + [0]):   # sentinel forces final resolution
        while stack and heights[stack[-1]] >= h:
            height = heights[stack.pop()]
            width = i if not stack else i - stack[-1] - 1
            max_area = max(max_area, height * width)
        stack.append(i)

    return max_area
```
- Common mistakes: getting the width formula wrong — it must exclude both the current index (exclusive right boundary) and the now-exposed stack top (exclusive left boundary), hence the `- 1`; forgetting the sentinel `0`, which leaves bars still on the stack unresolved at the end.
- Alternative approaches: a divide-and-conquer approach (find the minimum bar, recurse on both sides) also solves it, but averages `O(n log n)` and degrades to `O(n²)` on adversarial input, making the stack approach strictly better.

---

### Baseball Game (LC 682) — Easy

- **Pattern identification:** Basic Stack (§4.1), replaying operations against recent history.
- **Recognition clues:** operations that reference "the previous score" or "the previous two scores" and can be "undone" (an invalid entry is removed) are a direct signal that recent history needs to stay accessible in order — exactly what a stack provides.
- **Step-by-step reasoning:** walk the operations in order. A number gets pushed directly. `"+"` pushes the sum of the top two existing scores. `"D"` pushes double the top score. `"C"` pops (invalidates) the most recent score. The final answer is the sum of everything left on the stack.
- **Complexity:** Time `O(n)`, Space `O(n)`.
- python:
```python
def cal_points(ops: list[str]) -> int:
    stack = []
    for op in ops:
        if op == "+":
            stack.append(stack[-1] + stack[-2])
        elif op == "D":
            stack.append(stack[-1] * 2)
        elif op == "C":
            stack.pop()
        else:
            stack.append(int(op))
    return sum(stack)
```
- Common mistakes: popping for `"+"` and `"D"` instead of just peeking — those operations add a *new* score derived from recent history, they don't remove anything; only `"C"` actually removes a score.
- Alternative approaches: none simpler — this is a direct simulation problem where the stack maps exactly onto "the record of valid scores so far."

---

### Next Greater Element I (LC 496) — Easy

- **Pattern identification:** Monotonic Stack (§4.2), combined with a hash map (`01-arrays-and-hashing` §1.1) to answer queries about a subset of the full array.
- **Recognition clues:** "next greater element" is the defining monotonic-stack phrase; the twist here is that the answer is needed only for a specific query list (`nums1`), which is a subset of the array actually being scanned (`nums2`).
- **Step-by-step reasoning:** run the standard monotonic-stack "next greater element" scan over `nums2`, but instead of writing results into an index-based array, write them into a hash map keyed by *value* (since `nums2`'s elements are guaranteed unique). Once the map is built, answer each query in `nums1` with a simple `O(1)` lookup, defaulting to `-1` for values with no next-greater element.
- **Complexity:** Time `O(n + m)` where `n = len(nums2)`, `m = len(nums1)`, Space `O(n)`.
- python:
```python
def next_greater_element(nums1: list[int], nums2: list[int]) -> list[int]:
    next_greater = {}
    stack = []
    for num in nums2:
        while stack and stack[-1] < num:
            next_greater[stack.pop()] = num
        stack.append(num)

    return [next_greater.get(num, -1) for num in nums1]
```
- Common mistakes: re-scanning `nums2` from scratch for every value in `nums1` (`O(n * m)`) instead of precomputing the full next-greater mapping once and then answering every query in `O(1)`.
- Alternative approaches: building an index-based `result` array (as in the generic template) also works, then mapping `nums2`'s values to their results — functionally identical to keying the map by value directly, just with an extra indirection.

---

### Decode String (LC 394) — Medium

- **Pattern identification:** Basic Stack (§4.1), handling nested structure via two parallel stacks.
- **Recognition clues:** "nested `k[encoded_string]` patterns" (brackets that can contain other bracketed groups) is a nesting problem, and nesting is the Basic Stack pattern's core signature.
- **Step-by-step reasoning:** maintain two stacks — one for pending repeat-counts, one for pending partial strings built so far. Digits accumulate into a running count; letters accumulate into a running string. On `[`, push the current count and string onto their stacks and reset both (starting a fresh "layer"). On `]`, pop the saved count and string, and combine them as `saved_string + count * current_string` — this is where the "undo" happens, resuming the outer layer's context with the just-closed inner result folded in.
- **Complexity:** Time `O(n * max_repeat)` in the worst case (the output itself can be exponentially large relative to input length), Space `O(n)`.
- python:
```python
def decode_string(s: str) -> str:
    count_stack = []
    string_stack = []
    current_string = ""
    current_count = 0

    for char in s:
        if char.isdigit():
            current_count = current_count * 10 + int(char)
        elif char == "[":
            count_stack.append(current_count)
            string_stack.append(current_string)
            current_count = 0
            current_string = ""
        elif char == "]":
            prev_string = string_stack.pop()
            repeat = count_stack.pop()
            current_string = prev_string + current_string * repeat
        else:
            current_string += char

    return current_string
```
- Common mistakes: forgetting that a repeat count can be more than one digit (e.g. `"12[a]"`), which requires the `current_count * 10 + int(char)` accumulation rather than treating each digit independently; mixing up which stack (count vs. string) gets popped first when resolving `]` — always pop the string first if the combination formula expects it in that order, and be consistent.
- Alternative approaches: a recursive-descent parser (treating `[...]` as a sub-expression to parse recursively) solves this just as naturally, effectively using the *call stack* instead of an explicit one — a good illustration of how "use a stack" and "use recursion" are often two implementations of the identical underlying idea.

---

### Asteroid Collision (LC 735) — Medium

- **Pattern identification:** Basic Stack (§4.1), simulating pairwise resolution against the most recent unresolved item.
- **Recognition clues:** "asteroids moving in opposite directions collide, smaller explodes" is a sequential collision-resolution problem where each new asteroid only ever needs to be checked against the most recently surviving one — the defining Basic Stack shape.
- **Step-by-step reasoning:** walk asteroids left to right, using a stack to hold survivors moving right (positive) that haven't yet collided with anything. A new right-moving asteroid always gets pushed (no possible collision yet). A new left-moving asteroid can collide with the stack's top (if it's moving right): resolve the collision — the smaller magnitude explodes, equal magnitudes both explode, and if the current asteroid survives, keep checking it against what's now exposed on the stack (a `while` loop, since it may destroy multiple right-movers in a row).
- **Complexity:** Time `O(n)` (each asteroid pushed and popped at most once), Space `O(n)`.
- python:
```python
def asteroid_collision(asteroids: list[int]) -> list[int]:
    stack = []
    for asteroid in asteroids:
        alive = True
        while alive and asteroid < 0 and stack and stack[-1] > 0:
            if stack[-1] < -asteroid:
                stack.pop()          # top explodes, current asteroid keeps going
                continue
            elif stack[-1] == -asteroid:
                stack.pop()          # both explode
            alive = False             # current asteroid explodes (or both did)
        if alive:
            stack.append(asteroid)
    return stack
```
- Common mistakes: only checking the current asteroid against the stack's top *once* instead of in a `while` loop, which misses cases where a single left-moving asteroid destroys multiple smaller right-movers in a row; forgetting that two right-moving (or two left-moving) asteroids can never collide, since they move in the same direction at the same fixed speed.
- Alternative approaches: none simpler — the sequential, most-recent-survivor-only nature of collisions makes a stack the natural and standard tool here.

---

### Remove K Digits (LC 402) — Medium

- **Pattern identification:** Monotonic Stack (§4.2), greedy digit removal for the smallest result.
- **Recognition clues:** "remove k digits to form the smallest number" while preserving relative digit order is a monotonic-stack problem: to minimize the result, remove a digit whenever it's larger than the digit that would otherwise follow it (a locally worse leading digit).
- **Step-by-step reasoning:** maintain an increasing-digit stack. For each new digit, while the stack's top is larger than the current digit *and* removals remain available, pop it (removing a digit is always beneficial when it lets a smaller digit take an earlier, more significant position). Push the current digit. After the scan, if removals still remain, remove them from the end (the largest-position digits, since the stack is already increasing). Finally, strip leading zeros and handle the empty-result edge case.
- **Complexity:** Time `O(n)`, Space `O(n)`.
- python:
```python
def remove_kdigits(num: str, k: int) -> str:
    stack = []
    for digit in num:
        while k > 0 and stack and stack[-1] > digit:
            stack.pop()
            k -= 1
        stack.append(digit)

    stack = stack[:len(stack) - k] if k > 0 else stack   # remove any leftover from the end
    result = "".join(stack).lstrip("0")
    return result if result else "0"
```
- Common mistakes: forgetting to remove leftover `k` from the *end* of the stack after the main scan (this happens when the number's digits are already non-decreasing, e.g. `"12345"` with `k=2`, so no pops occur during the scan); forgetting to strip leading zeros, or forgetting the `"0"` fallback when the result strips down to nothing.
- Alternative approaches: brute-force trying every combination of k digits to remove is exponential and infeasible for any meaningful input size — the greedy monotonic-stack approach is the standard, expected solution.

---

<!-- nav:bottom -->
**◀ Previous:** [Stack — Practice](04-practice.md) · **Next ▶:** [Binary Search — Basics](../05-binary-search/01-basics.md)
