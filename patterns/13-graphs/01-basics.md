[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Greedy — Practice Solutions](../12-greedy/05-practice-solutions.md) · **Next ▶:** [Graphs — Pattern](02-pattern.md)

# Basics — Graphs

## Where this fits

1. **`01-basics.md`** (this file) — the Python knowledge this topic needs.
2. **`02-pattern.md`** — the general technique.
3. **`03-guided-solutions.md`** — classic problems, explained.
4. **`04-practice.md`** — problems with no hints.
5. **`05-practice-solutions.md`** — the answer key.

## Before you start

> This generalizes both traversal styles from [`07-trees`](../07-trees/01-basics.md) — DFS (recursion) and BFS (a `deque`) — to structures that can have cycles and multiple paths between nodes, which trees can't. That one difference (cycles) is why a new idea, `visited` tracking, becomes mandatory here.

## A graph is nodes plus edges — often just a dict of lists

Unlike a tree, a graph node can connect to any number of other nodes, and there's no single "root." The most common representation is an **adjacency list**: a dict mapping each node to a list of its neighbors.

```python
graph = {
    "A": ["B", "C"],
    "B": ["A", "D"],
    "C": ["A", "D"],
    "D": ["B", "C"],
}
```

This graph has a cycle: `A -> B -> D -> C -> A`. A plain recursive walk like the ones in `07-trees` would loop forever here without extra bookkeeping.

## Visited tracking: the one new idea

Because graphs can have cycles (and multiple paths to the same node), every traversal must track which nodes have already been visited, and refuse to revisit them.

```python
def dfs(graph: dict, start: str) -> list[str]:
    visited = set()
    order = []

    def explore(node: str) -> None:
        if node in visited:
            return
        visited.add(node)
        order.append(node)
        for neighbor in graph[node]:
            explore(neighbor)

    explore(start)
    return order

print(dfs(graph, "A"))   # => ['A', 'B', 'D', 'C']
```

Without the `if node in visited: return` check, this would recurse forever on the `A -> B -> D -> C -> A` cycle.

## Grids are graphs too

A 2D grid (common in "island" or "path" problems) is just a graph where each cell's neighbors are its up/down/left/right cells:

```python
def grid_neighbors(grid: list[list[int]], row: int, col: int) -> list[tuple[int, int]]:
    rows, cols = len(grid), len(grid[0])
    neighbors = []
    for dr, dc in [(-1, 0), (1, 0), (0, -1), (0, 1)]:
        nr, nc = row + dr, col + dc
        if 0 <= nr < rows and 0 <= nc < cols:
            neighbors.append((nr, nc))
    return neighbors
```

The `(row, col)` tuple itself acts as the "node," and a `set` of visited `(row, col)` tuples plays the same role as the `visited` set above.

## Building an adjacency list from a raw edge list

Problems rarely hand you a ready-made `dict` of neighbors — they usually give a flat list of `[a, b]` edge pairs, and building the adjacency list is the first step of almost every graph solution:

```python
from collections import defaultdict

edges = [["A", "B"], ["B", "C"], ["A", "C"]]
graph = defaultdict(list)

for u, v in edges:
    graph[u].append(v)
    graph[v].append(u)     # undirected: the edge goes both ways

print(graph["A"])   # => ['B', 'C']
```

`defaultdict(list)` avoids a `KeyError`/manual-initialization dance for every new node encountered. For a **directed** graph (where an edge means "u leads to v" but not the reverse), drop the `graph[v].append(u)` line — direction matters for problems like course prerequisites, where "A must come before B" is not the same as "B must come before A."

## A node that isn't a string or number: hashing by identity

Some graph problems (like cloning a graph of objects) use actual node *objects* as dict keys and set members, not simple strings or ints:

```python
class Node:
    def __init__(self, val):
        self.val = val
        self.neighbors = []

n1, n2 = Node(1), Node(2)
visited = {n1}
print(n2 in visited)   # => False — different object, even if n2.val happened to equal n1.val
```

Python hashes objects by identity by default (unless a class defines `__eq__`/`__hash__` itself), so `n1` and `n2` are always distinct dict keys/set members even if their `val` fields matched — which is exactly what's needed to track "have I already processed *this specific* node" during a traversal.

## Try it yourself

- Add a node `"E"` connected only to `"D"` in the `graph` dict above, and trace what `dfs` visits.
- Write a BFS version of the traversal above using a `deque`, reusing the `visited` set idea.
- Given a 5x5 grid, list the neighbors of the corner cell `(0, 0)` using `grid_neighbors` — how many are there, and why fewer than a middle cell?
- Build an adjacency list from `edges = [[1, 2], [2, 3], [3, 1]]`, once as an undirected graph and once as a directed graph — compare the two resulting dicts.
- Create two `Node` objects with the same `val`, put one in a `set`, and confirm the other one is *not* considered "in" that set.

## ✅ You're ready when you can…

- [ ] Represent a graph as an adjacency list (dict of lists).
- [ ] Explain why graph traversal needs a `visited` set but tree traversal (usually) doesn't.
- [ ] Write a recursive DFS over a graph using a `visited` set.
- [ ] Treat a 2D grid as a graph, computing a cell's in-bounds neighbors.
- [ ] Build an adjacency list from a raw edge list, for both directed and undirected graphs.
- [ ] Explain why plain objects (not just strings/ints) can be used directly as `visited` set members or dict keys.

When those feel natural, move on to [`02-pattern.md`](02-pattern.md).

---

<!-- nav:bottom -->
**◀ Previous:** [Greedy — Practice Solutions](../12-greedy/05-practice-solutions.md) · **Next ▶:** [Graphs — Pattern](02-pattern.md)
