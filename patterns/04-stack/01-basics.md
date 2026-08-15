[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Sliding Window — Practice Solutions](../03-sliding-window/05-practice-solutions.md) · **Next ▶:** [Stack — Pattern](02-pattern.md)

# Basics — Stack

## Where this fits

1. **`01-basics.md`** (this file) — the Python knowledge this topic needs.
2. **`02-pattern.md`** — the general technique.
3. **`03-guided-solutions.md`** — classic problems, explained.
4. **`04-practice.md`** — problems with no hints.
5. **`05-practice-solutions.md`** — the answer key.

## Before you start

> This topic is mostly self-contained — you just need the list basics from [`01-arrays-and-hashing`](../01-arrays-and-hashing/01-basics.md). No sorting or hashing required here.

## A stack is "last in, first out"

A stack only lets you look at or remove the item you added *most recently* — like a stack of plates, you take from the top. Python's `list` already does this: `.append()` adds to the top, `.pop()` removes from the top.

```python
stack = []
stack.append(1)
stack.append(2)
stack.append(3)
print(stack)        # => [1, 2, 3]

top = stack.pop()
print(top)           # => 3   (the most recently added item)
print(stack)         # => [1, 2]
```

Peeking at the top without removing it is just indexing the last element:

```python
print(stack[-1])    # => 2   (still there, not removed)
```

Checking if a stack is empty uses the same truthy-check as any list:

```python
if not stack:
    print("empty")
```

## Why a stack, and not just a list?

Every stack operation you'll use — `append`, `pop`, `[-1]`, and truthiness — is already `O(1)`. The *pattern* isn't about a special data structure (in Python it's literally a list); it's about the specific way you use it: always adding/removing from one end, and using what's currently on top to make a decision about the next element.

```python
def is_balanced(s: str) -> bool:
    stack = []
    pairs = {")": "(", "]": "[", "}": "{"}

    for char in s:
        if char in "([{":
            stack.append(char)
        elif char in ")]}":
            if not stack or stack[-1] != pairs[char]:
                return False
            stack.pop()

    return not stack   # everything must have been matched and popped

print(is_balanced("({[]})"))  # => True
print(is_balanced("(]"))      # => False
```

Here the stack remembers "what's currently open, in order," and every closing bracket is checked against — and removes — whatever is currently on top.

## Tracing it by hand

Trace `is_balanced("({[]})")` character by character:

| char | action | stack after |
|---|---|---|
| `(` | opening → push | `['(']` |
| `{` | opening → push | `['(', '{']` |
| `[` | opening → push | `['(', '{', '[']` |
| `]` | closing → top is `[`, matches → pop | `['(', '{']` |
| `}` | closing → top is `{`, matches → pop | `['(']` |
| `)` | closing → top is `(`, matches → pop | `[]` |

At the end, the stack is empty — every opener found its matching closer, in the right order, so the function returns `True`. Notice the stack's top is *always* exactly the most recently opened, still-unclosed bracket — that's what makes checking `stack[-1]` against each closer the correct check, rather than, say, checking the *first* thing pushed.

Now contrast with `is_balanced("(]")`: `(` gets pushed, then `]` arrives — `pairs["]"]` is `"["`, but `stack[-1]` is `"("`, a mismatch, so the function returns `False` immediately without needing to look at the rest of the string.

## Using a stack to evaluate a simple expression

A very common stack use is walking through tokens and using the stack to hold "results still waiting to be combined" — here's a minimal version that evaluates a postfix (operator-after-operands) expression:

```python
def evaluate_postfix(tokens: list[str]) -> int:
    stack = []
    for token in tokens:
        if token in "+-*/":
            b = stack.pop()      # second operand (pushed most recently)
            a = stack.pop()      # first operand
            if token == "+":
                stack.append(a + b)
            elif token == "-":
                stack.append(a - b)
            elif token == "*":
                stack.append(a * b)
            else:
                stack.append(a // b)
        else:
            stack.append(int(token))
    return stack[-1]

print(evaluate_postfix(["2", "1", "+", "3", "*"]))   # => 9   (2+1)*3
```

Numbers get pushed as they're seen; an operator pops the two most recent numbers, combines them, and pushes the result right back — so the stack always holds "values not yet consumed by a later operator."

## Try it yourself

- Push the numbers 1 through 5 onto a stack, then pop them all off and print each one — what order do they print in?
- Modify `is_balanced` to also return the index of the first mismatched character (or `-1` if none).
- Write a function that reverses a string using a stack (push every character, then pop them all).
- Trace `evaluate_postfix(["4", "2", "-"])` by hand, writing down the stack after each token.
- Predict what `is_balanced("([)]")` returns before running it, and explain why in terms of the stack's top.

## ✅ You're ready when you can…

- [ ] Use a Python `list` as a stack with `.append()`, `.pop()`, and `[-1]`.
- [ ] Explain "last in, first out" in your own words.
- [ ] Trace through `is_balanced` by hand on a small input and predict its output.
- [ ] Recognize that a stack is useful whenever a decision about "now" depends on "the most recent unresolved thing."
- [ ] Trace a simple postfix expression evaluation by hand, explaining why operands pop in "second, then first" order.

When those feel natural, move on to [`02-pattern.md`](02-pattern.md).

---

<!-- nav:bottom -->
**◀ Previous:** [Sliding Window — Practice Solutions](../03-sliding-window/05-practice-solutions.md) · **Next ▶:** [Stack — Pattern](02-pattern.md)
