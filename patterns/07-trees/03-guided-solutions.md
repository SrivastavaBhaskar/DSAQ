[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Trees — Pattern](02-pattern.md) · **Next ▶:** [Trees — Practice](04-practice.md)

## 7. Trees

Each entry below ends with a short **Sketch** — enough code to see the shape of the idea, not a full annotated walkthrough (that's what `05-practice-solutions.md` is for).

---

### Invert Binary Tree (LC 226)

- **Why this problem matters:** it's the simplest possible DFS-with-combine problem — swap two children, recurse, done — and a famous "can you even do the basics" interview screen.
- **Which new idea it introduces:** mutating the tree structure itself during a recursive traversal, rather than just computing and returning a value.
- **What to focus on while reading the solution:** the swap can happen before or after the recursive calls — convince yourself both orders produce a fully inverted tree.
- **Key takeaway:** "trust the recursion" applies to structural mutation too: assume the recursive calls correctly invert each subtree, and just handle stitching the current node's children together.
- **Common mistakes:** swapping `root.left` and `root.right` using a temporary variable incorrectly (e.g. overwriting `root.left` before saving it), which is the same lesson as saving `next_node` before overwriting `.next` in linked lists.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def invert_tree(root: TreeNode) -> TreeNode:
    if root is None:
        return None
    root.left, root.right = invert_tree(root.right), invert_tree(root.left)
    return root
```

---

### Maximum Depth of Binary Tree (LC 104)

- **Why this problem matters:** it's the cleanest example of "combine children's results with a simple formula" — depth is `1 + max(left depth, right depth)`.
- **Which new idea it introduces:** using `max()` to combine two recursive results, rather than summing them (as in a node-count problem).
- **What to focus on while reading the solution:** notice how little code this takes once you trust the recursion — the entire solution is the base case plus one line combining two recursive calls.
- **Key takeaway:** many tree problems are "count nodes" with the combining operation swapped out (`+` for count, `max` for depth, `and`/`or` for boolean checks).
- **Common mistakes:** returning `0` instead of `1` for a single-node tree's depth (forgetting to count the current node itself, only the "+1" contribution from below).
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def max_depth(root: TreeNode) -> int:
    if root is None:
        return 0
    return 1 + max(max_depth(root.left), max_depth(root.right))
```

---

### Same Tree (LC 100)

- **Why this problem matters:** it introduces comparing *two* trees in the same recursive pass, rather than computing a property of one tree.
- **Which new idea it introduces:** a recursive function that takes two node arguments instead of one, recursing on `(p.left, q.left)` and `(p.right, q.right)` in parallel.
- **What to focus on while reading the solution:** there are three base cases to get right: both `None` (equal), exactly one `None` (unequal), and both non-null but different values (unequal) — missing any one of these introduces a bug.
- **Key takeaway:** structural tree comparisons generalize the single-tree recursive template to two (or more) trees walked in lockstep.
- **Common mistakes:** checking `p.val == q.val` before checking that both `p` and `q` are non-null, which crashes with an `AttributeError` on `None`.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def is_same_tree(p: TreeNode, q: TreeNode) -> bool:
    if p is None and q is None:
        return True
    if p is None or q is None or p.val != q.val:
        return False
    return is_same_tree(p.left, q.left) and is_same_tree(p.right, q.right)
```

---

### Binary Tree Level Order Traversal (LC 102)

- **Why this problem matters:** it's the canonical BFS problem, and the template every "level-based" tree question builds on.
- **Which new idea it introduces:** snapshotting the queue's length at the start of each iteration of the outer loop to correctly separate levels.
- **What to focus on while reading the solution:** trace through a 3-level tree by hand, writing down the queue's contents before and after each level is processed, to see exactly why the length-snapshot trick works.
- **Key takeaway:** BFS with level separation is a small, memorizable addition to plain BFS — the snapshot line is the entire difference.
- **Common mistakes:** appending nodes to the current level's list *during* the inner loop but reading `len(queue)` *inside* the same loop (instead of before it starts), which mixes levels together incorrectly.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
from collections import deque

def level_order(root: TreeNode) -> list[list[int]]:
    if not root:
        return []
    result, queue = [], deque([root])
    while queue:
        level = []
        for _ in range(len(queue)):
            node = queue.popleft()
            level.append(node.val)
            if node.left: queue.append(node.left)
            if node.right: queue.append(node.right)
        result.append(level)
    return result
```

---

### Validate Binary Search Tree (LC 98)

- **Why this problem matters:** it's the foundational BST problem, and the one place where a naive "just compare to immediate children" instinct provably fails.
- **Which new idea it introduces:** threading a valid `(low, high)` range down through the recursion, tightening it as you go left or right, instead of only comparing a node to its direct children.
- **What to focus on while reading the solution:** construct (on paper) a tree that looks locally valid at every node-to-child comparison but is globally invalid, to see exactly why the range-threading approach is necessary.
- **Key takeaway:** some tree invariants are *global*, not local — verifying "root beats its children" everywhere isn't the same as verifying the whole-tree property, and the fix is to pass constraints downward through the recursion.
- **Common mistakes:** using `<=`/`>=` instead of strict `<`/`>` when a BST forbids duplicate values (or vice versa, if the problem explicitly allows equal values — always check the problem's exact rule).
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def is_valid_bst(root: TreeNode, low=float("-inf"), high=float("inf")) -> bool:
    if root is None:
        return True
    if not (low < root.val < high):
        return False
    return is_valid_bst(root.left, low, root.val) and is_valid_bst(root.right, root.val, high)
```

---

### Diameter of Binary Tree (LC 543)

- **Why this problem matters:** it's the classic example of a tree problem that needs *two* different things out of the same recursion — a value to return to the parent (height) and a value to track globally (the best diameter seen anywhere) — which trips up a lot of people expecting one recursive call to serve one purpose.
- **Which new idea it introduces:** computing the diameter *through* each node as `left height + right height` during a height-computing post-order DFS, and updating a running "best diameter so far" as a side effect, while the function's actual *return value* remains just the height (needed by the parent call).
- **What to focus on while reading the solution:** notice the distinction between what a call **returns** (height, needed structurally by the caller) and what it **updates** (the running max diameter, needed only for the final answer) — conflating these two roles is the most common way to get this problem wrong.
- **Key takeaway:** some tree problems need a helper function that returns one thing to its caller while separately updating shared state (a nonlocal variable, or an instance attribute) — this two-role pattern is worth recognizing on sight.
- **Common mistakes:** trying to return the diameter itself from the recursive calls (instead of height), which loses the information a parent node needs to compute its own height correctly.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def diameter_of_binary_tree(root: TreeNode) -> int:
    best = 0

    def height(node: TreeNode) -> int:
        nonlocal best
        if node is None:
            return 0
        left_h = height(node.left)
        right_h = height(node.right)
        best = max(best, left_h + right_h)   # diameter through this node
        return 1 + max(left_h, right_h)       # height, returned to the caller

    height(root)
    return best
```

---

### Lowest Common Ancestor of a Binary Search Tree (LC 235)

- **Why this problem matters:** it's the direct application of `02-pattern.md` §7.4's BST-specific LCA algorithm, and shows how exploiting BST ordering turns an `O(n)` general-tree algorithm into an `O(h)` one.
- **Which new idea it introduces:** using value comparisons (not identity checks or subtree searches) to decide which direction to recurse — since a BST's ordering guarantees which subtree *must* contain each target, there's no need to search both sides as the general binary-tree LCA algorithm does.
- **What to focus on while reading the solution:** compare this directly against the general binary-tree LCA algorithm from `02-pattern.md` §7.4 — notice this version never needs to check "did both sides return non-null," because the BST ordering already tells you exactly which single side to go down.
- **Key takeaway:** always check whether a tree problem's "general" solution can be simplified using a BST-specific property before defaulting to the general-purpose algorithm.
- **Common mistakes:** using the general binary-tree LCA algorithm (searching both subtrees) here — it still produces the correct answer, but does unnecessary work, missing the `O(h)` speedup the BST's ordering specifically enables.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def lowest_common_ancestor(root: TreeNode, p: TreeNode, q: TreeNode) -> TreeNode:
    current = root
    while current:
        if p.val < current.val and q.val < current.val:
            current = current.left
        elif p.val > current.val and q.val > current.val:
            current = current.right
        else:
            return current   # this is where p and q diverge
```

---

<!-- nav:bottom -->
**◀ Previous:** [Trees — Pattern](02-pattern.md) · **Next ▶:** [Trees — Practice](04-practice.md)
