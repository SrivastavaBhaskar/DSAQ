[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Stack — Pattern](02-pattern.md) · **Next ▶:** [Stack — Practice](04-practice.md)

## 4. Stack

Each entry below ends with a short **Sketch** — enough code to see the shape of the idea, not a full annotated walkthrough (that's what `05-practice-solutions.md` is for).

---

### Valid Parentheses (LC 20)

- **Why this problem matters:** it's the archetypal basic-stack problem — every later stack problem in this guide traces back to this shape.
- **Which new idea it introduces:** using the stack's top as the single source of truth for "what must close next."
- **What to focus on while reading the solution:** the two failure conditions — an empty stack when a closer arrives, and a non-empty stack at the very end — are both necessary; a solution missing either is subtly wrong.
- **Key takeaway:** matching/nesting problems reduce to "does the top of the stack agree with what I'm seeing now?"
- **Common mistakes:** forgetting the final `not stack` check, which lets unbalanced strings like `"((("` pass incorrectly.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def is_valid(s: str) -> bool:
    stack = []
    pairs = {")": "(", "]": "[", "}": "{"}
    for char in s:
        if char in "([{":
            stack.append(char)
        elif not stack or stack[-1] != pairs[char]:
            return False
        else:
            stack.pop()
    return not stack
```

---

### Min Stack (LC 155)

- **Why this problem matters:** it teaches you to make a stack answer a *second* question (current minimum) in `O(1)`, not just push/pop.
- **Which new idea it introduces:** maintaining a second, parallel stack that tracks "the minimum as of this point in history," so popping the main stack automatically "undoes" the minimum too.
- **What to focus on while reading the solution:** the min-stack pushes a new minimum on *every* push (even if it's not a new overall minimum, it repeats the current minimum) — this is what makes popping symmetric and correct.
- **Key takeaway:** when you need `O(1)` access to some aggregate over "everything currently on the stack," maintain that aggregate as its own parallel stack rather than recomputing it.
- **Common mistakes:** using a single variable for the minimum instead of a stack — a single variable can't be "un-updated" when the minimum element gets popped.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
class MinStack:
    def __init__(self):
        self.stack = []
        self.min_stack = []

    def push(self, val: int) -> None:
        self.stack.append(val)
        new_min = min(val, self.min_stack[-1]) if self.min_stack else val
        self.min_stack.append(new_min)

    def pop(self) -> None:
        self.stack.pop()
        self.min_stack.pop()

    def top(self) -> int:
        return self.stack[-1]

    def get_min(self) -> int:
        return self.min_stack[-1]
```

---

### Evaluate Reverse Polish Notation (LC 150)

- **Why this problem matters:** it's the cleanest demonstration of a stack evaluating an expression, a step toward understanding how calculators and compilers use stacks.
- **Which new idea it introduces:** operands get pushed, and an operator pops exactly two operands, computes a result, and pushes that result back — the stack shrinks and grows as the expression resolves.
- **What to focus on while reading the solution:** pay attention to the *order* operands are popped in — the first pop is the right-hand operand, the second is the left-hand operand, which matters for non-commutative operations like subtraction and division.
- **Key takeaway:** postfix notation removes the need for parentheses/precedence entirely because a stack evaluates it in exactly one linear pass.
- **Common mistakes:** swapping the operand order on subtraction/division (`b - a` instead of `a - b` when `a` was pushed before `b`).
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def eval_rpn(tokens: list[str]) -> int:
    stack = []
    ops = {"+": lambda a, b: a + b, "-": lambda a, b: a - b,
           "*": lambda a, b: a * b, "/": lambda a, b: int(a / b)}
    for token in tokens:
        if token in ops:
            b, a = stack.pop(), stack.pop()
            stack.append(ops[token](a, b))
        else:
            stack.append(int(token))
    return stack[-1]
```

---

### Daily Temperatures (LC 739)

- **Why this problem matters:** it's the introductory monotonic-stack problem — "days until warmer" is "next greater element," phrased as a distance instead of a value.
- **Which new idea it introduces:** storing *indices* on the stack instead of values, so that once a match is found, the distance (`current index - popped index`) is directly computable.
- **What to focus on while reading the solution:** trace by hand why the stack stays in decreasing order of temperature — every element pushed is, at the moment it's pushed, colder than or equal to everything below it that hasn't found its answer yet.
- **Key takeaway:** "next greater element" problems become "distance to next greater element" problems for free once you store indices instead of values on the stack.
- **Common mistakes:** using a nested loop (`O(n²)`) because the monotonic-stack `O(n)` trick isn't obvious at first; forgetting to initialize the result array with a default (usually `0`) for days with no warmer day ahead.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def daily_temperatures(temps: list[int]) -> list[int]:
    result = [0] * len(temps)
    stack = []   # indices, decreasing temperatures
    for i, t in enumerate(temps):
        while stack and temps[stack[-1]] < t:
            prev = stack.pop()
            result[prev] = i - prev
        stack.append(i)
    return result
```

---

### Largest Rectangle in Histogram (LC 84)

- **Why this problem matters:** it's the hardest stack problem in the standard set, and shows the monotonic stack computing *areas*, not just next-greater relationships.
- **Which new idea it introduces:** when a bar is popped because a shorter bar arrived, the popped bar's rectangle width is now fully determined — bounded on the right by the current index, and on the left by whatever is now on top of the stack (the nearest bar shorter than it).
- **What to focus on while reading the solution:** the stack maintains indices of *increasing* height; each pop computes "the maximum rectangle achievable using the popped bar as the shortest bar in the rectangle," which is the key mental model for the whole problem.
- **Key takeaway:** a monotonic stack doesn't just answer "what's the next greater/smaller value" — the moment of popping can itself represent "this element's influence has just been fully resolved," which is a much more general and powerful idea.
- **Common mistakes:** forgetting to append a sentinel `0`-height bar at the end (or otherwise handling leftover stack contents after the main loop) to force all remaining bars to be resolved.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def largest_rectangle_area(heights: list[int]) -> int:
    stack = []   # indices, increasing heights
    max_area = 0
    for i, h in enumerate(heights + [0]):
        while stack and heights[stack[-1]] >= h:
            height = heights[stack.pop()]
            width = i if not stack else i - stack[-1] - 1
            max_area = max(max_area, height * width)
        stack.append(i)
    return max_area
```

---

### Remove All Adjacent Duplicates In String (LC 1047)

- **Why this problem matters:** it's a clean second example of Basic Stack after Valid Parentheses, showing the pattern applied to "cancel adjacent equal pairs" instead of "match nested brackets" — a subtly different but equally common shape.
- **Which new idea it introduces:** using the stack to represent "the string built so far, with all cancellations already applied," where each new character either extends the stack or cancels its top, and the final stack content *is* the answer (joined back into a string).
- **What to focus on while reading the solution:** notice why a single left-to-right pass with a stack correctly handles *cascading* cancellations (e.g. `"abbaca"` → removing `"bb"` exposes `"aa"`, which then also cancels) — something a naive repeated-scan approach would need multiple passes to catch, but the stack resolves in one pass because each cancellation immediately re-exposes the previous character as the new "top."
- **Key takeaway:** "remove adjacent equal pairs, possibly cascading" is a basic-stack problem in disguise — the stack's top is always "the character that would become newly adjacent to whatever comes next," which is exactly what a cascading cancellation needs.
- **Common mistakes:** trying to solve this by repeatedly scanning and removing pairs until no more are found (correct, but potentially `O(n²)` in the worst case) instead of the one-pass `O(n)` stack approach.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def remove_duplicates(s: str) -> str:
    stack = []
    for char in s:
        if stack and stack[-1] == char:
            stack.pop()      # cancel the adjacent pair
        else:
            stack.append(char)
    return "".join(stack)
```

---

### Basic Calculator II (LC 227)

- **Why this problem matters:** it's the direct application of `02-pattern.md` §4.3's expression-evaluation technique, and the problem that motivates keeping a stack of *pending contributions* rather than a single running total.
- **Which new idea it introduces:** handling operator precedence (`*`/`/` before `+`/`-`) without a separate precedence table or recursion, by immediately resolving `*`/`/` against the stack's top the moment they're encountered, while `+`/`-` simply defer their operand onto the stack for later summation.
- **What to focus on while reading the solution:** trace through `"3+2*2"` by hand — notice `3` gets pushed as `+3`, then when `*` is encountered with `2` as the pending number, the stack's top (`2`, from `2*2`... walk carefully through the exact token order) gets popped, multiplied, and pushed back, so by the time the expression ends, the stack holds only values that are ready to be summed directly.
- **Key takeaway:** operator precedence doesn't require building a parse tree — deferring low-precedence operators (as stack pushes) while immediately resolving high-precedence ones (as stack pop-compute-push) achieves the same result in a single linear pass.
- **Common mistakes:** forgetting the sentinel "flush the last number" step at the end of the loop (see §4.3's common mistakes), which silently drops the expression's final term.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def calculate(s: str) -> int:
    stack = []
    num = 0
    sign = "+"
    for i, char in enumerate(s + "+"):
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
                stack.append(int(stack.pop() / num))
            sign = char
            num = 0
    return sum(stack)
```

---

<!-- nav:bottom -->
**◀ Previous:** [Stack — Pattern](02-pattern.md) · **Next ▶:** [Stack — Practice](04-practice.md)
