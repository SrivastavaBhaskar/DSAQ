[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Binary Search — Practice Solutions](../05-binary-search/05-practice-solutions.md) · **Next ▶:** [Linked List — Pattern](02-pattern.md)

# Basics — Linked List

## Where this fits

1. **`01-basics.md`** (this file) — the Python knowledge this topic needs.
2. **`02-pattern.md`** — the general technique.
3. **`03-guided-solutions.md`** — classic problems, explained.
4. **`04-practice.md`** — problems with no hints.
5. **`05-practice-solutions.md`** — the answer key.

## Before you start

> This topic reuses the fast/slow idea from [`02-two-pointers`](../02-two-pointers/01-basics.md) §2.2, applied to a new data structure instead of an array. Everything else here — the `Node` class, pointer-chasing loops — is new.

## What a linked list actually is

Unlike a `list`, a linked list isn't one contiguous block — it's a chain of individual objects ("nodes"), each holding a value and a reference to the *next* node.

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

# build 1 -> 2 -> 3 by hand
third = ListNode(3)
second = ListNode(2, third)
head = ListNode(1, second)
```

There's no `nums[i]` here — to reach the third node, you must walk the chain one `next` at a time.

## Walking the chain

```python
def print_list(head: ListNode) -> None:
    current = head
    while current:
        print(current.val, end=" -> ")
        current = current.next
    print("None")

print_list(head)   # => 1 -> 2 -> 3 -> None
```

`current = current.next` is the linked-list equivalent of `i += 1` — it's how you "advance" through the structure.

## Building a list from a Python list (for testing)

Most of the time you'll convert a plain Python list into a linked list to test your code against:

```python
def build_linked_list(values: list[int]) -> ListNode:
    dummy = ListNode()
    tail = dummy
    for val in values:
        tail.next = ListNode(val)
        tail = tail.next
    return dummy.next   # skip the dummy, return the real head

head = build_linked_list([1, 2, 3])
print_list(head)   # => 1 -> 2 -> 3 -> None
```

Notice the `dummy` node: it's a throwaway placeholder that always precedes the real head, which avoids writing special-case code for "what if the list is empty" or "what if we're inserting at the very front." You'll see this trick constantly in `02-pattern.md`.

## Rewiring pointers

The defining move in this topic is changing `.next` references to restructure the list, rather than moving values around.

```python
def reverse_list(head: ListNode) -> ListNode:
    prev = None
    current = head
    while current:
        next_node = current.next   # save before overwriting
        current.next = prev        # reverse the pointer
        prev = current
        current = next_node
    return prev   # prev is the new head

reversed_head = reverse_list(build_linked_list([1, 2, 3]))
print_list(reversed_head)   # => 3 -> 2 -> 1 -> None
```

The `next_node = current.next` line is essential — once you overwrite `current.next`, you'd otherwise lose the ability to move forward.

## Tracing it by hand

Trace `reverse_list` on the 3-node list `1 -> 2 -> 3 -> None`:

| step | `prev` | `current` | `next_node` (saved) | after `current.next = prev` |
|---|---|---|---|---|
| start | `None` | `1` | — | — |
| 1 | `None` | `1` | `2` | `1.next = None` (1 now points nowhere) |
| — advance — | `1` | `2` | — | — |
| 2 | `1` | `2` | `3` | `2.next = 1` (2 now points back to 1) |
| — advance — | `2` | `3` | — | — |
| 3 | `2` | `3` | `None` | `3.next = 2` (3 now points back to 2) |
| — advance — | `3` | `None` | — | loop ends |

The function returns `prev`, which is `3` — the new head. Walking `3.next → 2.next → 1.next → None` now gives `3 -> 2 -> 1 -> None`, confirming the reversal. Notice that at every step, the part of the list "behind" `current` is already fully reversed and correctly wired — `current` is the boundary between "already flipped" and "not yet touched," much like `slow`/`fast` mark a boundary in `02-two-pointers`.

## A common gotcha: losing the original head

Once you reverse (or otherwise heavily rewire) a list, the variable you originally called `head` no longer points to the start of anything meaningful — it now sits somewhere in the *middle* of the reversed structure (in the example above, the original `head`, node `1`, ends up last). This trips people up constantly:

```python
head = build_linked_list([1, 2, 3])
reverse_list(head)          # return value is thrown away here — bug!
print_list(head)             # => 1 -> None   (looks like data got lost, but it's just node 1, now the tail)
```

Always capture the return value of a function that rewires the list's head (`new_head = reverse_list(head)`), and remember that the original `head` variable is now just "some node," not "the start of the list," once the pointers have changed underneath it.

## Try it yourself

- Build a linked list from `[5, 10, 15]` and print it.
- Write a function that counts the number of nodes in a linked list.
- Trace `reverse_list` by hand on a 3-node list, drawing the pointers at each step.
- Predict what happens if you call `print_list(head)` *after* calling `reverse_list(head)` without saving its return value — then run it and confirm your prediction.
- Write a function `get_nth(head, n)` that returns the value of the n-th node (0-indexed), returning `None` if the list is shorter than `n + 1`.

## ✅ You're ready when you can…

- [ ] Define a `ListNode` class and build a small linked list by hand.
- [ ] Walk a linked list with a `while current:` loop.
- [ ] Explain why a dummy node simplifies edge cases at the head of a list.
- [ ] Reverse a linked list's pointers in place, saving `next` before overwriting it.
- [ ] Explain why the original `head` variable no longer points to the start of the list after a reversal, and why you must always capture a rewiring function's return value.

When those feel natural, move on to [`02-pattern.md`](02-pattern.md).

---

<!-- nav:bottom -->
**◀ Previous:** [Binary Search — Practice Solutions](../05-binary-search/05-practice-solutions.md) · **Next ▶:** [Linked List — Pattern](02-pattern.md)
