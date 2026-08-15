[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Backtracking — Pattern](02-pattern.md) · **Next ▶:** [Backtracking — Practice](04-practice.md)

## 10. Backtracking

Each entry below ends with a short **Sketch** — enough code to see the shape of the idea, not a full annotated walkthrough (that's what `05-practice-solutions.md` is for).

---

### Subsets (LC 78)

- **Why this problem matters:** it's the cleanest possible backtracking template — no pruning, no complex base case, just "every path is valid, keep exploring forward."
- **Which new idea it introduces:** recording the path at *every* recursive call (not just at a "complete" base case), since every prefix of choices is itself a valid subset.
- **What to focus on while reading the solution:** compare this to a tree traversal — the backtracking recursion tree's *every node* (not just its leaves) corresponds to one output.
- **Key takeaway:** not every backtracking problem has a single "complete" base case — some, like this one, record an answer at every step of the recursion.
- **Common mistakes:** forgetting `path[:]` when appending to results, causing every recorded subset to alias the same mutating list.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def subsets(nums: list[int]) -> list[list[int]]:
    result = []

    def backtrack(start: int, path: list[int]) -> None:
        result.append(path[:])           # every prefix is a valid subset
        for i in range(start, len(nums)):
            path.append(nums[i])
            backtrack(i + 1, path)
            path.pop()

    backtrack(0, [])
    return result
```

---

### Combination Sum (LC 39)

- **Why this problem matters:** it introduces "reuse the same choice multiple times," a variation on the standard combinations template.
- **Which new idea it introduces:** recursing with `start = i` (not `i + 1`) when a candidate is chosen, allowing that same candidate to be picked again in the same combination.
- **What to focus on while reading the solution:** notice the base cases — one for "sum matches exactly" (record and stop) and one implicit pruning condition for "sum exceeds target" (stop exploring this branch, don't even reach a base case).
- **Key takeaway:** whether a backtracking loop advances with `i` or `i + 1` after a choice directly encodes "can this be reused" vs. "must move forward" — get this detail deliberate, not accidental.
- **Common mistakes:** not sorting the input first (or not pruning once the running sum exceeds target), which lets the search explore many hopeless branches on inputs with larger numbers.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def combination_sum(candidates: list[int], target: int) -> list[list[int]]:
    candidates.sort()
    result = []

    def backtrack(start: int, remaining: int, path: list[int]) -> None:
        if remaining == 0:
            result.append(path[:])
            return
        for i in range(start, len(candidates)):
            if candidates[i] > remaining:
                break                     # sorted: everything after is too big too
            path.append(candidates[i])
            backtrack(i, remaining - candidates[i], path)   # i, not i+1: reuse allowed
            path.pop()

    backtrack(0, target, [])
    return result
```

---

### Permutations (LC 46)

- **Why this problem matters:** it's the template for the permutations sub-pattern, and highlights how differently "use every element, any order" needs to be structured compared to subsets/combinations.
- **Which new idea it introduces:** the `used` boolean array (or set) tracking which elements have already been placed in the current path, since permutations loop over *all* elements each time, not just elements after a start index.
- **What to focus on while reading the solution:** notice the recursive call doesn't take a `start` parameter at all — every call considers the *full* range of elements, filtered only by `used`.
- **Key takeaway:** subsets/combinations move forward through a start index; permutations move through a used-tracker over the whole range — recognizing which structure a problem needs is the core skill this problem teaches.
- **Common mistakes:** forgetting `used[i] = False` on backtrack, which permanently locks an element out of all later branches instead of just the current one.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def permutations(nums: list[int]) -> list[list[int]]:
    result = []
    used = [False] * len(nums)

    def backtrack(path: list[int]) -> None:
        if len(path) == len(nums):
            result.append(path[:])
            return
        for i in range(len(nums)):
            if used[i]:
                continue
            used[i] = True
            path.append(nums[i])
            backtrack(path)
            path.pop()
            used[i] = False

    backtrack([])
    return result
```

---

### Word Search (LC 79)

- **Why this problem matters:** it's the first problem in this topic that operates on a grid instead of a flat array, and the first to require in-place visited-marking with restoration.
- **Which new idea it introduces:** using the grid itself to mark visited cells during the current path (e.g. temporarily overwriting a cell's letter), then restoring it on backtrack — avoiding a separate `visited` set.
- **What to focus on while reading the solution:** the four-directional exploration (up/down/left/right) combined with constraint pruning — a branch stops the instant the next required letter doesn't match, well before reaching any "complete" state.
- **Key takeaway:** backtracking on a grid always needs some way to mark "currently in use this path" and reliably undo it — in-place marking (with restoration) is often simpler than a separate `visited` set.
- **Common mistakes:** forgetting to restore the overwritten cell after the recursive call returns, which corrupts the grid for sibling branches exploring a different direction.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def exist(board: list[list[str]], word: str) -> bool:
    rows, cols = len(board), len(board[0])

    def backtrack(r: int, c: int, i: int) -> bool:
        if i == len(word):
            return True
        if r < 0 or r >= rows or c < 0 or c >= cols or board[r][c] != word[i]:
            return False

        temp, board[r][c] = board[r][c], "#"    # mark visited
        found = (
            backtrack(r + 1, c, i + 1)
            or backtrack(r - 1, c, i + 1)
            or backtrack(r, c + 1, i + 1)
            or backtrack(r, c - 1, i + 1)
        )
        board[r][c] = temp                       # restore (backtrack)

        return found

    return any(backtrack(r, c, 0) for r in range(rows) for c in range(cols))
```

---

### N-Queens (LC 51)

- **Why this problem matters:** it's the definitive constraint-pruning problem — without aggressive pruning, the naive search space is far too large to finish in reasonable time.
- **Which new idea it introduces:** tracking three separate constraint sets (used columns, and two used-diagonal sets, since `row - col` is constant along one diagonal and `row + col` is constant along the other) to validate a queen placement in `O(1)`.
- **What to focus on while reading the solution:** notice that placing queens row by row (one queen per row, guaranteed) eliminates an entire dimension of the search from the start — you only ever need to choose *which column* in each row, not whether to place a queen there at all.
- **Key takeaway:** good constraint pruning often comes from restructuring what "a choice" even means (here: "which column for this row," not "place or don't place at this cell") so that entire categories of invalid states become unreachable rather than merely detected.
- **Common mistakes:** checking board validity by scanning the entire board on every placement (`O(n)` or worse per check) instead of maintaining `O(1)`-checkable sets for columns and both diagonals.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def solve_n_queens(n: int) -> list[list[str]]:
    result = []
    cols, diag1, diag2 = set(), set(), set()
    placement = []      # placement[row] = column of that row's queen

    def backtrack(row: int) -> None:
        if row == n:
            result.append(["." * c + "Q" + "." * (n - c - 1) for c in placement])
            return
        for col in range(n):
            if col in cols or (row - col) in diag1 or (row + col) in diag2:
                continue                          # prune: column or diagonal already used
            cols.add(col); diag1.add(row - col); diag2.add(row + col)
            placement.append(col)
            backtrack(row + 1)
            placement.pop()
            cols.remove(col); diag1.remove(row - col); diag2.remove(row + col)

    backtrack(0)
    return result
```

---

<!-- nav:bottom -->
**◀ Previous:** [Backtracking — Pattern](02-pattern.md) · **Next ▶:** [Backtracking — Practice](04-practice.md)
