[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Linked List — Pattern](02-pattern.md) · **Next ▶:** [Linked List — Practice](04-practice.md)

## 6. Linked List

Each entry below ends with a short **Sketch** — enough code to see the shape of the idea, not a full annotated walkthrough (that's what `05-practice-solutions.md` is for).

---

### Reverse Linked List (LC 206)

- **Why this problem matters:** it's the foundational pointer-rewiring exercise — nearly every harder linked-list problem includes a reversal step somewhere inside it.
- **Which new idea it introduces:** the `prev` / `current` / `next_node` three-variable dance needed to reverse a pointer without losing the rest of the chain.
- **What to focus on while reading the solution:** the exact order of the three lines inside the loop matters — save `next_node` first, then rewire, then advance both `prev` and `current`.
- **Key takeaway:** this exact three-variable pattern is the building block for sub-range reversal, group reversal, and palindrome-checking on linked lists.
- **Common mistakes:** rewiring `current.next` before saving `next_node`, which loses the reference to the rest of the list irretrievably.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def reverse_list(head: ListNode) -> ListNode:
    prev = None
    current = head
    while current:
        next_node = current.next
        current.next = prev
        prev = current
        current = next_node
    return prev
```

---

### Merge Two Sorted Lists (LC 21)

- **Why this problem matters:** it's the cleanest introduction to the dummy-node trick, and a building block for merge-sort-style problems.
- **Which new idea it introduces:** building an entirely new list structure (by relinking existing nodes, not copying values) using a `dummy`/`tail` pair.
- **What to focus on while reading the solution:** notice that no new `ListNode` objects are created for the merged result — existing nodes from both lists are simply re-linked, which is more space-efficient than copying values into new nodes.
- **Key takeaway:** a dummy node turns "build a list, including handling what the new head will be" into a uniform loop with no special first-node case.
- **Common mistakes:** forgetting the final `tail.next = l1 if l1 else l2` step, which drops whichever list still has leftover nodes once the other is exhausted.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def merge_two_lists(l1: ListNode, l2: ListNode) -> ListNode:
    dummy = ListNode()
    tail = dummy
    while l1 and l2:
        if l1.val <= l2.val:
            tail.next, l1 = l1, l1.next
        else:
            tail.next, l2 = l2, l2.next
        tail = tail.next
    tail.next = l1 if l1 else l2
    return dummy.next
```

---

### Linked List Cycle (LC 141)

- **Why this problem matters:** it's the direct application of fast/slow pointers to detect a structural property (a cycle) that has no analog in plain arrays.
- **Which new idea it introduces:** using node *identity* (not value) to detect that two pointers have converged — this only works because a cycle guarantees the fast pointer eventually laps the slow one.
- **What to focus on while reading the solution:** convince yourself why the fast pointer can't "jump over" the slow pointer without landing on it exactly once — this is a relative-speed argument (fast gains exactly one node on slow per iteration once both are inside the cycle).
- **Key takeaway:** fast/slow pointers are the standard `O(1)`-space way to detect a cycle, avoiding a `set` of visited nodes which would cost `O(n)` space.
- **Common mistakes:** using a `set` of visited nodes as the first instinct (it works, and is fine to know as a valid `O(n)`-space alternative) without realizing the `O(1)`-space fast/slow approach exists.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def has_cycle(head: ListNode) -> bool:
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow is fast:
            return True
    return False
```

---

### Remove Nth Node From End of List (LC 19)

- **Why this problem matters:** it combines the dummy-node trick with a fixed-gap two-pointer technique, letting you find "n from the end" in a single pass.
- **Which new idea it introduces:** advancing one pointer `n` steps ahead of the other first, then moving both together — the gap between them guarantees that when the lead pointer reaches the end, the trailing pointer is exactly at the node to remove (or just before it).
- **What to focus on while reading the solution:** the dummy node is essential here specifically because the node to remove might be the actual head (e.g. removing the 1st node from the end of a 1-node list) — without a dummy, that case needs special handling.
- **Key takeaway:** "k-th from the end" problems are solved with a fixed head start between two pointers, not with a length count followed by a second pass (though that two-pass approach is also valid and worth knowing).
- **Common mistakes:** advancing the lead pointer `n` steps instead of `n + 1` when using a dummy node — the exact offset depends on whether you want the trailing pointer to land *on* the target node or just *before* it (for removal, you want "just before").
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def remove_nth_from_end(head: ListNode, n: int) -> ListNode:
    dummy = ListNode(0, head)
    slow = fast = dummy
    for _ in range(n + 1):
        fast = fast.next
    while fast:
        slow = slow.next
        fast = fast.next
    slow.next = slow.next.next
    return dummy.next
```

---

### Reorder List (LC 143)

- **Why this problem matters:** it's the capstone problem for this topic, combining all three sub-patterns — find the middle (fast/slow), reverse the second half (in-place reversal), and merge two lists together (dummy-node-style interleaving).
- **Which new idea it introduces:** composing multiple linked-list sub-patterns into a single solution, in a specific order, where each step's output is the next step's input.
- **What to focus on while reading the solution:** trace through the three phases separately on a small example (find middle, reverse second half, interleave) before trying to understand them as one continuous algorithm.
- **Key takeaway:** the hardest linked-list problems are rarely a new trick — they're a composition of the three sub-patterns you already know, applied in sequence.
- **Common mistakes:** forgetting to cut the list into two independent halves (setting the first half's tail's `.next` to `None`) before reversing the second half, which can otherwise create a cycle or lose nodes.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def reorder_list(head: ListNode) -> None:
    slow, fast = head, head
    while fast and fast.next:
        slow, fast = slow.next, fast.next.next

    prev, current = None, slow.next
    slow.next = None
    while current:
        current.next, prev, current = prev, current, current.next
    second = prev

    first = head
    while second:
        first.next, first = second, first.next
        second.next, second = first, second.next
```

---

### Palindrome Linked List (LC 234)

- **Why this problem matters:** it's a second composition problem after Reorder List, chaining exactly two sub-patterns (find the middle, reverse the second half) instead of three — a good intermediate step before tackling Reorder List's full three-phase composition.
- **Which new idea it introduces:** using the reversed second half purely as a *comparison* tool, rather than permanently restructuring the list — once the comparison is done, the two list-halves can simply be discarded (or, in a careful implementation, un-reversed to restore the original list).
- **What to focus on while reading the solution:** notice the fast/slow middle-finding step needs a small adjustment depending on whether the list length is even or odd — trace both cases by hand to see where the "middle" pointer ends up in each.
- **Key takeaway:** not every fast/slow + reversal combination needs a final merge step (§6.3-style) — sometimes the reversed half's only job is to be walked in parallel with the first half for a comparison, then thrown away.
- **Common mistakes:** forgetting to cut the first half's tail before reversing the second half (the same trap as Reorder List); off-by-one errors in the even/odd-length middle-finding step, which can compare one element too many or too few.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def is_palindrome(head: ListNode) -> bool:
    slow, fast = head, head
    while fast and fast.next:
        slow, fast = slow.next, fast.next.next

    prev = None
    while slow:
        slow.next, prev, slow = prev, slow, slow.next

    left, right = head, prev
    while right:
        if left.val != right.val:
            return False
        left, right = left.next, right.next
    return True
```

---

### Swap Nodes in Pairs (LC 24)

- **Why this problem matters:** it's a compact exercise in the dummy-node pattern applied to *local* rewiring (swap adjacent pairs) rather than a full-list operation like reversal or merging.
- **Which new idea it introduces:** maintaining a "previous pair's tail" pointer that gets reattached after each swap, so consecutive pair-swaps correctly chain together into one continuous list rather than producing several disconnected two-node fragments.
- **What to focus on while reading the solution:** draw out the four pointers involved in a single swap (the node before the pair, the pair's first node, the pair's second node, and the node after the pair) and confirm each one ends up wired correctly before moving to the next pair.
- **Key takeaway:** dummy nodes aren't only for problems that change the *global* head — they're equally useful for keeping a uniform "attach after the previous thing" pattern during any repeated local rewiring.
- **Common mistakes:** losing the reference to the rest of the list (the node after the current pair) by overwriting a `.next` pointer before saving it — the same "save before overwrite" discipline from Reverse Linked List applies here, just to more pointers at once.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def swap_pairs(head: ListNode) -> ListNode:
    dummy = ListNode(0, head)
    prev_pair = dummy

    while prev_pair.next and prev_pair.next.next:
        first = prev_pair.next
        second = first.next

        first.next = second.next
        second.next = first
        prev_pair.next = second

        prev_pair = first

    return dummy.next
```

---

<!-- nav:bottom -->
**◀ Previous:** [Linked List — Pattern](02-pattern.md) · **Next ▶:** [Linked List — Practice](04-practice.md)
