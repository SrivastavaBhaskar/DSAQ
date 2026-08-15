[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Linked List — Practice](04-practice.md) · **Next ▶:** [Trees — Basics](../07-trees/01-basics.md)

## 6. Linked List

---

### Reorder List (LC 143) — Medium

- **Pattern identification:** Fast & Slow Pointers (§6.1) + In-Place Reversal (§6.2) + Dummy Node-style merging (§6.3), composed.
- **Recognition clues:** "interleave the first and second half, with the second half reversed" is a three-phase composition of every sub-pattern in this topic.
- **Step-by-step reasoning:** find the middle with fast/slow pointers, split the list into two halves, reverse the second half in place, then merge the two halves by alternating nodes from each.
- **Complexity:** Time `O(n)`, Space `O(1)`.
- python:
```python
def reorder_list(head: ListNode) -> None:
    # 1. find the middle
    slow, fast = head, head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

    # 2. reverse the second half
    prev, current = None, slow.next
    slow.next = None                # cut the list into two halves
    while current:
        next_node = current.next
        current.next = prev
        prev = current
        current = next_node
    second = prev

    # 3. merge the two halves, alternating
    first = head
    while second:
        first_next, second_next = first.next, second.next
        first.next = second
        second.next = first_next
        first, second = first_next, second_next
```
- Common mistakes: forgetting to cut `slow.next = None`, which leaves the first half still pointing into the second half and creates an incorrect (or cyclic) structure; mismatched loop lengths when merging, since the first half can be one node longer than the second.
- Alternative approaches: dumping all nodes into a Python list first lets you index directly with two pointers, trading `O(n)` extra space for simpler code.

---

### Remove Nth Node From End of List (LC 19) — Medium

- **Pattern identification:** Dummy Node (§6.3) + fixed-gap two pointers.
- **Recognition clues:** "n-th from the end, one pass" signals a fixed head-start gap between two pointers.
- **Step-by-step reasoning:** attach a dummy before the head. Advance a `fast` pointer `n + 1` steps ahead of `slow` (both starting at `dummy`). Then move both forward together until `fast` reaches the end — `slow` now sits exactly one node before the target, ready to unlink it.
- **Complexity:** Time `O(n)`, Space `O(1)`.
- python:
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
- Common mistakes: advancing `fast` only `n` steps instead of `n + 1`, which leaves `slow` pointing *at* the target node instead of just before it, making removal impossible without extra bookkeeping.
- Alternative approaches: a two-pass solution (count the length first, then walk to the `(length - n)`-th node) is simpler to reason about but requires traversing the list twice.

---

### Add Two Numbers (LC 2) — Medium

- **Pattern identification:** Dummy Node (§6.3), digit-by-digit simulation.
- **Recognition clues:** "numbers represented as linked lists, least significant digit first" plus "add them" is a manual long-addition simulation with carry.
- **Step-by-step reasoning:** walk both lists simultaneously (dummy node builds the result), summing corresponding digits plus any carry from the previous position, emitting one digit per node and carrying the rest forward. Continue until both lists and the carry are exhausted.
- **Complexity:** Time `O(max(n, m))`, Space `O(max(n, m))` for the output list.
- python:
```python
def add_two_numbers(l1: ListNode, l2: ListNode) -> ListNode:
    dummy = ListNode()
    tail = dummy
    carry = 0

    while l1 or l2 or carry:
        val1 = l1.val if l1 else 0
        val2 = l2.val if l2 else 0
        total = val1 + val2 + carry
        carry, digit = divmod(total, 10)

        tail.next = ListNode(digit)
        tail = tail.next

        l1 = l1.next if l1 else None
        l2 = l2.next if l2 else None

    return dummy.next
```
- Common mistakes: stopping the loop when both `l1` and `l2` are exhausted without checking `carry`, which drops a final carried-over digit (e.g. `5 + 5 = 10` needs an extra node).
- Alternative approaches: converting both lists to integers, adding, and converting back works but defeats the point of practicing linked-list mechanics, and can be impractical for very large numbers in languages with fixed-width integers.

---

### Copy List with Random Pointer (LC 138) — Medium

- **Pattern identification:** Hash Map Lookups (see `01-arrays-and-hashing` §1.1) applied to node identity, combined with Dummy Node-style list building (§6.3).
- **Recognition clues:** "deep copy with an extra pointer that can point anywhere in the list, including forward" means you can't build the copy in one pass unless you can resolve forward references — a hash map from original node → copy node solves that.
- **Step-by-step reasoning:** first pass: create a copy of every node (values only), storing `original → copy` in a hash map. Second pass: for every original node, set the copy's `.next` and `.random` by looking up the corresponding copies in the map — this works even for `.random` pointers that point to nodes not yet "reached" in list order, since the map already has every node from pass one.
- **Complexity:** Time `O(n)`, Space `O(n)` for the hash map.
- python:
```python
def copy_random_list(head: ListNode) -> ListNode:
    if not head:
        return None

    old_to_new = {}

    current = head
    while current:
        old_to_new[current] = ListNode(current.val)
        current = current.next

    current = head
    while current:
        copy = old_to_new[current]
        copy.next = old_to_new.get(current.next)
        copy.random = old_to_new.get(current.random)
        current = current.next

    return old_to_new[head]
```
- Common mistakes: trying to build `.next` and `.random` in a single pass, which fails whenever `.random` points to a node that hasn't been copied yet.
- Alternative approaches: an `O(1)`-extra-space technique interleaves copy nodes directly into the original list (`orig1 -> copy1 -> orig2 -> copy2 -> ...`), uses that interleaving to set `.random` pointers without a hash map, then un-interleaves — cleverer, but considerably more delicate to implement correctly.

---

### LRU Cache (LC 146) — Medium

- **Pattern identification:** Dummy Node (§6.3) doubly-linked list + Hash Map Lookups (`01-arrays-and-hashing` §1.1), combined for O(1) operations.
- **Recognition clues:** "O(1) get and put" with an eviction policy based on recency is the signature setup for a hash map (for O(1) lookup) backed by a doubly-linked list (for O(1) reordering/removal).
- **Step-by-step reasoning:** keep a hash map from key → node for O(1) lookup, and a doubly-linked list ordered by recency (most-recently-used near one dummy sentinel, least-recently-used near the other). Every `get`/`put` moves the touched node to the most-recently-used end; when capacity is exceeded, evict the node at the least-recently-used end. Two dummy sentinels (head and tail) remove all edge cases around the list being empty or having one node.
- **Complexity:** Time `O(1)` for both `get` and `put`, Space `O(capacity)`.
- python:
```python
class Node:
    def __init__(self, key=0, val=0):
        self.key, self.val = key, val
        self.prev = self.next = None

class LRUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache: dict[int, Node] = {}
        self.left = Node()          # least-recently-used side (dummy)
        self.right = Node()         # most-recently-used side (dummy)
        self.left.next = self.right
        self.right.prev = self.left

    def _remove(self, node: Node) -> None:
        node.prev.next, node.next.prev = node.next, node.prev

    def _insert(self, node: Node) -> None:
        prev, nxt = self.right.prev, self.right
        prev.next = nxt.prev = node
        node.prev, node.next = prev, nxt

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1
        node = self.cache[key]
        self._remove(node)
        self._insert(node)          # mark as most recently used
        return node.val

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            self._remove(self.cache[key])
        node = Node(key, value)
        self.cache[key] = node
        self._insert(node)
        if len(self.cache) > self.capacity:
            lru = self.left.next
            self._remove(lru)
            del self.cache[lru.key]
```
- Common mistakes: using a singly-linked list, which makes O(1) removal of an arbitrary node impossible (you'd need to walk to find its predecessor); forgetting to delete the evicted key from the hash map, causing a stale reference.
- Alternative approaches: Python's `collections.OrderedDict` implements the same idea with `move_to_end()` and `popitem(last=False)`, giving O(1) operations with far less hand-written code — worth knowing as a practical shortcut, though implementing it from scratch is the point of the exercise.

---

### Middle of the Linked List (LC 876) — Easy

- **Pattern identification:** Fast & Slow Pointers (§6.1).
- **Recognition clues:** "return the middle node" without knowing the length in advance is the direct textbook fast/slow use case.
- **Step-by-step reasoning:** advance `slow` one step and `fast` two steps at a time. When `fast` reaches the end (or has no next node to jump to), `slow` has covered exactly half the distance, landing on the middle — and for even-length lists, this naturally lands on the *second* of the two middle nodes, matching the problem's expected convention.
- **Complexity:** Time `O(n)`, Space `O(1)`.
- python:
```python
def middle_node(head: ListNode) -> ListNode:
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    return slow
```
- Common mistakes: computing the list's length first with one pass, then walking to `length // 2` with a second pass — this works but takes two passes where fast/slow needs only one.
- Alternative approaches: converting the list to a Python list first and indexing directly into the middle is simple but uses `O(n)` extra space, which the fast/slow approach avoids entirely.

---

### Intersection of Two Linked Lists (LC 160) — Easy

- **Pattern identification:** Two Pointers Across Two Sequences (`02-two-pointers` §"Two pointers across two different sequences" in `01-basics.md`), adapted to linked structures.
- **Recognition clues:** "find the node where two lists intersect" with an `O(1)`-extra-space expectation rules out a hash set of visited nodes, pointing toward a clever two-pointer walk instead.
- **Step-by-step reasoning:** walk both lists with two pointers, starting at each list's head. When a pointer reaches the end of its list, redirect it to the *other* list's head instead of stopping. Because both pointers then travel `len(A) + len(B)` total nodes before potentially meeting, any difference in the two lists' lengths is automatically cancelled out — if the lists intersect, both pointers arrive at the intersection node at exactly the same step; if they don't intersect, both pointers reach `None` at exactly the same step.
- **Complexity:** Time `O(n + m)`, Space `O(1)`.
- python:
```python
def get_intersection_node(headA: ListNode, headB: ListNode) -> ListNode:
    a, b = headA, headB
    while a is not b:
        a = a.next if a else headB
        b = b.next if b else headA
    return a   # either the intersection node, or None if they never meet
```
- Common mistakes: comparing node *values* instead of node *identity* — two different nodes could coincidentally hold the same value, but the problem asks for the actual shared node (checked with `is`, not `==`); forgetting to redirect a pointer to the *other* list's head (not its own) once it reaches the end.
- Alternative approaches: computing both lengths first, advancing the longer list's pointer by the length difference, then walking both in lockstep until they match — functionally equivalent to the redirect trick above, just expressed as two explicit passes instead of one elegant unified loop.

---

### Odd Even Linked List (LC 328) — Medium

- **Pattern identification:** In-Place Reversal-adjacent pointer rewiring (§6.2), building two interleaved sub-lists in a single pass.
- **Recognition clues:** "group odd-indexed nodes, then even-indexed nodes, in place" is a rewiring problem that separates one list into two by parity, then reattaches them — no dummy node needed here since the original head remains the new head.
- **Step-by-step reasoning:** maintain two chains simultaneously as you walk the list once — `odd` collects nodes at positions 1, 3, 5, ... and `even` collects nodes at positions 2, 4, 6, .... Save the original even chain's head before the loop, so it can be reattached to the end of the odd chain once both chains are fully built.
- **Complexity:** Time `O(n)`, Space `O(1)`.
- python:
```python
def odd_even_list(head: ListNode) -> ListNode:
    if not head:
        return head

    odd = head
    even = head.next
    even_head = even

    while even and even.next:
        odd.next = even.next
        odd = odd.next
        even.next = odd.next
        even = even.next

    odd.next = even_head
    return head
```
- Common mistakes: forgetting to save `even_head` before the loop starts, which loses the ability to reattach the even chain once the odd chain has been fully rebuilt; getting the loop's stopping condition wrong (`even and even.next`, not just `even`), which can cause the odd chain to reference a node one step too far.
- Alternative approaches: splitting into two separate lists using auxiliary dummy nodes for each parity is a more verbose but perhaps easier-to-trace alternative, functionally identical to the in-place version above.

---

### Rotate List (LC 61) — Medium

- **Pattern identification:** Dummy Node-adjacent circular rewiring (§6.3), combined with fixed-gap two pointers (as in Remove Nth Node From End of List).
- **Recognition clues:** "rotate right by k places" is naturally expressed as "connect the tail back to the head (forming a temporary cycle), then break the cycle at a new point k positions earlier from the end" — a structural rewiring problem, not a value-shuffling one.
- **Step-by-step reasoning:** find the list's length and its tail in one pass. Compute `k %= length` (rotating by the full length or a multiple of it is a no-op). Connect `tail.next = head` to temporarily close the list into a circle. Walk `length - k` steps from the head to find the new tail; the node right after it is the new head. Break the circle at that point.
- **Complexity:** Time `O(n)`, Space `O(1)`.
- python:
```python
def rotate_right(head: ListNode, k: int) -> ListNode:
    if not head or not head.next:
        return head

    length = 1
    tail = head
    while tail.next:
        tail = tail.next
        length += 1

    k %= length
    if k == 0:
        return head

    tail.next = head              # temporarily close into a circle
    steps_to_new_tail = length - k
    new_tail = head
    for _ in range(steps_to_new_tail - 1):
        new_tail = new_tail.next

    new_head = new_tail.next
    new_tail.next = None           # break the circle
    return new_head
```
- Common mistakes: forgetting `k %= length`, which either does unnecessary extra work or (worse) walks off the end of the list if `k` is larger than the length and no modulo is applied; off-by-one in `steps_to_new_tail`, which is `length - k`, not `length - k - 1` or `length - k + 1` — trace a small example by hand to confirm the exact count.
- Alternative approaches: converting to a Python list, using slicing to rotate, and rebuilding the linked list is far simpler to write correctly, at the cost of `O(n)` extra space instead of the `O(1)` the in-place circular approach achieves.

---

### Sort List (LC 148) — Medium

- **Pattern identification:** Fast & Slow Pointers (§6.1) for splitting + Dummy Node (§6.3) for merging, composed into merge sort.
- **Recognition clues:** "sort in `O(n log n)` time with constant extra space" on a linked list (not an array) is the signature request for merge sort, since merge sort's split-and-merge structure maps naturally onto linked-list pointer operations without needing random access.
- **Step-by-step reasoning:** recursively split the list in half using fast/slow pointers (finding the middle, then cutting the list there), sort each half recursively (base case: a list of 0 or 1 nodes is already sorted), and merge the two sorted halves back together using the same dummy-node merge technique as Merge Two Sorted Lists.
- **Complexity:** Time `O(n log n)`, Space `O(log n)` for the recursion stack (the merge itself is `O(1)` extra, reusing existing nodes).
- python:
```python
def sort_list(head: ListNode) -> ListNode:
    if not head or not head.next:
        return head

    # split: find the middle, cutting the list into two halves
    slow, fast, prev = head, head, None
    while fast and fast.next:
        prev = slow
        slow = slow.next
        fast = fast.next.next
    prev.next = None    # cut

    left = sort_list(head)
    right = sort_list(slow)

    # merge two sorted halves
    dummy = ListNode()
    tail = dummy
    while left and right:
        if left.val <= right.val:
            tail.next, left = left, left.next
        else:
            tail.next, right = right, right.next
        tail = tail.next
    tail.next = left if left else right

    return dummy.next
```
- Common mistakes: forgetting to cut the list at the middle (`prev.next = None`) before recursing, which would cause the two "halves" to still be connected, leading to infinite recursion or incorrect results; forgetting the base case for a single-node (or empty) list, which is what actually terminates the recursive splitting.
- Alternative approaches: converting to a Python list, using `sorted()`, and rebuilding the linked list is far simpler to write, but uses `O(n)` extra space, which the in-place merge sort avoids; bottom-up (iterative) merge sort achieves `O(1)` space instead of `O(log n)` by avoiding recursion entirely, at the cost of noticeably more intricate bookkeeping.

---

<!-- nav:bottom -->
**◀ Previous:** [Linked List — Practice](04-practice.md) · **Next ▶:** [Trees — Basics](../07-trees/01-basics.md)
