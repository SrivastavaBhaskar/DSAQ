[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Two Pointers — Practice](04-practice.md) · **Next ▶:** [Sliding Window — Basics](../03-sliding-window/01-basics.md)

## 2. Two Pointers

---

### Valid Palindrome II (LC 680) — Easy

- **Pattern identification:** Opposite Ends (§2.1), with a one-time "branch and retry" when a mismatch is found.
- **Recognition clues:** "palindrome with at most one removal allowed" is a direct extension of the basic palindrome check.
- **Step-by-step reasoning:** run opposite-end pointers inward as usual. The moment characters mismatch, you have exactly two options: skip the left character or skip the right character. Try both remaining sub-strings for palindrome-ness; if either works, the answer is true.
- **Complexity:** Time `O(n)` — the mismatch can happen at most once, and each branch is checked in `O(n)`.
- python:
```python
def valid_palindrome(s: str) -> bool:
    def is_palindrome_range(left: int, right: int) -> bool:
        while left < right:
            if s[left] != s[right]:
                return False
            left += 1
            right -= 1
        return True

    left, right = 0, len(s) - 1
    while left < right:
        if s[left] != s[right]:
            # try skipping either side once
            return is_palindrome_range(left + 1, right) or is_palindrome_range(left, right - 1)
        left += 1
        right -= 1
    return True
```
- Common mistakes: trying to remove more than one character by recursing into the mismatch handler again — the problem only allows a single removal, so the sub-check must be a plain, no-skip palindrome check.
- Alternative approaches: none simpler; a DP edit-distance-style solution exists but is unnecessary overkill here.

---

### Two Sum II — Input Array Is Sorted (LC 167) — Medium

- **Pattern identification:** Opposite Ends (§2.1).
- **Recognition clues:** sorted array + "find two numbers that sum to target" is the canonical trigger.
- **Step-by-step reasoning:** start pointers at both ends; the sum's relationship to the target tells you unambiguously which pointer to move, since moving `left` right only increases the sum and moving `right` left only decreases it.
- **Complexity:** Time `O(n)`, Space `O(1)`.
- python:
```python
def two_sum_sorted(numbers: list[int], target: int) -> list[int]:
    left, right = 0, len(numbers) - 1
    while left < right:
        total = numbers[left] + numbers[right]
        if total == target:
            return [left + 1, right + 1]   # 1-indexed per problem statement
        elif total < target:
            left += 1
        else:
            right -= 1
    return []
```
- Common mistakes: returning 0-indexed positions instead of the 1-indexed positions LeetCode expects for this specific problem.
- Alternative approaches: a hash map works in `O(n)` time and `O(n)` space too, but ignores the sorted structure the problem hands you for free in `O(1)` space.

---

### 3Sum (LC 15) — Medium

- **Pattern identification:** Opposite Ends (§2.1) nested inside an outer loop.
- **Recognition clues:** "triplets summing to zero, no duplicates" is the classic fix-one-and-two-pointer-the-rest signature.
- **Step-by-step reasoning:** sort the array first. Fix `nums[i]` with an outer loop; on the remaining sorted sub-array, run opposite-end two pointers looking for a pair summing to `-nums[i]`. Skip duplicate values at both the outer loop and the inner pointers to avoid emitting the same triplet twice.
- **Complexity:** Time `O(n²)`, Space `O(1)` extra (excluding the output and the sort).
- python:
```python
def three_sum(nums: list[int]) -> list[list[int]]:
    nums.sort()
    result = []

    for i in range(len(nums) - 2):
        if nums[i] > 0:
            break                          # smallest value is positive, no triplet can sum to 0
        if i > 0 and nums[i] == nums[i - 1]:
            continue                       # skip duplicate outer values

        left, right = i + 1, len(nums) - 1
        while left < right:
            total = nums[i] + nums[left] + nums[right]
            if total == 0:
                result.append([nums[i], nums[left], nums[right]])
                left += 1
                right -= 1
                while left < right and nums[left] == nums[left - 1]:
                    left += 1               # skip duplicate left values
                while left < right and nums[right] == nums[right + 1]:
                    right -= 1              # skip duplicate right values
            elif total < 0:
                left += 1
            else:
                right -= 1

    return result
```
- Common mistakes: skipping duplicates before appending a valid triplet rather than after, which can skip valid combinations; forgetting the early `break` when `nums[i] > 0`, which is a minor optimization but a good sanity check that the array is sorted.
- Alternative approaches: a hash-set based approach without sorting also solves it in `O(n²)`, but deduplication becomes fiddlier without sorted order to lean on.

---

### 4Sum (LC 18) — Medium

- **Pattern identification:** Opposite Ends (§2.1), fixing two elements with nested outer loops instead of one.
- **Recognition clues:** "quadruplets summing to target" is 3Sum's structure with one more fixed index.
- **Step-by-step reasoning:** sort the array. Use two nested outer loops to fix the first two elements, then run opposite-end two pointers on the remaining sorted sub-array for the last two, skipping duplicates at all four positions.
- **Complexity:** Time `O(n³)`, Space `O(1)` extra.
- python:
```python
def four_sum(nums: list[int], target: int) -> list[list[int]]:
    nums.sort()
    n = len(nums)
    result = []

    for i in range(n - 3):
        if i > 0 and nums[i] == nums[i - 1]:
            continue
        for j in range(i + 1, n - 2):
            if j > i + 1 and nums[j] == nums[j - 1]:
                continue

            left, right = j + 1, n - 1
            while left < right:
                total = nums[i] + nums[j] + nums[left] + nums[right]
                if total == target:
                    result.append([nums[i], nums[j], nums[left], nums[right]])
                    left += 1
                    right -= 1
                    while left < right and nums[left] == nums[left - 1]:
                        left += 1
                    while left < right and nums[right] == nums[right + 1]:
                        right -= 1
                elif total < target:
                    left += 1
                else:
                    right -= 1

    return result
```
- Common mistakes: using plain sums without watching for integer overflow in languages where that matters (not an issue in Python, but worth knowing for interviews in other languages); forgetting to guard `j > i + 1` (not just `j > 0`) when skipping duplicates for the second index.
- Alternative approaches: a general "kSum" recursive template reduces any `kSum` to `(k-1)Sum` down to a base case of two-pointer 2Sum — worth knowing as a reusable pattern for `k > 4`.

---

### Container With Most Water (LC 11) — Medium

- **Pattern identification:** Opposite Ends (§2.1), optimization variant (running best instead of exact match).
- **Recognition clues:** "two lines forming the largest container" with an `O(n)`-or-better expectation on up to `10^5` elements rules out the `O(n²)` all-pairs approach.
- **Step-by-step reasoning:** start pointers at both ends — this is the widest possible container. At each step, the container's height is capped by the *shorter* line, so moving the taller line's pointer inward can only keep the same height cap or reduce it, on a smaller width — never an improvement. Moving the shorter line's pointer is the only move that could reveal a taller line and possibly increase the area, so always move the shorter side.
- **Complexity:** Time `O(n)`, Space `O(1)`.
- python:
```python
def max_area(height: list[int]) -> int:
    left, right = 0, len(height) - 1
    best = 0

    while left < right:
        width = right - left
        best = max(best, width * min(height[left], height[right]))
        if height[left] < height[right]:
            left += 1
        else:
            right -= 1

    return best
```
- Common mistakes: moving both pointers on every step (loses valid configurations); moving the taller pointer instead of the shorter one, which is provably never beneficial.
- Alternative approaches: none better than `O(n)` — the `O(n²)` brute force checks every pair explicitly, which this pattern makes unnecessary.

---

### Remove Duplicates from Sorted Array (LC 26) — Easy

- **Pattern identification:** Fast / Slow (Same Direction) (§2.2), in-place compaction.
- **Recognition clues:** "sorted array," "in place," "return the new length" is the exact signature of the fast/slow compaction template.
- **Step-by-step reasoning:** `slow` marks the end of the de-duplicated prefix built so far. `fast` scans ahead; whenever it finds a value different from the one at `slow`, that's a new value worth keeping — advance `slow` and copy it in. Because the array is sorted, duplicates are always adjacent, so comparing only to `nums[slow]` (the last kept value) is enough to detect them.
- **Complexity:** Time `O(n)`, Space `O(1)` extra.
- python:
```python
def remove_duplicates(nums: list[int]) -> int:
    if not nums:
        return 0
    slow = 0
    for fast in range(1, len(nums)):
        if nums[fast] != nums[slow]:
            slow += 1
            nums[slow] = nums[fast]
    return slow + 1
```
- Common mistakes: comparing `nums[fast]` to `nums[fast - 1]` instead of `nums[slow]` — these usually agree, but `nums[slow]` is the value actually guaranteed to be at the boundary of the finalized region, which is the correct thing to compare against.
- Alternative approaches: building a new list via a set or dict-based dedup works but isn't in-place, and doesn't need the array to be sorted — since this problem guarantees sorted input specifically to enable the `O(1)`-space two-pointer approach, use it.

---

### Move Zeroes (LC 283) — Easy

- **Pattern identification:** Fast / Slow (Same Direction) (§2.2), in-place compaction with a fixed target value instead of a dedup comparison.
- **Recognition clues:** "move all zeroes to the end while preserving order" and "in place" is the fast/slow compaction template with the keep-condition being "non-zero."
- **Step-by-step reasoning:** `slow` marks where the next non-zero value should go. `fast` scans the whole array; every time it finds a non-zero value, that value is swapped into position `slow` (a swap, not an overwrite, so the zero being displaced ends up further right rather than being lost), and `slow` advances.
- **Complexity:** Time `O(n)`, Space `O(1)` extra.
- python:
```python
def move_zeroes(nums: list[int]) -> None:
    slow = 0
    for fast in range(len(nums)):
        if nums[fast] != 0:
            nums[slow], nums[fast] = nums[fast], nums[slow]
            slow += 1
```
- Common mistakes: overwriting `nums[slow] = nums[fast]` instead of swapping, which loses track of the zero that used to be at `slow` (the compaction template from §2.2 works this way when duplicates can just be dropped, but here every element — including the zeroes — must still appear in the final array, just moved to the end, so a swap is required instead of an overwrite).
- Alternative approaches: building a new list of non-zero elements followed by the right number of zeroes is simpler to write but isn't in-place, using `O(n)` extra space instead of `O(1)`.

---

### Squares of a Sorted Array (LC 977) — Easy

- **Pattern identification:** Opposite Ends (§2.1), merging from the outside in.
- **Recognition clues:** "sorted array that may contain negatives, return sorted squares" — the largest squares can come from either end (a very negative number or a very positive number), which is exactly what opposite-ends pointers are built to compare.
- **Step-by-step reasoning:** the largest-magnitude value (positive or negative) is always at one of the two ends of the sorted input array, so its square is always the largest square remaining. Compare `nums[left]` and `nums[right]` by absolute value, square whichever is larger, and place it at the *back* of the result array (building the result from largest to smallest, right to left), moving the corresponding pointer inward.
- **Complexity:** Time `O(n)`, Space `O(n)` for the output (required, since a new sorted array must be returned).
- python:
```python
def sorted_squares(nums: list[int]) -> list[int]:
    n = len(nums)
    result = [0] * n
    left, right = 0, n - 1
    write_index = n - 1

    while left <= right:
        left_sq = nums[left] ** 2
        right_sq = nums[right] ** 2
        if left_sq > right_sq:
            result[write_index] = left_sq
            left += 1
        else:
            result[write_index] = right_sq
            right -= 1
        write_index -= 1

    return result
```
- Common mistakes: squaring every element first and then sorting (`O(n log n)`), missing the `O(n)` two-pointer approach the sorted input specifically enables; filling the result array from the front instead of the back, which would require the *smallest* square first — the opposite of what comparing from the two ends naturally produces.
- Alternative approaches: finding the boundary between negative and non-negative values with binary search (`05-binary-search`), then merging two already-sorted halves (like the merge step of merge sort) — equally valid, more moving parts than the direct two-pointer version above.

---

### Is Subsequence (LC 392) — Easy

- **Pattern identification:** Two Pointers Across Two Sequences (see `01-basics.md`), asymmetric advance rule.
- **Recognition clues:** "is one string a subsequence of another" (characters appear in order, not necessarily contiguous) is the defining two-sequences, asymmetric-advance two-pointer problem.
- **Step-by-step reasoning:** walk `full` with one pointer, always advancing it. Walk `sub` with a second pointer that only advances when the current characters match. If the `sub` pointer reaches the end of `sub`, every character was matched in order, so `sub` is a valid subsequence.
- **Complexity:** Time `O(len(full))`, Space `O(1)`.
- python:
```python
def is_subsequence(s: str, t: str) -> bool:
    i = 0
    for char in t:
        if i < len(s) and s[i] == char:
            i += 1
    return i == len(s)
```
- Common mistakes: trying to remove matched characters from `t` as you go (mutating strings is awkward and unnecessary in Python) instead of just advancing an index; forgetting the edge case where `s` is empty (trivially a subsequence of anything — the loop and final check both handle this correctly without special-casing).
- Alternative approaches: for the common follow-up ("what if there are many `s` strings to check against the same `t`?"), precomputing, for each position in `t` and each letter, the next occurrence of that letter (a form of the Prefix Sum idea from `01-arrays-and-hashing` §1.3, applied to "next occurrence" instead of "running sum") lets each subsequent check run in `O(len(s) log len(t))` via binary search, rather than re-scanning `t` from scratch every time.

---

### Backspace String Compare (LC 844) — Medium

- **Pattern identification:** Opposite Ends (§2.1), walked from the *back* of each string instead of the front.
- **Recognition clues:** "'#' means backspace" is easiest to resolve by reading each string **backward**, since a backspace's effect on which earlier character survives is only fully known once you know how many backspaces follow it.
- **Step-by-step reasoning:** walk both strings from their last character toward the first, using a helper that — for each string — skips a character whenever a pending backspace count is positive (decrementing it), or increments the pending-backspace count whenever a `'#'` is seen. Compare the next "surviving" character from each string; if they ever differ (or one runs out before the other), the strings aren't equal after backspacing.
- **Complexity:** Time `O(n + m)`, Space `O(1)` extra (no new strings are built).
- python:
```python
def backspace_compare(s: str, t: str) -> bool:
    def next_valid_char_index(string: str, index: int) -> int:
        skip = 0
        while index >= 0:
            if string[index] == "#":
                skip += 1
                index -= 1
            elif skip > 0:
                skip -= 1
                index -= 1
            else:
                break
        return index

    i, j = len(s) - 1, len(t) - 1
    while i >= 0 or j >= 0:
        i = next_valid_char_index(s, i)
        j = next_valid_char_index(t, j)

        if i >= 0 and j >= 0:
            if s[i] != t[j]:
                return False
        elif i >= 0 or j >= 0:
            return False        # one string still has a surviving character, the other doesn't

        i -= 1
        j -= 1

    return True
```
- Common mistakes: processing the strings forward instead of backward — a `'#'` deletes whatever came *before* it, which is only cheap to resolve by scanning from the end, since scanning forward would require look-ahead to know how many backspaces are coming; building a new "resolved" string with a stack (a perfectly valid `O(n + m)`-time, `O(n + m)`-space alternative) without recognizing the `O(1)`-extra-space two-pointer version exists.
- Alternative approaches: simulating each string with an explicit stack (`04-stack` §4.1) — push each character, and pop on `'#'` — is more intuitive to derive first and is a fully correct `O(n)`-space solution; the reverse-scanning two-pointer version above is the space-optimized follow-up.

---

<!-- nav:bottom -->
**◀ Previous:** [Two Pointers — Practice](04-practice.md) · **Next ▶:** [Sliding Window — Basics](../03-sliding-window/01-basics.md)
