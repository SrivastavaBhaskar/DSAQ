[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Math & Geometry — Pattern](02-pattern.md) · **Next ▶:** [Math & Geometry — Practice](04-practice.md)

## 18. Math & Geometry

Each entry below ends with a short **Sketch** — enough code to see the shape of the idea, not a full annotated walkthrough (that's what `05-practice-solutions.md` is for).

---

### Plus One (LC 66)

- **Why this problem matters:** it's a gentle warm-up in careful digit-by-digit simulation and carry propagation, the same underlying mechanic as elementary-school addition.
- **Which new idea it introduces:** processing an array of digits from the *last* position backward, propagating a carry, and handling the edge case where a carry survives past the first digit (requiring the array to grow by one).
- **What to focus on while reading the solution:** notice the loop can `return` immediately the moment a digit increment doesn't produce a carry — most calls to this function only need to touch the last digit.
- **Key takeaway:** digit-array arithmetic problems are simulation exercises — work through the carry logic exactly as you would by hand on paper, one digit at a time, from the least significant end.
- **Common mistakes:** forgetting the case where every digit is a 9 (e.g. `[9, 9, 9]` becomes `[1, 0, 0, 0]`), which requires prepending a new leading digit rather than just updating existing ones.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def plus_one(digits: list[int]) -> list[int]:
    for i in range(len(digits) - 1, -1, -1):
        if digits[i] < 9:
            digits[i] += 1
            return digits
        digits[i] = 0          # this digit wrapped from 9 to 0; carry continues left

    return [1] + digits        # every digit wrapped: grow the array by one
```

---

### Happy Number (LC 202)

- **Why this problem matters:** it disguises a cycle-detection problem (fast/slow pointers, `06-linked-list` §6.1) as a number-theory question, showing that the pattern applies to any sequence with a "next state" function, not just linked lists.
- **Which new idea it introduces:** treating repeated application of a function (here, "sum of squares of digits") as an implicit chain of states, where a fast/slow pointer pair can detect a cycle without ever materializing the chain as an actual data structure.
- **What to focus on while reading the solution:** notice the "slow" and "fast" pointers here are just two independent applications of the same transformation function, run at different speeds, exactly mirroring the `06-linked-list` fast/slow template but on values instead of nodes.
- **Key takeaway:** fast/slow cycle detection generalizes far beyond linked lists — any deterministic "next state" function defines an implicit chain that can be searched for cycles the same way.
- **Common mistakes:** using a hash set to track seen values instead of fast/slow pointers (a perfectly valid `O(n)`-space alternative) without recognizing the `O(1)`-space fast/slow option exists, mirroring the exact same trade-off discussed in `06-linked-list` §6.1.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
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

---

### Rotate Image (LC 48)

- **Why this problem matters:** it's the canonical Matrix Rotation problem, and the direct source of the transpose-then-reverse technique.
- **Which new idea it introduces:** decomposing an in-place 90° rotation into two simpler, independently-understandable steps (transpose, then reverse rows), rather than deriving a single combined index formula.
- **What to focus on while reading the solution:** verify by hand on a small (3x3) matrix that transpose-then-reverse-rows produces the same result as a direct clockwise rotation, to build confidence in the decomposition.
- **Key takeaway:** geometric in-place transformations are often easier to get right by composing a small number of well-understood simpler transformations than by deriving one clever index formula from scratch.
- **Common mistakes:** transposing across the *anti*-diagonal instead of the main diagonal (which corresponds to a different rotation/reflection entirely); iterating the transpose loop over the full matrix instead of just the upper triangle, which un-does the swap.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def rotate(matrix: list[list[int]]) -> None:
    n = len(matrix)

    for r in range(n):                    # transpose: upper triangle only
        for c in range(r + 1, n):
            matrix[r][c], matrix[c][r] = matrix[c][r], matrix[r][c]

    for row in matrix:                    # then reverse every row
        row.reverse()
```

---

### Spiral Matrix (LC 54)

- **Why this problem matters:** it's the standard boundary-shrinking traversal problem, and a good test of careful loop-boundary bookkeeping.
- **Which new idea it introduces:** maintaining four shrinking boundaries (top, bottom, left, right) and traversing each edge of the current boundary in turn (right along the top, down the right side, left along the bottom, up the left side), shrinking the relevant boundary after each edge.
- **What to focus on while reading the solution:** pay close attention to the boundary checks *inside* the loop (e.g. re-checking `top <= bottom` after traversing the top edge) — without them, a non-square matrix can cause an edge to be traversed twice.
- **Key takeaway:** boundary-shrinking traversal problems are mostly about careful, explicit state (four boundary variables) and disciplined updates — correctness comes from getting the edge cases (single row, single column, non-square shapes) right, not from a clever trick.
- **Common mistakes:** forgetting the extra boundary re-checks between the third and fourth edges of each loop iteration, which causes cells to be visited twice on matrices that aren't square.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def spiral_order(matrix: list[list[int]]) -> list[int]:
    result = []
    top, bottom = 0, len(matrix) - 1
    left, right = 0, len(matrix[0]) - 1

    while top <= bottom and left <= right:
        result.extend(matrix[top][c] for c in range(left, right + 1))
        top += 1
        result.extend(matrix[r][right] for r in range(top, bottom + 1))
        right -= 1
        if top <= bottom:
            result.extend(matrix[bottom][c] for c in range(right, left - 1, -1))
            bottom -= 1
        if left <= right:
            result.extend(matrix[r][left] for r in range(bottom, top - 1, -1))
            left += 1

    return result
```

---

### Set Matrix Zeroes (LC 73)

- **Why this problem matters:** it's the standard `O(1)`-extra-space matrix problem, and shows a clever reuse of existing storage instead of allocating new marker arrays.
- **Which new idea it introduces:** using the matrix's own first row and first column as marker space to record which rows/columns need zeroing, instead of allocating separate boolean arrays — with one extra flag needed to track whether the first row/column *itself* originally contained a zero (since it's now being repurposed as marker storage).
- **What to focus on while reading the solution:** trace through the order of operations carefully: markers must be written before any zeroing happens, and the first row/column must be zeroed *last* (after they've been used to zero everything else), to avoid the markers themselves being wiped out prematurely.
- **Key takeaway:** "achieve O(1) extra space" problems often hinge on finding an existing part of the input that can safely double as scratch space, as long as you're careful about the order you read versus overwrite it.
- **Common mistakes:** zeroing the first row/column too early (before they've finished being used as markers for the rest of the matrix), which destroys information still needed.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def set_zeroes(matrix: list[list[int]]) -> None:
    rows, cols = len(matrix), len(matrix[0])
    first_row_has_zero = any(matrix[0][c] == 0 for c in range(cols))
    first_col_has_zero = any(matrix[r][0] == 0 for r in range(rows))

    for r in range(1, rows):
        for c in range(1, cols):
            if matrix[r][c] == 0:
                matrix[r][0] = matrix[0][c] = 0     # mark using the matrix itself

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

---

<!-- nav:bottom -->
**◀ Previous:** [Math & Geometry — Pattern](02-pattern.md) · **Next ▶:** [Math & Geometry — Practice](04-practice.md)
