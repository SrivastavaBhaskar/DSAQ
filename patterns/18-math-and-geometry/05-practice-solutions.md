[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Math & Geometry — Practice](04-practice.md)

## 18. Math & Geometry

---

### Plus One (LC 66) — Easy

- **Pattern identification:** Digit-Array Arithmetic (§18.4), the base template.
- **Recognition clues:** "add one to a large integer represented as an array of digits" is the simplest possible digit-array carry-propagation problem — no second number involved, just a constant `+1`.
- **Step-by-step reasoning:** scan from the last digit backward. If the current digit is less than 9, incrementing it can't produce a carry — increment it and return immediately, since no digit further left needs to change. If it's exactly 9, it wraps to `0` and the carry continues to the next digit left. If every digit wraps (the whole number was all 9s), a new leading `1` must be prepended.
- **Complexity:** Time `O(n)`, Space `O(1)` extra (`O(n)` only in the rare case the array must grow by one digit).
- python:
```python
def plus_one(digits: list[int]) -> list[int]:
    for i in range(len(digits) - 1, -1, -1):
        if digits[i] < 9:
            digits[i] += 1
            return digits
        digits[i] = 0

    return [1] + digits
```
- Common mistakes: forgetting the all-9s case (`[9, 9, 9]` → `[1, 0, 0, 0]`), which needs the array to grow, not just have its existing digits updated; converting the whole array to an integer, adding 1, and converting back — this works in Python (arbitrary-precision integers) but defeats the purpose of the exercise, which is explicitly testing digit-level carry simulation.
- Alternative approaches: none simpler for the intended technique — the early-return-on-no-carry check is what keeps the common case (a non-9 last digit) at `O(1)` in practice, not just `O(n)` worst case.

---

### Rotate Image (LC 48) — Medium

- **Pattern identification:** Matrix Rotation (§18.1), the direct template.
- **Recognition clues:** "rotate an n x n matrix 90 degrees, in place" is the defining Matrix Rotation problem statement.
- **Step-by-step reasoning:** decompose the rotation into two simpler steps. First, transpose the matrix — swap `matrix[r][c]` with `matrix[c][r]` for every cell in the upper triangle (above the main diagonal), which reflects the matrix across that diagonal. Then reverse every row in place. The combination produces exactly a 90° clockwise rotation.
- **Complexity:** Time `O(n²)`, Space `O(1)` extra (in place).
- python:
```python
def rotate(matrix: list[list[int]]) -> None:
    n = len(matrix)

    for r in range(n):
        for c in range(r + 1, n):
            matrix[r][c], matrix[c][r] = matrix[c][r], matrix[r][c]

    for row in matrix:
        row.reverse()
```
- Common mistakes: looping the transpose over the *entire* matrix instead of just `c in range(r + 1, n)` (the upper triangle only) — swapping every pair twice undoes the transpose entirely, silently leaving the matrix unchanged; transposing across the anti-diagonal instead of the main diagonal, which produces a different (incorrect) rotation/reflection.
- Alternative approaches: rotating via four-way cell swapping in concentric rings (swapping `matrix[r][c]`, `matrix[c][n-1-r]`, `matrix[n-1-r][n-1-c]`, `matrix[n-1-c][r]` directly in one pass) achieves the same result in a single traversal instead of two, but is considerably harder to get right without off-by-one errors than the transpose-then-reverse decomposition.

---

### Spiral Matrix (LC 54) — Medium

- **Pattern identification:** Matrix Rotation-adjacent boundary traversal (§18.1).
- **Recognition clues:** "return elements in spiral order" is the defining boundary-shrinking traversal problem.
- **Step-by-step reasoning:** maintain four boundaries (top, bottom, left, right). Traverse the top row left-to-right, the right column top-to-bottom, the bottom row right-to-left, and the left column bottom-to-top, shrinking each boundary after its edge is walked — with a boundary re-check between each edge to handle non-square matrices correctly.
- **Complexity:** Time `O(rows * cols)`, Space `O(1)` extra (excluding the output).
- python:
```python
def spiral_order(matrix: list[list[int]]) -> list[int]:
    result = []
    top, bottom = 0, len(matrix) - 1
    left, right = 0, len(matrix[0]) - 1

    while top <= bottom and left <= right:
        for c in range(left, right + 1):
            result.append(matrix[top][c])
        top += 1

        for r in range(top, bottom + 1):
            result.append(matrix[r][right])
        right -= 1

        if top <= bottom:
            for c in range(right, left - 1, -1):
                result.append(matrix[bottom][c])
            bottom -= 1

        if left <= right:
            for r in range(bottom, top - 1, -1):
                result.append(matrix[r][left])
            left += 1

    return result
```
- Common mistakes: omitting the `if top <= bottom` / `if left <= right` guards before the third and fourth edges, which causes cells to be double-counted on non-square matrices (e.g. a single row or single column).
- Alternative approaches: a "visited" boolean grid with direction-changing logic (turn right whenever the next cell is out of bounds or already visited) achieves the same result without explicit boundary variables, at the cost of `O(rows * cols)` extra space.

---

### Set Matrix Zeroes (LC 73) — Medium

- **Pattern identification:** Matrix Rotation-adjacent in-place marker reuse (§18.1).
- **Recognition clues:** "in place" with an implied `O(1)` extra space expectation, combined with "zero out rows/columns," is the signature setup for using the matrix's own first row/column as marker storage.
- **Step-by-step reasoning:** first, check whether the first row and first column originally contain any zero (save this in two separate flags, since they're about to be repurposed). Then scan the rest of the matrix; whenever a zero is found at `(r, c)`, mark `matrix[r][0]` and `matrix[0][c]` as zero (the markers). Use those markers to zero out the corresponding rows and columns (excluding the first row/column themselves for now). Finally, zero the first row and/or first column based on the flags saved at the start.
- **Complexity:** Time `O(rows * cols)`, Space `O(1)` extra.
- python:
```python
def set_zeroes(matrix: list[list[int]]) -> None:
    rows, cols = len(matrix), len(matrix[0])
    first_row_has_zero = any(matrix[0][c] == 0 for c in range(cols))
    first_col_has_zero = any(matrix[r][0] == 0 for r in range(rows))

    for r in range(1, rows):
        for c in range(1, cols):
            if matrix[r][c] == 0:
                matrix[r][0] = 0
                matrix[0][c] = 0

    for r in range(1, rows):
        for c in range(1, cols):
            if matrix[r][0] == 0 or matrix[0][c] == 0:
                matrix[r][c] = 0

    if first_row_has_zero:
        for c in range(cols):
            matrix[0][c] = 0
    if first_col_has_zero:
        for r in range(rows):
            matrix[r][0] = 0
```
- Common mistakes: zeroing the first row/column before using them as markers for the rest of the matrix, which destroys the marker information prematurely; forgetting the separate flags for the first row/column's *original* zero status, since they get overwritten as marker storage during the scan.
- Alternative approaches: using a separate `set` of rows and columns to zero (`O(rows + cols)` extra space) is simpler to implement correctly and is a perfectly reasonable answer if `O(1)` space isn't strictly required.

---

### Happy Number (LC 202) — Easy

- **Pattern identification:** Fast & Slow Pointers (`06-linked-list` §6.1), applied to an implicit numeric sequence.
- **Recognition clues:** "does repeatedly applying a transformation eventually reach 1, or loop forever" is cycle detection on an implicit chain defined by the transformation function.
- **Step-by-step reasoning:** define `next_value(n)` as the sum of squares of `n`'s digits. Run slow/fast pointers, both starting at the input number, where slow applies `next_value` once per step and fast applies it twice. If they ever meet at a value other than 1, a cycle exists (not happy); if either pointer reaches 1, the number is happy.
- **Complexity:** Time `O(log n)` per transformation step, with a bounded total number of steps before a cycle or 1 is reached, Space `O(1)`.
- python:
```python
def is_happy(n: int) -> bool:
    def next_value(x: int) -> int:
        return sum(int(digit) ** 2 for digit in str(x))

    slow, fast = n, next_value(n)
    while fast != 1 and slow != fast:
        slow = next_value(slow)
        fast = next_value(next_value(fast))

    return fast == 1
```
- Common mistakes: using a hash set of seen values instead of fast/slow pointers — a valid `O(n)`-space alternative, but missing the `O(1)`-space technique this problem is designed to teach; forgetting that the loop must check `fast != 1` (not just `slow != fast`) to terminate correctly once happiness is confirmed.
- Alternative approaches: a `set()` tracking every value seen so far, returning `False` the moment a repeat is detected and `True` if `1` is reached, is simpler to write and equally correct, just at `O(n)` space instead of `O(1)`.

---

### Greatest Common Divisor of Strings (LC 1071) — Easy

- **Pattern identification:** GCD / LCM (§18.2), applied to string lengths instead of raw numbers.
- **Recognition clues:** "largest string that divides two strings evenly" (meaning each original string is some number of repetitions of it) is a GCD question in disguise — the answer's *length* must be the GCD of the two input lengths, if a valid dividing string exists at all.
- **Step-by-step reasoning:** first check feasibility: a common dividing string can only exist if concatenating the two strings in either order gives the same result (`str1 + str2 == str2 + str1`) — this is both necessary and sufficient, since it's exactly the condition for two strings to be built from repetitions of a shared base string. If that holds, the answer is the prefix of length `gcd(len(str1), len(str2))`, since that's the longest length that evenly divides both original lengths.
- **Complexity:** Time `O(m + n)` (dominated by the concatenation-equality check), Space `O(m + n)`.
- python:
```python
import math

def gcd_of_strings(str1: str, str2: str) -> str:
    if str1 + str2 != str2 + str1:
        return ""
    return str1[:math.gcd(len(str1), len(str2))]
```
- Common mistakes: trying to check divisibility by directly testing whether one string repeats to form the other, without first establishing the `str1 + str2 == str2 + str1` equivalence — that single check elegantly captures the entire feasibility condition, and reinventing it with manual repetition logic is more error-prone; forgetting that the answer's *length* (not its content) is exactly what the GCD formula gives you — the content is simply read off as a prefix once the length is known.
- Alternative approaches: explicitly trying every divisor length of `gcd(len(str1), len(str2))` from largest to smallest, checking whether that length's prefix actually divides both strings — correct, but does more work than necessary once the elegant concatenation-equality shortcut is known.

---

### Pow(x, n) (LC 50) — Medium

- **Pattern identification:** Fast Power (§18.3).
- **Recognition clues:** "implement pow(x, n) efficiently" is the direct request for the fast-exponentiation technique.
- **Step-by-step reasoning:** recursively halve the exponent: compute `half = pow(x, n // 2)` once, then square it (`half * half`) for even `n`, or square it and multiply by one more `x` for odd `n`. Handle negative `n` by computing the positive-exponent result and taking its reciprocal.
- **Complexity:** Time `O(log n)`, Space `O(log n)` for the recursion stack (or `O(1)` iteratively).
- python:
```python
def my_pow(x: float, n: int) -> float:
    def helper(base: float, exp: int) -> float:
        if exp == 0:
            return 1.0
        half = helper(base, exp // 2)
        if exp % 2 == 0:
            return half * half
        return half * half * base

    if n < 0:
        return 1 / helper(x, -n)
    return helper(x, n)
```
- Common mistakes: computing `helper(base, exp // 2)` twice (once per "copy" needed for squaring) instead of storing it once and reusing it, which silently degrades the complexity back to `O(n)`; forgetting the negative-exponent case entirely.
- Alternative approaches: an iterative version using `n`'s binary representation directly (repeatedly square `x` and multiply it into the result whenever the current bit of `n` is 1) achieves the same `O(log n)` time in `O(1)` space, avoiding recursion.

---

### Multiply Strings (LC 43) — Medium

- **Pattern identification:** Digit-Array Arithmetic (§18.4), the multiplication (long-multiplication) variant.
- **Recognition clues:** "multiply two numbers as strings, without converting directly to integers" forces simulating long multiplication digit by digit.
- **Step-by-step reasoning:** for two numbers of length `m` and `n`, their product has at most `m + n` digits. Multiply every pair of digits (one from each number), and add each partial product into the correct position of a result array (position `i + j` and `i + j + 1`, mirroring how digit positions combine in long multiplication), handling carries as you go. Finally, convert the digit array into a string, stripping any leading zeros.
- **Complexity:** Time `O(m * n)`, Space `O(m + n)`.
- python:
```python
def multiply(num1: str, num2: str) -> str:
    if num1 == "0" or num2 == "0":
        return "0"

    m, n = len(num1), len(num2)
    result = [0] * (m + n)

    for i in range(m - 1, -1, -1):
        for j in range(n - 1, -1, -1):
            digit_product = int(num1[i]) * int(num2[j])
            pos_low, pos_high = i + j + 1, i + j

            total = digit_product + result[pos_low]
            result[pos_low] = total % 10
            result[pos_high] += total // 10

    result_str = "".join(map(str, result)).lstrip("0")
    return result_str
```
- Common mistakes: getting the position mapping backward (`i + j` and `i + j + 1` correspond to specific digit-place significance — mixing them up silently corrupts the result); forgetting to strip leading zeros from the final digit array, or stripping so aggressively that a legitimate `"0"` result becomes an empty string.
- Alternative approaches: converting both strings to integers, multiplying directly, and converting back to a string is trivial in Python (which has arbitrary-precision integers), but defeats the purpose of the exercise, which is explicitly testing manual digit-level simulation.

---

### Detect Squares (LC 2013) — Medium

- **Pattern identification:** hash map counting applied to geometry — no new numeric technique, but a good example of the "Math & Geometry" grab-bag reusing `01-arrays-and-hashing`'s frequency-counting idea on coordinate pairs.
- **Recognition clues:** "support adding points and counting axis-aligned squares" with repeated queries against a growing point set needs `O(1)`-ish point-existence and count lookups — a hash map keyed by coordinates, not a geometric formula, is the right tool.
- **Step-by-step reasoning:** store a count of how many times each exact `(x, y)` point has been added (duplicates are allowed and matter for counting). To count squares with the query point as one corner: for every other point sharing the query's `x`-coordinate (a potential vertical side of a square), compute the side length as the difference in `y`; check both possible horizontal directions from that shared-`x` point for the two remaining corners, and if both exist, multiply together how many times each of the three other corners was added (since each duplicate independently completes another square).
- **Complexity:** Time `O(1)` for `add`, `O(n)` for `count` where `n` is the number of distinct points sharing the query's `x`-coordinate, Space `O(n)`.
- python:
```python
from collections import defaultdict, Counter

class DetectSquares:
    def __init__(self):
        self.point_counts = Counter()             # (x, y) -> how many times added
        self.cols = defaultdict(Counter)           # x -> Counter of y's seen at that x

    def add(self, point: list[int]) -> None:
        x, y = point
        self.point_counts[(x, y)] += 1
        self.cols[x][y] += 1

    def count(self, point: list[int]) -> int:
        x, y = point
        total = 0
        for y2, count_y2 in self.cols[x].items():
            if y2 == y:
                continue
            side = y2 - y
            for x2 in (x + side, x - side):        # two possible squares per shared-x point
                total += count_y2 * self.point_counts[(x2, y)] * self.point_counts[(x2, y2)]
        return total
```
- Common mistakes: forgetting that points can be added multiple times (duplicates), which requires multiplying counts together rather than just checking existence — a square can be completed in multiple distinct ways if a corner was added more than once; only checking one horizontal direction from the shared-`x` point instead of both (`x + side` and `x - side`), which misses half of the valid squares.
- Alternative approaches: recomputing squares by scanning all pairs of points on every `count` call (without the `cols` grouping) is far slower, since it re-derives the same shared-`x` relationships from scratch instead of maintaining them incrementally as points are added.

---

<!-- nav:bottom -->
**◀ Previous:** [Math & Geometry — Practice](04-practice.md)
