[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Trees — Basics](01-basics.md) · **Next ▶:** [Trees — Guided Solutions](03-guided-solutions.md)

## 7. Trees

Nearly every tree problem is one of three shapes: recurse depth-first and combine results from children, traverse breadth-first level by level, or exploit the ordering guarantee of a binary search tree to prune half the tree at each step — much like binary search does on an array.

---

### 7.1 DFS (Pre / In / Post-Order)

**Recognition clues**
- The problem is naturally defined in terms of "a node's answer depends on its children's answers" (height, sum, validity, matching structure).
- You need to visit every node, and the specific *order* of visiting doesn't matter, or you need one of the three standard orders.

**Intuition**
A tree is a recursive structure by definition — a tree is a node plus two smaller trees. Any property defined "in terms of subtrees" (height, count, sum) has a natural recursive definition: compute the property for each child subtree, then combine. Pre/in/post-order differ only in *when* you process the current node relative to recursing into children.

**Generic algorithm**
1. Base case: if the node is `None`, return an appropriate "empty" result (0, `True`, `[]`, etc., depending on the problem).
2. Recurse into the left subtree.
3. Recurse into the right subtree.
4. Combine the current node's value with both recursive results, in an order matching pre/in/post-order as needed.

**Python template**
```python
def dfs(root: TreeNode):
    if root is None:
        return None  # base case value depends on the problem

    left_result = dfs(root.left)
    right_result = dfs(root.right)

    return combine(root.val, left_result, right_result)
```

**Worked example**
Using `combine = lambda val, l, r: 1 + max(l, r)` (i.e. computing tree height) on:

```
      1
     / \
    2   3
   /
  4
```

| call | `left_result` | `right_result` | returns |
|---|---|---|---|
| `dfs(4)` | `dfs(None)=0` | `dfs(None)=0` | `1 + max(0,0) = 1` |
| `dfs(2)` | `dfs(4)=1` | `dfs(None)=0` | `1 + max(1,0) = 2` |
| `dfs(3)` | `dfs(None)=0` | `dfs(None)=0` | `1 + max(0,0) = 1` |
| `dfs(1)` | `dfs(2)=2` | `dfs(3)=1` | `1 + max(2,1) = 3` |

The tree's height is `3`. Notice `combine` is the *only* thing that changes between "count nodes" (`1 + l + r`), "height" (`1 + max(l, r)`), and dozens of other tree problems — the recursive skeleton around it stays identical.

**Time complexity** `O(n)` — every node is visited exactly once.
**Space complexity** `O(h)` for the recursion call stack, where `h` is the tree's height (`O(log n)` balanced, `O(n)` worst case skewed).

**Common mistakes**
- Forgetting the base case entirely, causing infinite recursion or an `AttributeError` on `None`.
- Doing extra work by traversing the tree more than once when the answer could be computed in a single pass with returned values threaded through the recursion.

**Variations**
- Pre-order (process node, then children) is natural for copying/serializing a tree.
- In-order (process left, then node, then right) visits BST nodes in sorted order — see §7.3.
- Post-order (process children, then node) is natural when a node's answer strictly requires both children's answers first (like height or diameter).
- Iterative DFS using an explicit stack (see `04-stack` §4.1) instead of recursion, useful when recursion depth risks a stack overflow.

**Related patterns**
- [7.2 BFS (Level-Order)](#72-bfs-level-order)
- [7.3 BST Properties](#73-bst-properties)
- [7.4 Lowest Common Ancestor & Path-Based Techniques](#74-lowest-common-ancestor--path-based-techniques)
- `10-backtracking`, which is DFS with explicit undo steps for exploring choices.

---

### 7.2 BFS (Level-Order)

**Recognition clues**
- The problem talks about "levels," "depth," or "the k-th row" of the tree.
- You need the shortest path in an unweighted tree/graph sense, or need to process nodes in order of distance from the root.

**Intuition**
A queue processes nodes in the order they were discovered, which naturally groups nodes by their distance from the root — every node at depth `d` is dequeued before any node at depth `d+1`. This is what lets you cleanly separate "level" boundaries during the traversal.

**Generic algorithm**
1. If the root is `None`, return immediately (empty tree, no levels).
2. Initialize a queue with the root.
3. While the queue is non-empty: record the current queue's size — this is exactly the number of nodes in the current level.
4. Dequeue that many nodes, processing each and enqueueing its non-null children.
5. Repeat until the queue is empty.

**Python template**
```python
from collections import deque

def level_order(root: TreeNode) -> list[list[int]]:
    if root is None:
        return []

    result = []
    queue = deque([root])

    while queue:
        level_size = len(queue)      # snapshot before mutating the queue
        level = []
        for _ in range(level_size):
            node = queue.popleft()
            level.append(node.val)
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        result.append(level)

    return result
```

**Worked example**
On the same tree (`1` with children `2, 3`, and `2` with child `4`):

| iteration | queue at start | `level_size` | nodes processed → children enqueued | `result` so far |
|---|---|---|---|---|
| 1 | `[1]` | 1 | `1` → enqueue `2, 3` | `[[1]]` |
| 2 | `[2, 3]` | 2 | `2` → enqueue `4`; `3` → nothing | `[[1], [2, 3]]` |
| 3 | `[4]` | 1 | `4` → nothing | `[[1], [2, 3], [4]]` |

The `level_size` snapshot at the start of each iteration is what keeps level 2's processing (`2` and `3`) from accidentally including node `4`, which gets enqueued *during* that same iteration but correctly waits for the next one.

**Time complexity** `O(n)` — every node is enqueued and dequeued exactly once.
**Space complexity** `O(w)` where `w` is the tree's maximum width (worst case `O(n)`).

**Common mistakes**
- Using `list.pop(0)` instead of `deque.popleft()`, silently turning an `O(n)` traversal into `O(n²)`.
- Forgetting to snapshot `level_size = len(queue)` before the inner loop — without it, nodes from the *next* level get mixed into the current level's processing.

**Variations**
- Right-side view: keep only the last node processed in each level.
- Zigzag order: alternate the direction levels are read/appended.
- Level-order on a general graph (not just a tree) requires a `visited` set to avoid revisiting nodes — see `13-graphs` §13.1.

**Related patterns**
- [7.1 DFS (Pre / In / Post-Order)](#71-dfs-pre--in--post-order)
- `13-graphs` §13.1 DFS / BFS Traversal, the graph generalization of this exact idea.

---

### 7.3 BST Properties

**Recognition clues**
- The tree is explicitly a Binary Search Tree (left subtree < node < right subtree, for every node).
- The problem asks about validity, the k-th smallest/largest value, or searching for a value.

**Intuition**
A BST's ordering invariant means an in-order traversal visits every node in strictly increasing order — this single fact underlies almost every BST-specific technique. It also means, like binary search on an array, you can discard half the tree at each step when searching for a value: go left if the target is smaller, right if larger.

**Generic algorithm (validation)**
1. Recurse with a valid `(low, high)` range for the current node, starting at `(-infinity, +infinity)`.
2. At each node, check `low < node.val < high`.
3. Recurse left with range `(low, node.val)`; recurse right with range `(node.val, high)`.
4. If any node violates its range, the tree is invalid.

**Python template**
```python
def is_valid_bst(root: TreeNode, low=float("-inf"), high=float("inf")) -> bool:
    if root is None:
        return True
    if not (low < root.val < high):
        return False
    return (
        is_valid_bst(root.left, low, root.val)
        and is_valid_bst(root.right, root.val, high)
    )
```

**Worked example**
Trace `is_valid_bst` on a tree that's *locally* fine (each node beats its immediate children) but globally invalid — `1` at the root, right child `4`, and `4`'s left child `2` (which is smaller than the root `1`... wait, make it concrete: root `5`, right child `8`, `8`'s left child `3`):

| call | inherited range | check | recurse |
|---|---|---|---|
| `is_valid_bst(5, -inf, inf)` | `(-inf, inf)` | `-inf < 5 < inf` ✓ | left: `(-inf, 5)`, right: `(5, inf)` |
| `is_valid_bst(8, 5, inf)` | `(5, inf)` | `5 < 8 < inf` ✓ | left: `(5, 8)`, right: `(8, inf)` |
| `is_valid_bst(3, 5, 8)` | `(5, 8)` | `5 < 3`? **no** → `False` |

Node `3` looks fine compared to its immediate parent `8` (`3 < 8` is a valid left-child relationship), but it violates the inherited constraint from the root (`3` must be `> 5` to legally sit in `5`'s right subtree, since everything in a BST's right subtree must exceed the root). This is exactly the global-vs-local distinction the range-threading technique is built to catch.

**Time complexity** `O(n)` for validation/traversal; `O(h)` for a single search, insert, or delete.
**Space complexity** `O(h)` for the recursion stack.

**Common mistakes**
- Validating a BST by only comparing each node to its *immediate* children instead of threading a valid range down through the recursion — this misses violations from a node two or more levels up.
- Forgetting that a BST's in-order traversal being sorted is both a *consequence* of validity and a convenient *tool* for other BST problems (like finding the k-th smallest value by counting during an in-order walk).

**Variations**
- Finding the k-th smallest/largest element via in-order traversal, stopping early once the k-th node is reached.
- Searching, inserting, or deleting a value by walking left/right based on comparisons, exactly like binary search on a sorted array.

**Related patterns**
- [7.1 DFS (Pre / In / Post-Order)](#71-dfs-pre--in--post-order)
- `05-binary-search` §5.1 Binary Search on an Array, the array analog of BST search.

---

### 7.4 Lowest Common Ancestor & Path-Based Techniques

**Recognition clues**
- The problem asks for the "lowest common ancestor" (LCA) of two nodes — the deepest node that has both as descendants.
- The problem involves root-to-node paths, or a value that depends on the path connecting two specific nodes.

**Intuition**
A post-order DFS naturally answers "does my subtree contain node X?" for both children before answering for the current node — which is exactly the information needed to find an LCA. If a node's left subtree contains one target and its right subtree contains the other, that node *is* the LCA: it's the exact point where the paths to the two targets diverge. If a BST's ordering is available, the divergence point can be found even faster, without searching both subtrees at all.

**Generic algorithm (general binary tree)**
1. If the current node is `None`, or matches either target, return the current node (a signal bubbling upward).
2. Recurse into the left and right subtrees.
3. If both recursive calls return non-null, the current node is where the two targets' paths diverge — it's the LCA; return the current node.
4. If only one side returns non-null, that result must be passed upward unchanged (the LCA is further up, or this returned node itself is the LCA relative to an ancestor).

**Python template**
```python
def lowest_common_ancestor(root: TreeNode, p: TreeNode, q: TreeNode) -> TreeNode:
    if root is None or root is p or root is q:
        return root

    left = lowest_common_ancestor(root.left, p, q)
    right = lowest_common_ancestor(root.right, p, q)

    if left and right:
        return root       # p and q are in different subtrees — root is the LCA
    return left if left else right   # both targets are on the same side
```

**Generic algorithm (BST — exploits ordering, no need to search both sides)**
1. Compare both targets' values to the current node's value.
2. If both are smaller, the LCA must be in the left subtree — recurse left.
3. If both are larger, the LCA must be in the right subtree — recurse right.
4. Otherwise, the current node is exactly where the targets diverge — it's the LCA.

**Time complexity** `O(n)` for a general binary tree (may visit every node); `O(h)` for a BST, exploiting the ordering to avoid exploring both subtrees.
**Space complexity** `O(h)` for the recursion stack.

**Common mistakes**
- Using the general binary-tree algorithm on a BST — it still works, but wastes the `O(h)` speedup the ordering guarantee provides.
- Forgetting the base case `root is p or root is q` — a node can be its own ancestor (the LCA of a node and its descendant is the node itself), which this base case correctly handles by returning immediately without needing to distinguish it as a special case later.
- Comparing node *values* instead of node *identity* when values might not be unique — always compare with `is`, matching the exact node objects `p` and `q`.

**Variations**
- Finding the actual root-to-node path (not just the LCA) as a list of nodes, useful when a problem needs the full path rather than just its meeting point.
- LCA of more than two nodes generalizes the same "diverges here" logic across multiple targets.
- Diameter of a tree (longest path between any two nodes) uses a related post-order idea: at each node, the longest path *through* it is `left height + right height`, tracked as a running maximum during a height-computing DFS.

**Related patterns**
- [7.1 DFS (Pre / In / Post-Order)](#71-dfs-pre--in--post-order), whose post-order combine step this pattern directly builds on.
- [7.3 BST Properties](#73-bst-properties), for the faster ordering-based LCA variant.

---

<!-- nav:bottom -->
**◀ Previous:** [Trees — Basics](01-basics.md) · **Next ▶:** [Trees — Guided Solutions](03-guided-solutions.md)
