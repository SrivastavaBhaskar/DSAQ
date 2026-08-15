[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Two Pointers — Pattern](02-pattern.md) · **Next ▶:** [Two Pointers — Practice](04-practice.md)

## 2. Two Pointers

Study these in order — each one adds exactly one new wrinkle to the opposite-ends idea from `02-pattern.md`. Each entry ends with a short **Sketch** — enough code to see the shape of the idea, not a full annotated walkthrough (that's what `05-practice-solutions.md` is for).

---

### Valid Palindrome (LC 125)

- **Why this problem matters:** it's the simplest possible opposite-ends walkthrough, with the added task of filtering non-alphanumeric characters as you go.
- **Which new idea it introduces:** doing "cleanup" (skipping irrelevant characters) *inside* the pointer-movement loop rather than pre-processing the whole string first.
- **What to focus on while reading the solution:** the `while` loops that skip non-alphanumeric characters live *inside* the outer loop, advancing one pointer at a time — this avoids allocating a cleaned copy of the string.
- **Key takeaway:** two pointers don't require the input to already be in its "final" form — you can filter/normalize lazily as the pointers move.
- **Common mistakes:** building a fully cleaned string first (`O(n)` extra space) when the in-place skip achieves `O(1)` extra space just as easily.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def is_palindrome(s: str) -> bool:
    left, right = 0, len(s) - 1
    while left < right:
        while left < right and not s[left].isalnum():
            left += 1
        while left < right and not s[right].isalnum():
            right -= 1
        if s[left].lower() != s[right].lower():
            return False
        left += 1
        right -= 1
    return True
```

---

### Two Sum II - Input Array Is Sorted (LC 167)

- **Why this problem matters:** it's the direct proof that sortedness turns Two Sum from a hash-map problem into a two-pointer problem with `O(1)` extra space.
- **Which new idea it introduces:** using the *monotonic* relationship between pointer position and sum to decide which pointer moves, with no hash map at all.
- **What to focus on while reading the solution:** compare this to `01-arrays-and-hashing`'s Two Sum (LC 1) — same question, but the sorted precondition changes the optimal tool entirely.
- **Key takeaway:** always ask "is this sorted, or could I sort it without breaking the problem?" before defaulting to a hash map.
- **Common mistakes:** forgetting the problem wants 1-indexed positions in the answer, an easy off-by-one trap unrelated to the pattern itself.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def two_sum(numbers: list[int], target: int) -> list[int]:
    left, right = 0, len(numbers) - 1
    while left < right:
        total = numbers[left] + numbers[right]
        if total == target:
            return [left + 1, right + 1]
        elif total < target:
            left += 1
        else:
            right -= 1
    return []
```

---

### 3Sum (LC 15)

- **Why this problem matters:** it's the standard way an opposite-ends inner loop gets wrapped in an outer loop to solve a higher-dimensional version of the same question.
- **Which new idea it introduces:** fixing one element with an outer loop, then running Two Sum II's exact two-pointer logic on the remaining sorted sub-array — and skipping duplicates at *two* levels (outer loop and inner pointers) to avoid repeated triplets.
- **What to focus on while reading the solution:** the duplicate-skipping logic is the crux of this problem; trace through an input with repeated values by hand to see why naive code would emit the same triplet multiple times.
- **Key takeaway:** "fix one, two-pointer the rest" generalizes opposite-ends two pointers to any fixed number of elements (4Sum fixes two and two-pointers the remaining pair).
- **Common mistakes:** skipping duplicates incorrectly — you must skip *after* using a value, not before, and you must do it for all three positions independently.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def three_sum(nums: list[int]) -> list[list[int]]:
    nums.sort()
    result = []
    for i in range(len(nums) - 2):
        if i > 0 and nums[i] == nums[i - 1]:
            continue
        left, right = i + 1, len(nums) - 1
        while left < right:
            total = nums[i] + nums[left] + nums[right]
            if total == 0:
                result.append([nums[i], nums[left], nums[right]])
                left += 1
                right -= 1
                while left < right and nums[left] == nums[left - 1]:
                    left += 1
            elif total < 0:
                left += 1
            else:
                right -= 1
    return result
```

---

### Container With Most Water (LC 11)

- **Why this problem matters:** it introduces the "maintain a running best, and move only one pointer per step" flavor of opposite-ends, where there's no exact target to match.
- **Which new idea it introduces:** the greedy justification for *why* you always move the pointer at the shorter line — moving the taller line's pointer can only ever decrease or maintain the width-limited area, never help.
- **What to focus on while reading the solution:** convince yourself of the greedy proof (moving the shorter side is the only move that could possibly increase area) rather than just memorizing "move the shorter pointer."
- **Key takeaway:** opposite-ends two pointers doesn't require searching for an exact match — it also works for optimization problems where you track a running maximum/minimum as the window narrows.
- **Common mistakes:** trying all pairs of lines (`O(n²)`) because the greedy insight isn't obvious at first glance — the pattern recognition here is subtler than a plain sum comparison.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def max_area(height: list[int]) -> int:
    left, right = 0, len(height) - 1
    best = 0
    while left < right:
        best = max(best, (right - left) * min(height[left], height[right]))
        if height[left] < height[right]:
            left += 1
        else:
            right -= 1
    return best
```

---

### Trapping Rain Water (LC 42)

- **Why this problem matters:** it's the hardest problem in this topic, and shows two pointers combined with running "best so far" state on *both* sides simultaneously.
- **Which new idea it introduces:** tracking `left_max` and `right_max` as you move inward, and realizing that water trapped at any position is bounded by the *smaller* of the two maxes seen from either side.
- **What to focus on while reading the solution:** the key insight is that you don't need the exact max height on the far side — only that it's at least as large as the near side's max, which is enough information to safely resolve the shorter side's contribution.
- **Key takeaway:** two pointers can carry more than one piece of running state (here, two running maxima) as long as each step's decision is still justified by what's already known.
- **Common mistakes:** trying to precompute left-max and right-max arrays first (a valid `O(n)` time, `O(n)` space solution) without realizing the two-pointer version gets the same time complexity in `O(1)` space.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def trap(height: list[int]) -> int:
    left, right = 0, len(height) - 1
    left_max, right_max = 0, 0
    water = 0
    while left < right:
        if height[left] < height[right]:
            left_max = max(left_max, height[left])
            water += left_max - height[left]
            left += 1
        else:
            right_max = max(right_max, height[right])
            water += right_max - height[right]
            right -= 1
    return water
```

---

### Sort Colors (LC 75)

- **Why this problem matters:** it's the introductory three-way partition problem, and the direct source of the `low`/`mid`/`high` pointer template from `02-pattern.md` §2.3.
- **Which new idea it introduces:** using *three* pointers over a single array at once, each marking the boundary of a different region ("known small," "not yet examined," "known large"), rather than two pointers marking just two regions.
- **What to focus on while reading the solution:** notice the asymmetry in how the pointers advance — swapping with `low` is always safe to follow with `mid += 1` (the region before `mid` has already been fully vetted), but swapping with `high` is *not* safe to follow with `mid += 1`, since the newly swapped-in value at `mid` hasn't been examined yet.
- **Key takeaway:** not every multi-pointer problem is "two pointers plus an outer loop" — some genuinely need three simultaneous pointers tracking three regions, and the trickiest part is getting each pointer's advance rule individually correct.
- **Common mistakes:** advancing `mid` after every swap unconditionally, which skips checking the value just swapped in from the "high" region.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def sort_colors(nums: list[int]) -> None:
    low, mid, high = 0, 0, len(nums) - 1
    while mid <= high:
        if nums[mid] == 0:
            nums[low], nums[mid] = nums[mid], nums[low]
            low += 1
            mid += 1
        elif nums[mid] == 1:
            mid += 1
        else:
            nums[mid], nums[high] = nums[high], nums[mid]
            high -= 1     # do NOT advance mid here
```

---

### Boats to Save People (LC 881)

- **Why this problem matters:** it's a second "running best, move the pointer that must move" opposite-ends problem (like Container With Most Water), but the greedy justification is different enough to be worth comparing side by side.
- **Which new idea it introduces:** pairing the *heaviest* remaining person with the *lightest* remaining person whenever they fit together in one boat — a greedy rule justified by the fact that the heaviest person needs a boat regardless, so it can never hurt to pair them with whichever remaining person is easiest to accommodate alongside them.
- **What to focus on while reading the solution:** notice the pointer movement rule: `right` (heaviest) always moves inward by one, every iteration, because that person always gets a boat; `left` (lightest) only moves inward when it can be paired with the current `right` — otherwise the heaviest person simply takes a boat alone.
- **Key takeaway:** greedy, opposite-ends "pair the extremes" reasoning (heaviest with lightest, tallest with shortest, etc.) recurs across many problems — the proof pattern is usually "the extreme element is committed either way, so pair it with whatever costs least to also satisfy."
- **Common mistakes:** trying to pair the two heaviest or two lightest people together instead of one from each end, which doesn't minimize the number of boats needed.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def num_rescue_boats(people: list[int], limit: int) -> int:
    people.sort()
    left, right = 0, len(people) - 1
    boats = 0
    while left <= right:
        if people[left] + people[right] <= limit:
            left += 1          # lightest person paired successfully
        right -= 1              # heaviest person always gets a boat
        boats += 1
    return boats
```

---

<!-- nav:bottom -->
**◀ Previous:** [Two Pointers — Pattern](02-pattern.md) · **Next ▶:** [Two Pointers — Practice](04-practice.md)
