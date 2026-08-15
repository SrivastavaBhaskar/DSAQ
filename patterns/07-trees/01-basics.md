[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Linked List — Practice Solutions](../06-linked-list/05-practice-solutions.md) · **Next ▶:** [Trees — Pattern](02-pattern.md)

# Basics — Trees

## Where this fits

1. **`01-basics.md`** (this file) — the Python knowledge this topic needs.
2. **`02-pattern.md`** — the general technique.
3. **`03-guided-solutions.md`** — classic problems, explained.
4. **`04-practice.md`** — problems with no hints.
5. **`05-practice-solutions.md`** — the answer key.

## Before you start

> This reuses the `Node`-with-pointers idea from [`06-linked-list`](../06-linked-list/01-basics.md), except each node now has *two* children pointers instead of one `next`. You'll also lean heavily on recursion, which is new — take the recursion section slowly if it's your first time.

## A tree node has two children instead of one "next"

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

#        1
#       / \
#      2   3
#     /
#    4
root = TreeNode(1, TreeNode(2, TreeNode(4)), TreeNode(3))
```

`root.left` and `root.right` are each either another `TreeNode` or `None` (meaning "no child there").

## Recursion: a function that calls itself

A recursive function solves a problem by solving a smaller version of the same problem, then combining the results. Every recursive function needs a **base case** (when to stop) and a **recursive case** (how to shrink the problem).

```python
def count_nodes(root: TreeNode) -> int:
    if root is None:           # base case: an empty tree has 0 nodes
        return 0
    left_count = count_nodes(root.left)    # smaller subproblem
    right_count = count_nodes(root.right)  # smaller subproblem
    return 1 + left_count + right_count    # combine: this node + both subtrees

print(count_nodes(root))   # => 4
```

Trust the recursion: when you write `count_nodes(root.left)`, assume it correctly counts the left subtree's nodes — you don't need to trace every call by hand to reason about correctness, only to debug.

## Watching the recursion unwind

"Trust the recursion" is a good habit once it clicks, but it's worth watching the calls actually happen at least once. Here's `count_nodes` on the 4-node tree from above, showing when each call *starts* versus when it *returns*:

```
count_nodes(1)
  count_nodes(2)
    count_nodes(4)
      count_nodes(None) -> returns 0   (left of 4)
      count_nodes(None) -> returns 0   (right of 4)
      returns 1 + 0 + 0 = 1
    count_nodes(None) -> returns 0     (right of 2)
    returns 1 + 1 + 0 = 2
  count_nodes(3)
    count_nodes(None) -> returns 0
    count_nodes(None) -> returns 0
    returns 1 + 0 + 0 = 1
  returns 1 + 2 + 1 = 4
```

Notice the calls go all the way *down* to the `None` base cases first (deepest first), and only then start *combining* results back up as each call returns — this "go all the way down, then combine on the way back up" shape is exactly why post-order-style combining (visit children, then use their results) is so natural for trees, and why so many tree problems are solved by asking "what do I need from my left and right subtrees to answer this at the current node?"

## Depth-first traversal: visit, then recurse

The most common tree pattern is "do something with the current node, then recurse into both children":

```python
def print_preorder(root: TreeNode) -> None:
    if root is None:
        return
    print(root.val)              # visit current node first
    print_preorder(root.left)    # then left subtree
    print_preorder(root.right)   # then right subtree

print_preorder(root)   # => 1  2  4  3
```

Changing *when* you print relative to the recursive calls changes the traversal order (pre-order, in-order, post-order) — you'll see all three in `02-pattern.md`.

## Breadth-first traversal: level by level, using a queue

Sometimes you want to visit nodes level by level instead of depth-first. This uses a queue (Python's `collections.deque`) instead of recursion:

```python
from collections import deque

def print_level_order(root: TreeNode) -> None:
    if root is None:
        return
    queue = deque([root])
    while queue:
        node = queue.popleft()
        print(node.val)
        if node.left:
            queue.append(node.left)
        if node.right:
            queue.append(node.right)

print_level_order(root)   # => 1  2  3  4
```

A `deque` is used instead of a `list` because `.popleft()` is `O(1)`, while `list.pop(0)` is `O(n)`.

## Comparing all three depth-first orders side by side

Using the same tree from earlier:

```
      1
     / \
    2   3
   /
  4
```

Only the position of `print(root.val)` relative to the two recursive calls changes between these three:

```python
def preorder(root):    # visit, then left, then right
    if root is None: return
    print(root.val)
    preorder(root.left)
    preorder(root.right)

def inorder(root):     # left, then visit, then right
    if root is None: return
    inorder(root.left)
    print(root.val)
    inorder(root.right)

def postorder(root):   # left, then right, then visit
    if root is None: return
    postorder(root.left)
    postorder(root.right)
    print(root.val)
```

| Order | Output | When it's natural to use |
|---|---|---|
| pre-order | `1 2 4 3` | copying/serializing a tree — you need the parent before its children |
| in-order | `2 4 1 3` | reading a BST in sorted order (see `02-pattern.md` §7.3) |
| post-order | `4 2 3 1` | anything where a node's answer needs *both* children's answers first (height, diameter) |

## Try it yourself

- Build a small tree by hand and call `count_nodes` on it — predict the answer before running it.
- Write a function that finds the maximum value in a tree using the same recursive shape as `count_nodes`.
- Modify `print_preorder` so it prints `left`, then the node, then `right` (this is called in-order).
- Run all three traversal functions above on a tree of your own construction and confirm the outputs match what you'd predict from the order the `print` line appears in each function.
- Write a function `tree_height(root)` that returns a tree's height (a single node has height 1; an empty tree has height 0), using the same "combine children's results" shape as `count_nodes`.

## ✅ You're ready when you can…

- [ ] Build a small binary tree by hand using `TreeNode`.
- [ ] Write a recursive function with a clear base case and recursive case.
- [ ] Explain what "trust the recursion" means in your own words.
- [ ] Write a depth-first traversal (recursive) and a breadth-first traversal (queue-based) from scratch.
- [ ] Explain, using the position of the `print` statement, the difference between pre-order, in-order, and post-order traversal.
- [ ] Explain why post-order (children before parent) is the natural shape for problems like height or diameter, where a node's answer depends on both children's answers.

When those feel natural, move on to [`02-pattern.md`](02-pattern.md).

---

<!-- nav:bottom -->
**◀ Previous:** [Linked List — Practice Solutions](../06-linked-list/05-practice-solutions.md) · **Next ▶:** [Trees — Pattern](02-pattern.md)
