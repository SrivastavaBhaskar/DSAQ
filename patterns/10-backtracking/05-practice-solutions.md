[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Backtracking — Practice](04-practice.md) · **Next ▶:** [Intervals — Basics](../11-intervals/01-basics.md)

## 10. Backtracking

---

### Subsets II (LC 90) — Medium

- **Pattern identification:** Subsets (§10.1), with duplicate skipping.
- **Recognition clues:** "unique subsets" from an array "that may contain duplicates" signals the standard subsets template plus a de-duplication step.
- **Step-by-step reasoning:** sort the input so duplicates are adjacent. In the backtracking loop, skip a candidate if it equals the previous candidate *and* the previous one was already considered at this same recursion depth (`i > start and nums[i] == nums[i-1]`) — this prevents generating the same subset twice while still allowing duplicates within a single subset when they're chosen consecutively down the recursion.
- **Complexity:** Time `O(2ⁿ * n)`, Space `O(n)` for recursion depth.
- python:
```python
def subsets_with_dup(nums: list[int]) -> list[list[int]]:
    nums.sort()
    result = []

    def backtrack(start: int, path: list[int]) -> None:
        result.append(path[:])
        for i in range(start, len(nums)):
            if i > start and nums[i] == nums[i - 1]:
                continue          # skip duplicate choice at this depth
            path.append(nums[i])
            backtrack(i + 1, path)
            path.pop()

    backtrack(0, [])
    return result
```
- Common mistakes: checking `nums[i] == nums[i-1]` without the `i > start` guard, which would incorrectly forbid using a repeated value deeper in the same branch (e.g. `[1, 1]` needs both 1s usable together).
- Alternative approaches: generating all subsets first and de-duplicating with a `set` of tuples afterward works but wastes time generating subsets that are immediately discarded.

---

### Permutations II (LC 47) — Medium

- **Pattern identification:** Permutations (§10.2), with a subtler duplicate-skip condition than Subsets II's.
- **Recognition clues:** "unique permutations" from an array "that may contain duplicates" is the permutations template plus de-duplication — but permutations' "used any remaining element" structure needs a different duplicate check than the "start index" structure Subsets II/Combination Sum II use.
- **Step-by-step reasoning:** sort the input so duplicates are adjacent, same as the subsets/combinations de-dup trick. In the loop, skip a candidate if it equals the previous candidate *and* the previous one is currently unused (`not used[i-1]`) — this specifically means "the previous identical value was already tried and fully backtracked out of at this exact position," so trying this one too would just regenerate the same permutation via a different (but value-identical) index.
- **Complexity:** Time `O(n! * n)` worst case, pruned by duplicates in practice, Space `O(n)`.
- python:
```python
def permute_unique(nums: list[int]) -> list[list[int]]:
    nums.sort()
    result = []
    used = [False] * len(nums)

    def backtrack(path: list[int]) -> None:
        if len(path) == len(nums):
            result.append(path[:])
            return
        for i in range(len(nums)):
            if used[i]:
                continue
            if i > 0 and nums[i] == nums[i - 1] and not used[i - 1]:
                continue
            used[i] = True
            path.append(nums[i])
            backtrack(path)
            path.pop()
            used[i] = False

    backtrack([])
    return result
```
- Common mistakes: using `used[i - 1]` (skip when the previous *is* used) instead of `not used[i - 1]` — the condition is easy to flip by accident, and the flipped version silently produces duplicate permutations instead of unique ones; forgetting to sort first, which makes the adjacency assumption the duplicate check relies on invalid.
- Alternative approaches: generating all permutations and de-duplicating with a `set` of tuples afterward is correct but wastes time generating permutations that are immediately discarded, especially with many repeated elements.

---

### Combination Sum II (LC 40) — Medium

- **Pattern identification:** Combinations (§10.3) + duplicate skipping (as in Subsets II), each element usable at most once.
- **Recognition clues:** "combinations summing to target, each number used once, unique combinations" from a possibly-duplicate array is Combination Sum's structure with a reuse restriction and a de-duplication step.
- **Step-by-step reasoning:** sort the array. Recurse with `start = i + 1` (no reuse, unlike Combination Sum). Skip a candidate if it equals the previous candidate at the same recursion depth. Prune early once the running sum exceeds the target (sorted order makes all later candidates even larger, so the whole remaining loop can stop).
- **Complexity:** Time `O(2ⁿ)` worst case, tightly pruned in practice, Space `O(n)`.
- python:
```python
def combination_sum2(candidates: list[int], target: int) -> list[list[int]]:
    candidates.sort()
    result = []

    def backtrack(start: int, remaining: int, path: list[int]) -> None:
        if remaining == 0:
            result.append(path[:])
            return
        for i in range(start, len(candidates)):
            if i > start and candidates[i] == candidates[i - 1]:
                continue
            if candidates[i] > remaining:
                break                       # sorted, everything after is too big too
            path.append(candidates[i])
            backtrack(i + 1, remaining - candidates[i], path)
            path.pop()

    backtrack(0, target, [])
    return result
```
- Common mistakes: recursing with `start = i` instead of `i + 1` (that would allow reuse, which this problem forbids, unlike LC 39); forgetting the `break` optimization, which still produces correct results but explores unnecessary branches on sorted input.
- Alternative approaches: none structurally different — this is Combination Sum's exact template with the two well-known adjustments (no reuse, duplicate skip).

---

### Combination Sum III (LC 216) — Medium

- **Pattern identification:** Combinations (§10.3), with both a fixed group size `k` *and* a target sum, drawing from the fixed pool `1-9` with no reuse.
- **Recognition clues:** "k numbers from 1-9 summing to n, each used at most once" combines Combination Sum's target-sum base case with Combinations' fixed-size base case — the recursion must satisfy both simultaneously.
- **Step-by-step reasoning:** recurse with a start index (1-9, no reuse, so advance with `i + 1`) and track the remaining sum needed. The base case only records a result once the path reaches length `k` *and* the remaining sum is exactly 0 — reaching length `k` with leftover remaining is a dead end, not a success. Prune early: since the range is sorted by construction, break out of the loop the moment a candidate exceeds the remaining sum.
- **Complexity:** Time `O(C(9, k))` bounded by the small fixed pool, Space `O(k)`.
- python:
```python
def combination_sum3(k: int, n: int) -> list[list[int]]:
    result = []

    def backtrack(start: int, remaining: int, path: list[int]) -> None:
        if len(path) == k:
            if remaining == 0:
                result.append(path[:])
            return
        for i in range(start, 10):
            if i > remaining:
                break                    # 1-9 is already sorted; nothing bigger can help
            path.append(i)
            backtrack(i + 1, remaining - i, path)
            path.pop()

    backtrack(1, n, [])
    return result
```
- Common mistakes: recording a result as soon as `len(path) == k` without also checking `remaining == 0`, which records combinations of the right *size* but the wrong *sum*; missing the early `break`, which still works correctly but explores extra hopeless branches since the pool is small enough that it barely matters here — worth doing anyway as the habitual optimization.
- Alternative approaches: none structurally different — this is Combination Sum II's "no reuse, sorted, prune on remaining" shape applied to the fixed pool `1-9` with an added length constraint.

---

### Generate Parentheses (LC 22) — Medium

- **Pattern identification:** Constraint Pruning (§10.4) — validity is checked *during* construction (never place an invalid character), not after building a complete candidate.
- **Recognition clues:** "generate all combinations of n well-formed pairs of parentheses" needs every generated string to already be balanced — a naive "generate all `2^(2n)` strings, then filter valid ones" approach is exponentially wasteful compared to only ever placing a character that keeps the string on a path to validity.
- **Step-by-step reasoning:** track how many `(` and `)` have been placed so far. An open paren can be placed whenever fewer than `n` have been used; a close paren can be placed whenever fewer close parens have been used than open ones (guaranteeing the string never goes "negative," i.e. never has an unmatched `)`). The base case is reaching length `2n`, at which point the string is guaranteed both balanced and complete.
- **Complexity:** Time `O(4ⁿ / √n)` (the n-th Catalan number, the exact count of valid outputs), Space `O(n)` for recursion depth.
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
            path.pop()
        if close_count < open_count:
            path.append(")")
            backtrack(path, open_count, close_count + 1)
            path.pop()

    backtrack([], 0, 0)
    return result
```
- Common mistakes: allowing a close paren whenever `close_count < n` instead of `close_count < open_count`, which permits an unmatched `)` to be placed before its matching `(`; generating all `2^(2n)` binary strings of parens and filtering for validity afterward, which is correct but explores vastly more branches than the pruned version ever needs to.
- Alternative approaches: none structurally different — every efficient solution to this problem uses some form of "track open/close counts, prune invalid placements immediately."

---

### Word Search (LC 79) — Medium

- **Pattern identification:** Constraint Pruning (§10.4) on a grid, with in-place visited marking.
- **Recognition clues:** "does a word exist by moving to adjacent grid cells" is a DFS-with-backtracking problem where each step must match the next required character.
- **Step-by-step reasoning:** try starting a DFS from every grid cell matching the word's first letter. At each step, check the current cell matches the required character; if so, mark it temporarily visited, recurse into all four neighbors for the next character, then restore the cell regardless of outcome.
- **Complexity:** Time `O(rows * cols * 4^L)` where `L` is the word length (pruned heavily in practice), Space `O(L)` for the recursion stack.
- python:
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

    for r in range(rows):
        for c in range(cols):
            if backtrack(r, c, 0):
                return True
    return False
```
- Common mistakes: forgetting to restore `board[r][c]` after exploring all four directions, which corrupts the board for other starting cells or other branches; using a separate `visited` set instead of in-place marking works too, but is extra bookkeeping for no benefit here.
- Alternative approaches: combining with a trie (`08-tries`) is the standard upgrade when searching for *many* words at once (Word Search II), but is unnecessary overhead for a single target word.

---

### Palindrome Partitioning (LC 131) — Medium

- **Pattern identification:** Combinations (§10.3)-style partitioning, with a palindrome-validity prune at each step.
- **Recognition clues:** "partition a string so every piece is a palindrome" is "choose where to cut next," validated at each cut — a direct pruning-backtracking setup.
- **Step-by-step reasoning:** at each recursive call, try every possible next cut point; only recurse into a cut if the substring up to that point is a palindrome (checked directly, or via precomputed palindrome table for efficiency). The base case is reaching the end of the string, at which point the current partition is complete and valid.
- **Complexity:** Time `O(2ⁿ * n)` worst case (exponential partitions, each palindrome check up to `O(n)`), Space `O(n)` for recursion depth.
- python:
```python
def partition(s: str) -> list[list[str]]:
    result = []

    def is_palindrome(sub: str) -> bool:
        return sub == sub[::-1]

    def backtrack(start: int, path: list[str]) -> None:
        if start == len(s):
            result.append(path[:])
            return
        for end in range(start + 1, len(s) + 1):
            substring = s[start:end]
            if is_palindrome(substring):
                path.append(substring)
                backtrack(end, path)
                path.pop()

    backtrack(0, [])
    return result
```
- Common mistakes: checking palindrome-ness after building the full partition instead of pruning at each cut, which explores far more branches than necessary; recomputing palindrome checks from scratch repeatedly instead of memoizing them (a valid optimization for longer strings — see `15-1d-dynamic-programming`).
- Alternative approaches: precomputing an `is_pal[i][j]` table with 2D DP (`16-2d-dynamic-programming`) before the backtracking pass turns each palindrome check into `O(1)`, a meaningful speedup for longer strings.

---

### Restore IP Addresses (LC 93) — Medium

- **Pattern identification:** Combinations (§10.3)-style partitioning, like Palindrome Partitioning, but the "is this cut valid" check is a numeric-range rule instead of a palindrome check, plus a hard requirement of exactly 4 segments.
- **Recognition clues:** "insert dots to form all valid IP addresses" is "choose where to cut next," constrained by both a fixed segment count (4) and each segment's own validity (numeric, `0-255`, no leading zero unless the segment is exactly `"0"`).
- **Step-by-step reasoning:** at each recursive call, try cutting the next segment at length 1, 2, or 3 characters. Reject a cut immediately if it has a leading zero on a multi-character segment, or its numeric value exceeds 255 — both are pruned *before* recursing, not checked after. The base case requires both `len(parts) == 4` and the whole string consumed (`start == n`) — reaching 4 segments too early, with characters left over, is not a valid answer.
- **Complexity:** Time `O(1)` amortized per candidate in practice (the segment count and length are both capped at small constants: 4 segments, each up to 3 digits), Space `O(1)` beyond the output.
- python:
```python
def restore_ip_addresses(s: str) -> list[str]:
    result = []
    n = len(s)

    def backtrack(start: int, parts: list[str]) -> None:
        if len(parts) == 4:
            if start == n:
                result.append(".".join(parts))
            return
        for end in range(start + 1, min(start + 3, n) + 1):
            segment = s[start:end]
            if len(segment) > 1 and segment[0] == "0":
                continue                     # no leading zero on a multi-digit segment
            if int(segment) > 255:
                continue
            parts.append(segment)
            backtrack(end, parts)
            parts.pop()

    backtrack(0, [])
    return result
```
- Common mistakes: forgetting the leading-zero check, which lets segments like `"01"` (not a valid representation of 1) slip through; checking `len(parts) == 4` alone without also requiring `start == n`, which would accept a 4-segment prefix even if characters from the original string were left unconsumed.
- Alternative approaches: since each segment is at most 3 characters and there are exactly 4 of them, four nested loops (one per segment's length) can enumerate the same candidates without recursion — correct, but far less general and harder to read than the backtracking version.

---

### Letter Combinations of a Phone Number (LC 17) — Medium

- **Pattern identification:** Combinations-style backtracking (§10.3), one fixed choice-set per digit position instead of one shared pool.
- **Recognition clues:** "all letter combinations a phone number could represent" is a Cartesian product across positions, each position's choices coming from a different fixed set (the digit's letters).
- **Step-by-step reasoning:** map each digit to its letters. Recurse by position (not by a shared start index into one array) — at each position, try every letter that digit could represent, append it, recurse to the next digit, then pop.
- **Complexity:** Time `O(4ⁿ * n)` where `n` is the number of digits (some digits map to 4 letters), Space `O(n)` for recursion depth.
- python:
```python
def letter_combinations(digits: str) -> list[str]:
    if not digits:
        return []

    digit_to_letters = {
        "2": "abc", "3": "def", "4": "ghi", "5": "jkl",
        "6": "mno", "7": "pqrs", "8": "tuv", "9": "wxyz",
    }
    result = []

    def backtrack(index: int, path: list[str]) -> None:
        if index == len(digits):
            result.append("".join(path))
            return
        for letter in digit_to_letters[digits[index]]:
            path.append(letter)
            backtrack(index + 1, path)
            path.pop()

    backtrack(0, [])
    return result
```
- Common mistakes: forgetting the empty-input edge case (`digits == ""` should return `[]`, not `[""]`, per the problem's convention); building combinations with nested loops for a fixed number of digits instead of a general recursive approach that handles any input length.
- Alternative approaches: an iterative BFS-style approach that builds up the result list digit by digit (starting from `[""]` and expanding) achieves the same result without recursion.

---

### Sudoku Solver (LC 37) — Hard

- **Pattern identification:** Constraint Pruning (§10.4), the same "track row/column/box constraint sets, check in `O(1)` before placing" idea N-Queens uses, applied to a 9x9 grid with three overlapping constraint groups per cell instead of N-Queens' column-plus-two-diagonals.
- **Recognition clues:** "fill the board so every row, column, and 3x3 box contains 1-9 exactly once" is a placement problem with an explicit validity rule checked at every step — the signature Constraint Pruning shape, just with more constraint groups than N-Queens.
- **Step-by-step reasoning:** precompute which digits are already used in each row, column, and 3x3 box, and collect the list of empty cells to fill. Backtrack through the empty cells in order: at each one, try every digit 1-9 not already present in that cell's row, column, or box; place it (updating all three constraint sets), recurse to the next empty cell, and if no digit leads to a full solution, undo the placement and try the next digit. Return `True` the instant every empty cell is filled — this is a "does a solution exist" search (§10.4-style short-circuit from `01-basics.md`), not a "collect every solution" one, since Sudoku is guaranteed to have exactly one.
- **Complexity:** Time technically exponential in the worst case, but the row/column/box pruning cuts the practical branching factor low enough to solve real puzzles almost instantly, Space `O(1)` beyond the fixed-size constraint sets and the recursion stack (bounded by 81).
- python:
```python
def solve_sudoku(board: list[list[str]]) -> None:
    rows = [set() for _ in range(9)]
    cols = [set() for _ in range(9)]
    boxes = [set() for _ in range(9)]
    empties = []

    for r in range(9):
        for c in range(9):
            val = board[r][c]
            if val == ".":
                empties.append((r, c))
            else:
                rows[r].add(val)
                cols[c].add(val)
                boxes[(r // 3) * 3 + c // 3].add(val)

    def backtrack(i: int) -> bool:
        if i == len(empties):
            return True
        r, c = empties[i]
        box = (r // 3) * 3 + c // 3
        for digit in "123456789":
            if digit in rows[r] or digit in cols[c] or digit in boxes[box]:
                continue
            board[r][c] = digit
            rows[r].add(digit); cols[c].add(digit); boxes[box].add(digit)
            if backtrack(i + 1):
                return True
            board[r][c] = "."
            rows[r].remove(digit); cols[c].remove(digit); boxes[box].remove(digit)
        return False

    backtrack(0)
```
- Common mistakes: re-scanning the entire row/column/box on every placement attempt (`O(9)` per check, repeated for every digit tried) instead of maintaining constraint sets updated incrementally — correct either way, but far slower on harder puzzles; forgetting to undo a placement (`board[r][c] = "."` and removing from all three sets) when backtracking out of a dead-end digit, which corrupts the constraint sets for every subsequent attempt.
- Alternative approaches: choosing the empty cell with the *fewest* remaining valid digits first (a constraint-propagation heuristic, sometimes called "minimum remaining values") instead of filling cells in fixed left-to-right order finds contradictions faster and is the standard optimization for harder puzzles, at the cost of extra bookkeeping per step.

---

<!-- nav:bottom -->
**◀ Previous:** [Backtracking — Practice](04-practice.md) · **Next ▶:** [Intervals — Basics](../11-intervals/01-basics.md)
