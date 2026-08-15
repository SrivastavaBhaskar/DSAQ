[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Trees — Practice](04-practice.md) · **Next ▶:** [Tries — Basics](../08-tries/01-basics.md)

## 7. Trees

---

### Binary Tree Right Side View (LC 199) — Medium

- **Pattern identification:** BFS (Level-Order) (§7.2), keeping only the last node per level.
- **Recognition clues:** "visible from the right side" is exactly "the last node encountered at each level," a direct level-order variant.
- **Step-by-step reasoning:** run standard level-order BFS; for each level, the last node dequeued (or the last one appended, depending on traversal order) is the one visible from the right. A DFS approach also works: visit right child before left, and record the first node seen at each new depth.
- **Complexity:** Time `O(n)`, Space `O(w)` for the queue (or `O(h)` for the DFS call stack).
- python:
```python
from collections import deque

def right_side_view(root: TreeNode) -> list[int]:
    if not root:
        return []

    result = []
    queue = deque([root])

    while queue:
        level_size = len(queue)
        for i in range(level_size):
            node = queue.popleft()
            if i == level_size - 1:      # last node in this level
                result.append(node.val)
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

    return result
```
- Common mistakes: appending the *first* node of each level instead of the last (that would be the left side view); forgetting the level-size snapshot, which is the same trap as in plain level-order traversal.
- Alternative approaches: DFS visiting right before left, recording `result.append(node.val)` only when `len(result) == depth` (i.e. this is the first node reached at this depth) — elegant, but slightly less intuitive than the BFS version for most learners.

---

### Count Good Nodes in Binary Tree (LC 1448) — Medium

- **Pattern identification:** DFS (Pre-Order) (§7.1), threading extra state (running max) down through the recursion.
- **Recognition clues:** "no ancestor has a greater value" depends on the path from root to the current node, which means the recursion needs to carry that path's maximum downward.
- **Step-by-step reasoning:** recurse with an extra parameter, `max_so_far`, representing the largest value seen on the path from the root to the current node's parent. A node is "good" if its value is `>= max_so_far`. Recurse into both children, passing `max(max_so_far, node.val)` down.
- **Complexity:** Time `O(n)`, Space `O(h)`.
- python:
```python
def good_nodes(root: TreeNode) -> int:
    def dfs(node: TreeNode, max_so_far: int) -> int:
        if node is None:
            return 0
        count = 1 if node.val >= max_so_far else 0
        new_max = max(max_so_far, node.val)
        return count + dfs(node.left, new_max) + dfs(node.right, new_max)

    return dfs(root, float("-inf"))
```
- Common mistakes: using a single global variable for `max_so_far` instead of threading it as a parameter — a global would incorrectly leak the max from one branch of the tree into a sibling branch.
- Alternative approaches: an iterative BFS/DFS with an explicit stack storing `(node, max_so_far)` pairs works identically, useful if recursion depth is a concern.

---

### Validate Binary Search Tree (LC 98) — Medium

- **Pattern identification:** BST Properties (§7.3), range-threading validation.
- **Recognition clues:** BST validity is a global property, the exact scenario range-threading is designed for.
- **Step-by-step reasoning:** recurse with a valid `(low, high)` range, starting at `(-inf, +inf)`. Each node must fall strictly within its inherited range; recurse left with the range tightened to `(low, node.val)`, and right with `(node.val, high)`.
- **Complexity:** Time `O(n)`, Space `O(h)`.
- python:
```python
def is_valid_bst(root: TreeNode) -> bool:
    def valid(node: TreeNode, low: float, high: float) -> bool:
        if node is None:
            return True
        if not (low < node.val < high):
            return False
        return valid(node.left, low, node.val) and valid(node.right, node.val, high)

    return valid(root, float("-inf"), float("inf"))
```
- Common mistakes: only comparing each node to its immediate parent instead of threading the full range, which misses violations from grandparents or higher ancestors.
- Alternative approaches: an in-order traversal that checks the sequence of visited values is strictly increasing is equally valid and often considered more intuitive, since it directly uses the "in-order visits a BST in sorted order" fact.

---

### Kth Smallest Element in a BST (LC 230) — Medium

- **Pattern identification:** BST Properties (§7.3), in-order traversal for sorted order.
- **Recognition clues:** "k-th smallest in a BST" is a direct application of "in-order traversal visits a BST in sorted order."
- **Step-by-step reasoning:** perform an in-order traversal (left, node, right), maintaining a counter. The moment the counter reaches `k`, the current node is the answer — stop early rather than traversing the whole tree.
- **Complexity:** Time `O(h + k)` (worst case `O(n)`), Space `O(h)`.
- python:
```python
def kth_smallest(root: TreeNode, k: int) -> int:
    stack = []
    current = root

    while stack or current:
        while current:
            stack.append(current)
            current = current.left
        current = stack.pop()
        k -= 1
        if k == 0:
            return current.val
        current = current.right

    raise ValueError("k is larger than the number of nodes")
```
- Common mistakes: performing a full recursive in-order traversal into a list and then indexing `result[k - 1]`, which works but does unnecessary work past the k-th element; the iterative stack-based version above stops as soon as the answer is found.
- Alternative approaches: if `get`/`insert`/`delete` on the BST happen frequently, augmenting each node with a subtree-size count allows O(h) k-th-smallest queries without any traversal at all — a good follow-up to mention in an interview.

---

### Construct Binary Tree from Preorder and Inorder Traversal (LC 105) — Medium

- **Pattern identification:** DFS (Pre-Order) (§7.1), used to *build* a tree rather than compute a value from one.
- **Recognition clues:** "reconstruct from preorder and inorder" relies on preorder always giving the root first, and inorder splitting the remaining nodes into left/right subtrees around that root.
- **Step-by-step reasoning:** the first element of `preorder` is always the current subtree's root. Find that value's position in `inorder` — everything to its left in `inorder` belongs to the left subtree, everything to its right belongs to the right subtree. Recurse, slicing `preorder` and `inorder` accordingly (or, for efficiency, using index ranges plus a hash map from value to inorder index instead of slicing).
- **Complexity:** Time `O(n)` with a hash map for inorder index lookups (`O(n²)` if searching `inorder` linearly each time), Space `O(n)`.
- python:
```python
def build_tree(preorder: list[int], inorder: list[int]) -> TreeNode:
    inorder_index = {val: i for i, val in enumerate(inorder)}
    self_preorder_index = 0

    def build(left: int, right: int) -> TreeNode:
        nonlocal self_preorder_index
        if left > right:
            return None

        root_val = preorder[self_preorder_index]
        self_preorder_index += 1
        root = TreeNode(root_val)

        mid = inorder_index[root_val]
        root.left = build(left, mid - 1)
        root.right = build(mid + 1, right)
        return root

    return build(0, len(inorder) - 1)
```
- Common mistakes: re-slicing `preorder`/`inorder` arrays on every recursive call (works, but costs `O(n)` per slice, degrading overall complexity); linearly searching `inorder` for the root value instead of precomputing a hash map, which reintroduces an `O(n)` factor per node.
- Alternative approaches: the same idea works with postorder + inorder (build the tree right-to-left, taking the root from the *end* of postorder instead of the start of preorder).

---

### Symmetric Tree (LC 101) — Easy

- **Pattern identification:** DFS (§7.1), comparing two subtrees in lockstep — a mirrored variant of Same Tree (LC 100).
- **Recognition clues:** "mirror image of itself" means comparing the left subtree to the right subtree, but with left/right *swapped* in the comparison — a small twist on Same Tree's two-tree recursive template.
- **Step-by-step reasoning:** write a helper comparing two subtrees for mirror-equality: both `None` is symmetric; exactly one `None` or differing values is not; otherwise, recurse comparing the first tree's left against the second tree's right, and the first tree's right against the second tree's left. Call this helper on `(root.left, root.right)`.
- **Complexity:** Time `O(n)`, Space `O(h)`.
- python:
```python
def is_symmetric(root: TreeNode) -> bool:
    def is_mirror(t1: TreeNode, t2: TreeNode) -> bool:
        if t1 is None and t2 is None:
            return True
        if t1 is None or t2 is None or t1.val != t2.val:
            return False
        return is_mirror(t1.left, t2.right) and is_mirror(t1.right, t2.left)

    return is_mirror(root.left, root.right) if root else True
```
- Common mistakes: comparing `t1.left` to `t2.left` (a plain structural match, like Same Tree) instead of `t1.left` to `t2.right` — a tree can be structurally identical on both sides without being a *mirror image*, so the crossed comparison is essential.
- Alternative approaches: an iterative BFS-style version using a queue of node pairs (enqueue `(t1.left, t2.right)` and `(t1.right, t2.left)` together) avoids recursion, useful if stack depth is a concern.

---

### Path Sum (LC 112) — Easy

- **Pattern identification:** DFS (§7.1), threading a running "remaining sum" down through the recursion.
- **Recognition clues:** "root-to-leaf path summing to a target" depends on the full path from root to a specific leaf, which means the recursion needs to carry "how much is still needed" downward, rather than computing something purely bottom-up.
- **Step-by-step reasoning:** at each node, subtract its value from the target. If the node is a leaf (`no left and no right child`) and the remaining target is now exactly `0`, a valid path was found. Otherwise, recurse into whichever children exist, passing the updated remaining target.
- **Complexity:** Time `O(n)`, Space `O(h)`.
- python:
```python
def has_path_sum(root: TreeNode, target_sum: int) -> bool:
    if root is None:
        return False
    remaining = target_sum - root.val
    if root.left is None and root.right is None:
        return remaining == 0
    return has_path_sum(root.left, remaining) or has_path_sum(root.right, remaining)
```
- Common mistakes: checking `remaining == 0` at *any* node instead of only at leaf nodes — the problem specifically requires a root-to-*leaf* path, not a path that could stop partway down; forgetting the leaf check entirely and returning `True` the moment the running sum hits the target even at an internal node.
- Alternative approaches: an iterative version using an explicit stack of `(node, remaining_sum)` pairs (`04-stack` §4.1) avoids recursion, useful for very deep trees.

---

### Balanced Binary Tree (LC 110) — Easy

- **Pattern identification:** DFS (§7.1), post-order combine returning two pieces of information at once (height, and a validity flag), similar in spirit to Diameter of Binary Tree's dual-purpose recursion.
- **Recognition clues:** "height-balanced" (every node's two subtree heights differ by at most 1) needs height information from both children *and* needs to check that constraint at every node — a naive approach recomputes height repeatedly, an `O(n²)` trap worth avoiding.
- **Step-by-step reasoning:** write a helper that returns a node's height, but design it so it can also signal "unbalanced" — the cleanest way is to return `-1` as a sentinel meaning "this subtree is already unbalanced," short-circuiting further checks. At each node, if either child's returned height is `-1`, or the two heights differ by more than 1, propagate `-1` upward immediately; otherwise, return `1 + max(left_height, right_height)` as normal.
- **Complexity:** Time `O(n)` (each node visited once, thanks to the sentinel short-circuit), Space `O(h)`.
- python:
```python
def is_balanced(root: TreeNode) -> bool:
    def height(node: TreeNode) -> int:
        if node is None:
            return 0
        left_h = height(node.left)
        if left_h == -1:
            return -1
        right_h = height(node.right)
        if right_h == -1:
            return -1
        if abs(left_h - right_h) > 1:
            return -1
        return 1 + max(left_h, right_h)

    return height(root) != -1
```
- Common mistakes: computing height and balance separately (a `height()` helper called from within a separate `is_balanced()` check at every node) — this recomputes height for the same subtrees repeatedly, degrading to `O(n²)` on a skewed tree; the `-1` sentinel trick is what collapses this back down to a single `O(n)` pass.
- Alternative approaches: the "separate height and balance checks" `O(n²)` approach is a reasonable first attempt to build intuition, but should be recognized as suboptimal once the sentinel trick is understood.

---

### Subtree of Another Tree (LC 572) — Easy

- **Pattern identification:** DFS (§7.1) combined with Same Tree (LC 100) as a sub-routine, checked at every node.
- **Recognition clues:** "is one tree a subtree of another" is "does Same Tree return true for `subRoot` compared against *some* node's subtree within `root`" — a search over candidate starting points, each verified with the Same Tree check.
- **Step-by-step reasoning:** walk `root` with a standard DFS; at every node, check whether the subtree rooted there is structurally identical to `subRoot` (reusing the exact Same Tree logic). If any node passes that check, `subRoot` is confirmed to be a subtree; otherwise recurse into both children and try there.
- **Complexity:** Time `O(n * m)` where `n = size(root)`, `m = size(subRoot)` (each of the `n` candidate starting points can cost up to `O(m)` to verify), Space `O(h)`.
- python:
```python
def is_same_tree(p: TreeNode, q: TreeNode) -> bool:
    if p is None and q is None:
        return True
    if p is None or q is None or p.val != q.val:
        return False
    return is_same_tree(p.left, q.left) and is_same_tree(p.right, q.right)

def is_subtree(root: TreeNode, sub_root: TreeNode) -> bool:
    if root is None:
        return False
    if is_same_tree(root, sub_root):
        return True
    return is_subtree(root.left, sub_root) or is_subtree(root.right, sub_root)
```
- Common mistakes: checking only whether `subRoot`'s *values* appear somewhere in `root` (e.g. via a simple value-containment check), instead of verifying the full structural match at each candidate node — two trees can share all the same values without one being a genuine subtree of the other.
- Alternative approaches: serializing both trees to strings (with explicit markers for `None` children, to avoid ambiguity) and checking whether `subRoot`'s serialization is a substring of `root`'s serialization — a clever `O(n + m)` alternative (using an efficient substring search), though more subtle to get exactly right than the direct recursive approach.

---

### Serialize and Deserialize Binary Tree (LC 297) — Hard

- **Pattern identification:** DFS (§7.1) pre-order traversal, used for both encoding and reconstructing tree structure — a tree analog of Encode and Decode Strings (`01-arrays-and-hashing`).
- **Recognition clues:** "serialize to a string and back" for a tree (not a flat list) needs a representation that preserves structure, including *where* `None` children are — a plain traversal that skips `None`s loses the shape needed to reconstruct the tree unambiguously.
- **Step-by-step reasoning:** serialize with a pre-order DFS that explicitly emits a marker (e.g. `"#"`) for every `None` child, not just real values — this is what makes deserialization unambiguous. Deserialize by reading the tokens in the same pre-order sequence they were written: the next token is either a leaf-terminating marker or a new node whose left and right children are recursively built from the *rest* of the token stream.
- **Complexity:** Time `O(n)` for both serialize and deserialize, Space `O(n)`.
- python:
```python
class Codec:
    def serialize(self, root: TreeNode) -> str:
        values = []

        def dfs(node: TreeNode) -> None:
            if node is None:
                values.append("#")
                return
            values.append(str(node.val))
            dfs(node.left)
            dfs(node.right)

        dfs(root)
        return ",".join(values)

    def deserialize(self, data: str) -> TreeNode:
        values = iter(data.split(","))

        def build() -> TreeNode:
            val = next(values)
            if val == "#":
                return None
            node = TreeNode(int(val))
            node.left = build()
            node.right = build()
            return node

        return build()
```
- Common mistakes: omitting explicit `None` markers to "save space," which makes the serialized string ambiguous — without a marker, there's no way to tell where one subtree ends and a sibling begins purely from a pre-order sequence of real values; using an in-order or post-order traversal instead of pre-order for serialization — pre-order's "root first" property is specifically what makes single-pass reconstruction possible (the same reason Construct Binary Tree from Preorder and Inorder Traversal, above, relies on preorder giving the root first).
- Alternative approaches: a level-order (BFS) serialization also works and is what LeetCode's own examples typically show, encoding `None` markers per level instead of per DFS branch — functionally equivalent, just organized differently.

---

<!-- nav:bottom -->
**◀ Previous:** [Trees — Practice](04-practice.md) · **Next ▶:** [Tries — Basics](../08-tries/01-basics.md)
