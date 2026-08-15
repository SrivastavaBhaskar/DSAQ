[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Linked List — Basics](01-basics.md) · **Next ▶:** [Linked List — Guided Solutions](03-guided-solutions.md)

## 6. Linked List

Linked list problems are almost entirely about pointer bookkeeping: knowing which reference to save before you overwrite another, and using structural tricks (dummy nodes, two pointers at different speeds) to avoid special-casing the head or tail.

---

### 6.1 Fast & Slow Pointers

**Recognition clues**
- The problem mentions cycles ("does this list loop back on itself?").
- You need the middle node of a list without knowing its length in advance.
- You need the k-th node from the end without a two-pass length count.

**Intuition**
A pointer moving twice as fast as another will, if the list has a cycle, eventually lap it and land on the same node — this is the only way two pointers can "meet" on a structure with no indices to compare directly. On an acyclic list, the fast pointer reaching the end exactly when the slow pointer has covered half the distance is what locates the middle.

**Generic algorithm**
1. Set `slow = head`, `fast = head`.
2. Loop while `fast` and `fast.next` are both non-null: `slow = slow.next` (one step), `fast = fast.next.next` (two steps).
3. For cycle detection: if `slow` and `fast` ever become the same node, a cycle exists.
4. For finding the middle: when the loop ends (fast reaches the end), `slow` is at the middle.

**Python template**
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

**Worked example**
Trace `has_cycle` on the acyclic list `1 -> 2 -> 3 -> 4 -> None` first, to see the "reach the end" termination:

| step | `slow` | `fast` | `fast.next` exists? |
|---|---|---|---|
| start | 1 | 1 | yes |
| 1 | 2 | 3 | yes |
| 2 | 3 | `None` (fast moved past 4) | loop condition fails, exit |

No cycle, returns `False`. Now trace a list where node `4` points back to node `2` (a cycle):

| step | `slow` | `fast` |
|---|---|---|
| start | 1 | 1 |
| 1 | 2 | 3 |
| 2 | 3 | 2 (fast wrapped via the cycle: 3 → 4 → 2) |
| 3 | 4 | 4 → **`slow is fast`**, return `True` |

`fast` gains exactly one extra node of progress on `slow` per step, so once both are inside the cycle, the gap between them shrinks by one every iteration — they're guaranteed to land on the same node within at most one full trip around the cycle.

**Time complexity** `O(n)`.
**Space complexity** `O(1)`.

**Common mistakes**
- Checking `fast.next.next` without first confirming `fast.next` exists — this crashes on odd-vs-even length lists.
- Using `==` instead of `is` to compare nodes in languages/situations where value equality and identity equality differ (in Python, prefer `is` for node identity, since `ListNode.__eq__` isn't overridden by default anyway, but being explicit avoids confusion).

**Variations**
- After detecting a cycle, finding its *starting node* requires resetting one pointer to `head` and advancing both at the same (single) speed until they meet again — a classic follow-up (Floyd's algorithm).
- Finding the middle is often a setup step for another operation (like splitting a list in half before reversing one half — see Reorder List).

**Related patterns**
- [6.2 In-Place Reversal](#62-in-place-reversal)
- [6.4 Recursive Reversal & Merging](#64-recursive-reversal--merging)
- `02-two-pointers` §2.2 Fast / Slow (Same Direction), the array version of this exact idea.

---

### 6.2 In-Place Reversal

**Recognition clues**
- The problem asks you to reverse an entire list, or a sub-range of it, without allocating a new list.
- You need to reorder nodes by rewiring pointers rather than copying values.

**Intuition**
Reversing a linked list is a rolling hand-off: at each node, you flip its `.next` pointer to point backward instead of forward, but you must capture the "forward" reference *before* overwriting it, or you lose your way through the rest of the list.

**Generic algorithm**
1. Set `prev = None`, `current = head`.
2. While `current` is not null: save `next_node = current.next`.
3. Rewire: `current.next = prev`.
4. Advance: `prev = current`, `current = next_node`.
5. When the loop ends, `prev` is the new head (or, for a sub-range reversal, the new start of that reversed section, which must then be reconnected to the surrounding list).

**Python template**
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

**Worked example**
See the full step-by-step trace of `reverse_list` on `1 -> 2 -> 3 -> None` in `01-basics.md` — it's worth re-reading here with one addition: notice that after the *first* iteration, node `1`'s `.next` already correctly points to `None` (its final, correct state) even though the loop has two more iterations to go. This is the general shape of in-place reversal: each node reaches its **final** correct wiring the moment it's processed, and is never touched again.

**Time complexity** `O(n)`.
**Space complexity** `O(1)` iterative (`O(n)` if implemented recursively, for the call stack).

**Common mistakes**
- Overwriting `current.next` before saving it, which permanently disconnects the rest of the list.
- For sub-range reversal, forgetting to reconnect the reversed section's new tail (the *original* first node of that section) to whatever comes after it.

**Variations**
- Reversing only a sub-range `[left, right]`, which requires tracking the nodes just before and after the range to stitch things back together.
- Reversing in groups of `k` (a repeated application of sub-range reversal).

**Related patterns**
- [6.1 Fast & Slow Pointers](#61-fast--slow-pointers)
- [6.3 Dummy Node](#63-dummy-node)
- [6.4 Recursive Reversal & Merging](#64-recursive-reversal--merging), an alternative way to express this same operation

---

### 6.3 Dummy Node

**Recognition clues**
- The operation might change what the *head* of the list is (removing the first node, merging two lists, inserting before the current head).
- Without a dummy node, you'd need an `if head is None` or "is this the first node?" special case.

**Intuition**
A dummy node is a throwaway placeholder that always precedes the real list. Because it's guaranteed to exist no matter what happens to the "real" nodes, every operation — including ones that change the head — can be written uniformly as "attach after some node's `.next`," with no special case for the first element.

**Generic algorithm**
1. Create `dummy = ListNode()` and set `dummy.next = head` (or leave it unset if building a new list from scratch).
2. Use a `tail`/`current` pointer starting at `dummy` to build or modify the list, always attaching new/kept nodes via `.next`.
3. At the end, return `dummy.next` — this is the real head, whatever it turned out to be.

**Python template**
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

**Worked example**
Trace `merge_two_lists` on `l1 = 1 -> 3 -> 5` and `l2 = 2 -> 4`:

| comparison | attach | `tail` moves to | remaining `l1` | remaining `l2` |
|---|---|---|---|---|
| `1 <= 2` | attach `1` | `1` | `3 -> 5` | `2 -> 4` |
| `3 <= 2`? no | attach `2` | `2` | `3 -> 5` | `4` |
| `3 <= 4` | attach `3` | `3` | `5` | `4` |
| `5 <= 4`? no | attach `4` | `4` | `5` | `None` |
| `l2` exhausted | `tail.next = l1` (attach `5` directly) | — | — | — |

Final list: `1 -> 2 -> 3 -> 4 -> 5`. The `dummy` node never appears in the output — it only existed so the very first attachment (`dummy.next = 1`) didn't need special-case code different from every later attachment.

**Time complexity** `O(n + m)` for operations merging two lists of length `n` and `m`; `O(n)` for single-list operations.
**Space complexity** `O(1)` extra (the dummy node itself is a constant amount of memory).

**Common mistakes**
- Returning `dummy` instead of `dummy.next` — the dummy itself is never part of the real answer.
- Forgetting to advance `tail` after attaching a node, which silently drops every subsequent node.

**Variations**
- Used for removing the k-th node from the end (a dummy avoids special-casing "what if we remove the actual head?").
- Used for merging or splitting multiple lists.

**Related patterns**
- [6.2 In-Place Reversal](#62-in-place-reversal)
- [6.4 Recursive Reversal & Merging](#64-recursive-reversal--merging)

---

### 6.4 Recursive Reversal & Merging

**Recognition clues**
- The operation (reverse, merge, delete) has a natural "do this to the rest of the list, then combine with the current node" description.
- You've already solved the problem iteratively and want a second, often more concise, way to express the identical logic.

**Intuition**
A linked list is a recursive structure by definition — a list is a node plus a smaller list (`node.next`). Just like `07-trees` recursion "trusts" that a recursive call correctly solves a smaller version of the problem, linked-list recursion trusts that calling the same function on `head.next` correctly reverses (or merges, or processes) *the rest* of the list — leaving only the current node's own wiring to handle.

**Generic algorithm (recursive reversal)**
1. Base case: an empty list or single node is already "reversed" — return it as-is.
2. Recursively reverse everything *after* the current node, trusting that call to return the new head of that reversed sub-list.
3. Fix up the current node's wiring: the node right after the current one (which is now the *tail* of the reversed sub-list) should point back to the current node.
4. Detach the current node's old forward pointer (set it to `None`) to avoid creating a cycle.
5. Return the new head produced by the recursive call (it doesn't change as you unwind).

**Python template**
```python
def reverse_list_recursive(head: ListNode) -> ListNode:
    if head is None or head.next is None:
        return head                              # base case: 0 or 1 node

    new_head = reverse_list_recursive(head.next)   # trust: reverses everything after head
    head.next.next = head                           # the node after head now points back to head
    head.next = None                                 # detach head's old forward pointer
    return new_head                                   # unchanged as the recursion unwinds
```

**Time complexity** `O(n)` — same as the iterative version, one call per node.
**Space complexity** `O(n)` for the recursion call stack — this is the real trade-off versus the iterative version's `O(1)` space.

**Common mistakes**
- Forgetting `head.next = None`, which leaves the *original* forward pointer intact and creates a two-directional link (effectively a cycle) instead of a clean reversal.
- Doing the "fix up" step (`head.next.next = head`) *before* the recursive call instead of after, which fixes up a node using stale information from before the rest of the list was reversed.
- Assuming recursion is always simpler — for very long lists, the `O(n)` call stack can hit Python's recursion limit, which the iterative version never risks.

**Variations**
- Recursive merging of two sorted lists follows the same shape: `merge(l1, l2)` returns "the smaller head, with its `.next` set to `merge(l1.next, l2)` or `merge(l1, l2.next)`" — trusting the recursive call to correctly merge everything after the chosen head.
- Recursive deletion/filtering (e.g. "remove all nodes with a given value") follows the same base-case-plus-trust-the-recursive-call shape.

**Related patterns**
- [6.2 In-Place Reversal](#62-in-place-reversal), the iterative sibling of this exact operation.
- `07-trees` §7.1 DFS, the same "trust the recursion" mental model applied to a two-child structure instead of a single-`next` structure.

---

<!-- nav:bottom -->
**◀ Previous:** [Linked List — Basics](01-basics.md) · **Next ▶:** [Linked List — Guided Solutions](03-guided-solutions.md)
