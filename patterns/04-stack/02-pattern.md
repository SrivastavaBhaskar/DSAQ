[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Stack — Basics](01-basics.md) · **Next ▶:** [Stack — Guided Solutions](03-guided-solutions.md)

## 4. Stack

A stack is the right tool whenever the correctness of "now" depends on the most recently seen, still-unresolved item — nested structures (brackets, expressions) and "next greater/smaller element" questions are the two dominant shapes.

---

### 4.1 Basic Stack

**Recognition clues**
- The problem involves matching, nesting, or pairing (brackets, tags, nested expressions).
- You need to process something in reverse of the order it completed (undo operations, reversing a sequence).
- The phrase "most recent unmatched/unresolved item" applies naturally.

**Intuition**
A stack mirrors the structure of nesting itself: when something opens, push it; when something closes, it must match whatever is currently on top, because that's the innermost unresolved thing. This is exactly how nested parentheses, function calls, and expression evaluation naturally resolve.

**Generic algorithm**
1. Create an empty stack.
2. Iterate through the input.
3. On an "opening" or "push-worthy" event, push relevant data onto the stack.
4. On a "closing" or "resolve" event, check (and usually pop) the top of the stack — it must be consistent with the current event, or the input is invalid.
5. At the end, the stack should be empty if everything was matched (or contain the final unresolved state, depending on the problem).

**Python template**
```python
def process_with_stack(items: list) -> bool:
    stack = []
    for item in items:
        if is_opening(item):
            stack.append(item)
        else:
            if not stack or not matches(stack[-1], item):
                return False
            stack.pop()
    return not stack
```

**Worked example**
Trace `process_with_stack` (as `is_balanced` from `01-basics.md`) on `"([)]"` — a string that's tricky precisely because it *looks* balanced at a glance (equal numbers of each bracket type) but isn't correctly nested:

| char | action | stack after | note |
|---|---|---|---|
| `(` | push | `['(']` | |
| `[` | push | `['(', '[']` | |
| `)` | closing → top is `[`, expected `(` | — | **mismatch → return `False`** |

The stack catches this immediately, because it doesn't just count brackets — it enforces *order*. A simpler approach like "count opens and closes per type" would incorrectly call this balanced (one `(`/`)` pair, one `[`/`]` pair), missing that they're interleaved incorrectly. This is the core reason a stack, not a counter, is the right tool for nesting problems.

**Time complexity** `O(n)` — each item is pushed and popped at most once.
**Space complexity** `O(n)` in the worst case (all items pushed, nothing popped).

**Common mistakes**
- Forgetting to check `if not stack` before peeking/popping, causing an error on malformed input (e.g. a closing bracket with nothing open).
- Forgetting the final check that the stack is empty — a string like `"((("` never triggers a mismatch mid-scan but is still invalid.

**Variations**
- Storing more than a single character per stack entry (e.g. `(value, index)` pairs) when the final answer needs position information, not just validity.
- Using a stack to simulate recursion iteratively (common for tree/expression traversal without recursion).

**Related patterns**
- [4.2 Monotonic Stack](#42-monotonic-stack)
- [4.3 Expression Evaluation (Operators & Parentheses)](#43-expression-evaluation-operators--parentheses)
- `07-trees` §7.1 DFS, which can be implemented with an explicit stack instead of recursion.

---

### 4.2 Monotonic Stack

**Recognition clues**
- The problem asks for "next greater element," "next smaller element," "days until a warmer temperature," or similar.
- You need, for each element, information about the nearest element to its left or right satisfying a comparison.
- Brute force would compare each element against many others, an `O(n²)` scan.

**Intuition**
Keep the stack's elements in strictly increasing (or decreasing) order at all times. When a new element would break that order, it means the new element is the answer ("next greater/smaller") for everything it just popped off — so pop them, record the answer for each, and only then push the new element. Every element is pushed once and popped at most once, so the whole scan is `O(n)` despite the inner `while` loop.

**Generic algorithm**
1. Create an empty stack that will hold indices (usually), kept monotonic by the *values* at those indices.
2. Iterate through the array.
3. While the stack is non-empty and the current element breaks the monotonic order with the element at the top's index, pop the top and record the current index/value as its answer.
4. Push the current index.
5. Anything left on the stack at the end has no answer (e.g. "no greater element exists").

**Python template**
```python
def next_greater_elements(nums: list[int]) -> list[int]:
    result = [-1] * len(nums)
    stack = []  # indices, values strictly decreasing from bottom to top

    for i, num in enumerate(nums):
        while stack and nums[stack[-1]] < num:
            prev_index = stack.pop()
            result[prev_index] = num
        stack.append(i)

    return result
```

**Worked example**
Trace `next_greater_elements([2, 1, 2, 4, 3])`:

| `i` | `num` | pop while `nums[stack[-1]] < num` | `result` updates | stack after push |
|---|---|---|---|---|
| 0 | 2 | — (stack empty) | — | `[0]` |
| 1 | 1 | — (`nums[0]=2` not `< 1`) | — | `[0, 1]` |
| 2 | 2 | pop 1 (`nums[1]=1 < 2`) | `result[1] = 2` | `[0, 2]` |
| 3 | 4 | pop 2 (`nums[2]=2 < 4`), pop 0 (`nums[0]=2 < 4`) | `result[2] = 4`, `result[0] = 4` | `[3]` |
| 4 | 3 | — (`nums[3]=4` not `< 3`) | — | `[3, 4]` |

Final `result = [4, 2, 4, -1, -1]` — indices 3 and 4 never found a greater element to their right, so they keep the default `-1`. Notice index `0`'s answer wasn't resolved until index `3` arrived, three steps later — the stack is exactly what let that pending question stay "open" without needing to rescan from index `0` when the answer finally showed up.

**Time complexity** `O(n)` — despite the nested loop, each index is pushed once and popped at most once, so total operations are bounded by `2n`.
**Space complexity** `O(n)` for the stack in the worst case.

**Common mistakes**
- Assuming this is `O(n²)` because of the nested `while` loop — it's not, because of the amortized "push once, pop once" bound; convince yourself of this with the phone-book-style argument from [`00-foundations.md`](../00-foundations.md).
- Storing values instead of indices when the final answer needs position information (like "how many days until").
- Getting the comparison direction backward — decide up front whether you want *next greater* (strictly increasing stack, pop on `<`) or *next smaller* (strictly decreasing stack, pop on `>`).

**Variations**
- Running the scan right-to-left instead of left-to-right when the question is about the *previous* greater/smaller element instead of the *next* one.
- Combining with a fixed-size sliding window (see `03-sliding-window` §3.3) using a monotonic deque for windowed max/min.
- Using the stack to compute areas/widths (e.g. largest rectangle in a histogram), where popped elements represent the boundaries of a region.
- Greedily building the smallest/largest possible result by popping worse-ordered digits/characters off the top before pushing the next one (e.g. Remove K Digits).

**Related patterns**
- [4.1 Basic Stack](#41-basic-stack)
- `03-sliding-window` §3.3 Monotonic Deque for Window Extremes, the sliding-window sibling of this exact idea.

---

### 4.3 Expression Evaluation (Operators & Parentheses)

**Recognition clues**
- The problem asks you to evaluate a mathematical expression given as a string, with operators (`+ - * /`) and possibly parentheses and operator precedence.
- The phrase "implement a basic calculator" is the direct signature.

**Intuition**
A stack naturally represents "results still waiting to be combined." Numbers get pushed as they're parsed; when an operator with lower precedence appears (or a closing parenthesis is reached), everything higher-precedence sitting on top of the stack gets resolved first. This mirrors exactly how you'd evaluate an expression by hand — finish the multiplication before adding — without needing to build a full expression tree.

**Generic algorithm (no parentheses, `+ - * /`)**
1. Walk the expression, accumulating digits into the current number.
2. When you hit an operator (or the end of the string), decide what to do with the *previous* operator and the number just finished:
   - `+`/`-`: push the number (negated for `-`) directly onto the stack.
   - `*`/`/`: pop the stack's top, combine it with the current number immediately, and push the result back — this is what gives `*`/`/` higher precedence without a separate precedence table.
3. Track the current operator as "the operator that will apply to the *next* number found."
4. At the end, the answer is the sum of everything left on the stack.

**Generic algorithm (with parentheses)**
1. Use a stack to save "the running result and sign so far" whenever a `(` is encountered, then reset to a fresh running total for the sub-expression inside.
2. When a `)` is encountered, combine the just-finished sub-expression's result with whatever was saved on the stack before the `(`.
3. Everything else proceeds as in the no-parentheses case.

**Python template**
```python
def evaluate(expression: str) -> int:
    stack = []
    num = 0
    sign = "+"

    for i, char in enumerate(expression + "+"):    # sentinel forces final flush
        if char.isdigit():
            num = num * 10 + int(char)
        elif char in "+-*/":
            if sign == "+":
                stack.append(num)
            elif sign == "-":
                stack.append(-num)
            elif sign == "*":
                stack.append(stack.pop() * num)
            elif sign == "/":
                stack.append(int(stack.pop() / num))   # truncate toward zero
            sign = char
            num = 0

    return sum(stack)
```

**Time complexity** `O(n)` — one pass over the expression.
**Space complexity** `O(n)` for the stack in the worst case (all additions/subtractions, nothing collapsed).

**Common mistakes**
- Forgetting the sentinel character (or equivalent "flush the last number" logic) at the end of the loop, which drops the final number's contribution entirely.
- For `*`/`/`, forgetting to `pop()` the previous value before combining — the whole point of immediate combination is that the stack should never hold an *unresolved* multiplication or division.
- For division, using `//` instead of truncating toward zero, which gives the wrong result for negative operands (see the same trap discussed in `17-bit-manipulation`'s Reverse Integer).

**Variations**
- Adding parentheses support requires a second stack (or recursion) to save/restore the running total and sign whenever entering/exiting a `(...)` group.
- Evaluating a fully general expression tree (not just flat left-to-right operators) usually moves from a single stack to two stacks (one for values, one for pending operators) or a recursive-descent parser.

**Related patterns**
- [4.1 Basic Stack](#41-basic-stack), whose bracket-matching logic underlies the parenthesized variant of this pattern.
- `10-backtracking`, for expression *construction* problems (like Different Ways to Add Parentheses) rather than expression *evaluation*.

---

<!-- nav:bottom -->
**◀ Previous:** [Stack — Basics](01-basics.md) · **Next ▶:** [Stack — Guided Solutions](03-guided-solutions.md)
