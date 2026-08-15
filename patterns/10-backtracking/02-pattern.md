[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Backtracking — Basics](01-basics.md) · **Next ▶:** [Backtracking — Guided Solutions](03-guided-solutions.md)

## 10. Backtracking

Backtracking is DFS over a tree of *choices* rather than a tree of data: at each node you make a choice, recurse into the consequences of that choice, then undo it before trying the next option. Subsets, permutations, and combinations are three specific shapes of "what counts as a choice," and constraint pruning is the technique that keeps the search fast by cutting off doomed branches early.

---

### 10.1 Subsets

**Recognition clues**
- The problem asks for "all subsets," "all subsequences," or "the power set."
- Order within a chosen group doesn't matter, and elements are chosen from a fixed remaining pool without replacement.

**Intuition**
Every subset corresponds to a series of independent "include this element or don't" decisions. Walking through the array once, and at each recursive call either including the current element in the path or skipping it, naturally enumerates all `2ⁿ` subsets.

**Generic algorithm**
1. Define a recursive function taking a start index and the current path.
2. Record the current path as a valid subset immediately (every partial path is a valid subset).
3. Loop from the start index to the end of the array; for each choice, append it, recurse with `start = i + 1`, then pop (undo).

**Python template**
```python
def subsets(nums: list[int]) -> list[list[int]]:
    result = []

    def backtrack(start: int, path: list[int]) -> None:
        result.append(path[:])
        for i in range(start, len(nums)):
            path.append(nums[i])
            backtrack(i + 1, path)
            path.pop()

    backtrack(0, [])
    return result
```

**Time complexity** `O(2ⁿ * n)` — `2ⁿ` subsets, each taking `O(n)` to copy into the result.
**Space complexity** `O(n)` for the recursion depth (excluding the output).

**Common mistakes**
- Starting the inner loop at `0` instead of `start`, which produces duplicate subsets with elements in different orders.
- Forgetting to copy `path` (`path[:]`) when recording it — the same mutable list gets reused across the whole recursion.

**Variations**
- Subsets with duplicate input values: sort first, then skip over adjacent duplicates at the same recursion depth to avoid duplicate subsets.
- Subsets of a fixed target size: add a length check before recording.

**Related patterns**
- [10.2 Permutations](#102-permutations)
- [10.3 Combinations](#103-combinations)

---

### 10.2 Permutations

**Recognition clues**
- The problem asks for "all orderings," "all arrangements," or "all permutations."
- Order matters, and every element must be used exactly once per output.

**Intuition**
Unlike subsets, permutations use *every* element, just in different orders — so instead of a "start index" that only looks forward, you track which elements have already been used and let the recursion choose from *any* unused element at each step.

**Generic algorithm**
1. Define a recursive function taking the current path and a "used" tracker (a set, or a boolean array).
2. Base case: if the path's length equals the input's length, record it.
3. Loop over every element; skip any already marked used.
4. Mark it used, append it to the path, recurse, then undo both (unmark, pop).

**Python template**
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

**Time complexity** `O(n! * n)` — `n!` permutations, each `O(n)` to build/copy.
**Space complexity** `O(n)` for the recursion depth and the `used` tracker (excluding the output).

**Common mistakes**
- Forgetting to unmark `used[i] = False` after backtracking, which permanently excludes an element from later branches.
- Using a "start index" (subsets-style) instead of a "used" tracker — permutations need access to *any* remaining element, not just ones after a fixed point.

**Variations**
- Permutations with duplicate input values: sort first, and skip a choice if it equals the previous element at the same recursion depth *and* the previous one hasn't been used yet in this branch (a subtler duplicate-skipping condition than subsets').
- In-place swapping instead of a `used` array is a common alternative implementation with the same complexity.

**Related patterns**
- [10.1 Subsets](#101-subsets)
- [10.4 Constraint Pruning](#104-constraint-pruning)

---

### 10.3 Combinations

**Recognition clues**
- The problem asks for groups of a fixed size `k` chosen from `n` elements, order doesn't matter within a group.
- Phrases like "combination sum" or "choose k from n" are the signature.

**Intuition**
Combinations are subsets constrained to a specific size, generated the same "start index, look only forward" way — the only addition is a base case that stops recursing once the path reaches the target size (or the remaining elements can't possibly fill it).

**Generic algorithm**
1. Define a recursive function with a start index and current path.
2. Base case: if the path reaches size `k` (or a target sum, for sum-based variants), record it and return.
3. Loop from the start index onward; append, recurse, then pop.
4. Optionally prune early if the remaining elements can't possibly complete a valid combination (see §10.4).

**Python template**
```python
def combinations(n: int, k: int) -> list[list[int]]:
    result = []

    def backtrack(start: int, path: list[int]) -> None:
        if len(path) == k:
            result.append(path[:])
            return
        for i in range(start, n + 1):
            path.append(i)
            backtrack(i + 1, path)
            path.pop()

    backtrack(1, [])
    return result
```

**Time complexity** `O(C(n, k) * k)` where `C(n, k)` is the binomial coefficient.
**Space complexity** `O(k)` for recursion depth (excluding the output).

**Common mistakes**
- Allowing an element to be reused within the same combination (looping from `start` instead of `start + 1` after making a choice) when the problem requires distinct elements — versus intentionally allowing reuse (`start` instead of `start + 1`) for problems like Combination Sum where the same number can be picked multiple times.
- Not pruning when the remaining pool is too small to possibly reach size `k`, which wastes time exploring guaranteed-dead branches on large inputs.

**Variations**
- Combination Sum: same structure, but the base case is "current sum equals target" instead of "path length equals k," and choices may be reused (loop continues from `i`, not `i + 1`).
- Combination Sum II: input has duplicates and each element can only be used once — combines this pattern's structure with subsets' duplicate-skipping technique.

**Related patterns**
- [10.1 Subsets](#101-subsets)
- [10.4 Constraint Pruning](#104-constraint-pruning)

---

### 10.4 Constraint Pruning

**Recognition clues**
- The problem has an explicit validity rule that must hold at every step, not just at the end (N-Queens, Word Search, Sudoku Solver).
- A naive "generate everything, then filter" approach would be far too slow because most paths are invalid long before they're complete.

**Intuition**
Instead of generating a full candidate and checking validity at the end, check validity *before* making each choice — this stops exploring a doomed branch the moment it becomes invalid, rather than after wasting time building the rest of it. This is what makes backtracking practical instead of "generate-and-test" over an exponential search space.

**Generic algorithm**
1. Before making a choice, check whether it's currently valid given the choices already made.
2. If invalid, skip this choice entirely (don't even recurse into it).
3. If valid, make the choice, recurse, then undo it regardless of whether the recursive branch succeeded.
4. The validity check itself is usually `O(1)` to `O(n)`, and dramatically cuts the total number of branches explored.

**Python template**
```python
def solve_with_pruning(state, choices) -> list:
    result = []

    def backtrack(path):
        if is_complete(path):
            result.append(path[:])
            return
        for choice in choices:
            if not is_valid(path, choice):     # prune before recursing
                continue
            path.append(choice)
            backtrack(path)
            path.pop()

    backtrack([])
    return result
```

**Time complexity** Problem-dependent; pruning reduces the *practical* branching factor dramatically even though the theoretical worst case remains exponential.
**Space complexity** `O(depth of recursion)`, plus whatever bookkeeping the validity check needs (e.g. sets tracking used rows/columns/diagonals in N-Queens).

**Common mistakes**
- Checking validity only at the very end (after building a complete candidate) instead of before each choice — this is correct but far slower, since it explores every branch fully before rejecting it.
- Maintaining validity-tracking state (like "used columns" in N-Queens) without properly undoing it on backtrack, which corrupts the pruning for sibling branches.

**Variations**
- N-Queens: track used columns and both diagonals (`row - col` and `row + col` are constant along a diagonal) to prune in `O(1)` per placement check.
- Word Search: prune immediately if the next grid cell doesn't match the required next character, or has already been visited in the current path.
- Sudoku Solver: prune based on row/column/box constraints, exactly like Valid Sudoku's validity check but applied proactively during search.

**Related patterns**
- [10.3 Combinations](#103-combinations)
- `08-tries` §8.1 Prefix Tree, which prunes grid searches the same way in Word Search II.

---

<!-- nav:bottom -->
**◀ Previous:** [Backtracking — Basics](01-basics.md) · **Next ▶:** [Backtracking — Guided Solutions](03-guided-solutions.md)
