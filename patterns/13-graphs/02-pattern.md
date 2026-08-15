[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Graphs — Basics](01-basics.md) · **Next ▶:** [Graphs — Guided Solutions](03-guided-solutions.md)

## 13. Graphs

Graph problems generalize tree traversal (`07-trees`) to structures with cycles and multiple paths, which is why a `visited` set is now mandatory. Three techniques cover the overwhelming majority of graph problems: simple traversal for reachability/connectivity, Union-Find for tracking merged groups without traversal, and topological sort for ordering nodes under dependency constraints.

---

### 13.1 DFS / BFS Traversal

**Recognition clues**
- The problem asks about connectivity, counting connected components/islands, or shortest paths in an unweighted graph.
- The input is (or can be modeled as) a grid or an adjacency list.

**Intuition**
DFS explores as deep as possible before backtracking (natural for "does a path exist" or "explore a whole connected region"); BFS explores level by level (natural for "shortest path" in an unweighted graph, since the first time BFS reaches a node is guaranteed to be via a shortest path). Both require a `visited` set to avoid infinite loops on cycles.

**Generic algorithm (DFS)**
1. Maintain a `visited` set.
2. From a starting node, if unvisited, mark it visited and process it.
3. Recurse (or use an explicit stack) into each unvisited neighbor.

**Generic algorithm (BFS)**
1. Maintain a `visited` set and a queue, seeded with the start node (marked visited immediately, before enqueueing — not after dequeueing).
2. While the queue is non-empty, dequeue a node, process it, and enqueue any unvisited neighbors, marking them visited *at enqueue time*.

**Python template**
```python
from collections import deque

def bfs_shortest_path(graph: dict, start, target) -> int:
    visited = {start}
    queue = deque([(start, 0)])   # (node, distance)

    while queue:
        node, dist = queue.popleft()
        if node == target:
            return dist
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)     # mark visited when enqueued, not when dequeued
                queue.append((neighbor, dist + 1))

    return -1   # unreachable
```

**Time complexity** `O(V + E)` — every vertex and edge is processed at most once.
**Space complexity** `O(V)` for the visited set and queue/stack.

**Common mistakes**
- Marking a node visited when it's *dequeued* instead of when it's *enqueued* in BFS — this can enqueue the same node multiple times before it's ever processed, wasting time (and in some cases producing an incorrect shortest distance).
- Forgetting to mark the start node visited before beginning traversal, which can cause it to be revisited later via a cycle.

**Variations**
- Multi-source BFS: seed the queue with *multiple* starting nodes at once (all at distance 0), useful for "closest to any of these sources" problems (e.g. Rotting Oranges).
- Grid traversal uses `(row, col)` tuples as nodes and the four (or eight) directional offsets as edges.

**Related patterns**
- [13.2 Union-Find (Disjoint Set)](#132-union-find-disjoint-set)
- `07-trees` §7.1 DFS and §7.2 BFS, the tree-restricted (cycle-free) versions of this exact idea.

---

### 13.2 Union-Find (Disjoint Set)

**Recognition clues**
- The problem asks whether two nodes are connected, or asks you to process a sequence of "union these two" operations and answer connectivity queries.
- You need to detect when adding an edge would create a cycle, or count connected components as edges are added incrementally.

**Intuition**
Union-Find maintains a forest of trees where each tree represents one connected component, identified by its root ("find"). Merging two components ("union") just attaches one root under the other. Path compression (flattening the tree during `find`) and union by rank/size (attaching the smaller tree under the larger) keep both operations nearly `O(1)` in practice, avoiding the need to re-traverse the whole graph on every query.

**Generic algorithm**
1. Initialize each node as its own parent (`parent[x] = x`) — every node starts in its own component.
2. `find(x)`: follow parent pointers to the root, compressing the path along the way (point every visited node directly to the root).
3. `union(x, y)`: find both roots; if different, attach one root under the other (by rank/size, to keep trees shallow).
4. Two nodes are connected exactly when `find(x) == find(y)`.

**Python template**
```python
class UnionFind:
    def __init__(self, n: int):
        self.parent = list(range(n))
        self.rank = [0] * n

    def find(self, x: int) -> int:
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])   # path compression
        return self.parent[x]

    def union(self, x: int, y: int) -> bool:
        root_x, root_y = self.find(x), self.find(y)
        if root_x == root_y:
            return False   # already connected — this edge would create a cycle

        if self.rank[root_x] < self.rank[root_y]:
            root_x, root_y = root_y, root_x
        self.parent[root_y] = root_x
        if self.rank[root_x] == self.rank[root_y]:
            self.rank[root_x] += 1
        return True
```

**Time complexity** `O(α(n))` per operation (inverse Ackermann function — effectively constant for any practical input size), with path compression and union by rank.
**Space complexity** `O(n)` for the parent/rank arrays.

**Common mistakes**
- Forgetting path compression, which degrades `find` toward `O(n)` on skewed trees.
- Forgetting union by rank/size, which can produce long chains even with path compression in some access patterns.
- Using Union-Find on a problem that needs the actual *shape* of connections (like shortest path), not just "are these connected" — Union-Find answers connectivity, not paths.

**Variations**
- Counting connected components: initialize a component counter at `n`, decrement it every time `union` successfully merges two different components.
- Cycle detection while building a graph incrementally: a `union` call that returns `False` (roots already equal) means this edge closes a cycle.

**Related patterns**
- [13.1 DFS / BFS Traversal](#131-dfs--bfs-traversal), an alternative way to answer connectivity for a static (non-incremental) graph.
- `14-advanced-graphs` §14.3 Minimum Spanning Tree, which uses Union-Find directly (Kruskal's algorithm).

---

### 13.3 Topological Sort (Kahn's)

**Recognition clues**
- The problem involves prerequisites, dependencies, or "must happen before" ordering constraints.
- You need to detect whether a valid ordering exists at all (equivalent to detecting a cycle in a directed graph).

**Intuition**
A node with no remaining unprocessed prerequisites (in-degree zero) is always safe to process next — nothing is waiting on it that hasn't already been accounted for. Repeatedly processing zero-in-degree nodes and "removing" their outgoing edges (decrementing neighbors' in-degrees) peels the graph apart in a valid dependency order. If any nodes are left un-processed at the end, a cycle exists and no valid ordering is possible.

**Generic algorithm**
1. Compute the in-degree (number of incoming edges) of every node.
2. Initialize a queue with every node that currently has in-degree zero.
3. While the queue is non-empty: dequeue a node, add it to the result order, and for each of its outgoing neighbors, decrement their in-degree — if a neighbor's in-degree hits zero, enqueue it.
4. If the result order contains every node, it's a valid topological order; otherwise, the graph has a cycle.

**Python template**
```python
from collections import deque, defaultdict

def topological_sort(num_nodes: int, edges: list[tuple[int, int]]) -> list[int]:
    graph = defaultdict(list)
    in_degree = [0] * num_nodes

    for src, dst in edges:            # edge means src must come before dst
        graph[src].append(dst)
        in_degree[dst] += 1

    queue = deque([n for n in range(num_nodes) if in_degree[n] == 0])
    order = []

    while queue:
        node = queue.popleft()
        order.append(node)
        for neighbor in graph[node]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)

    return order if len(order) == num_nodes else []   # empty means a cycle exists
```

**Time complexity** `O(V + E)`.
**Space complexity** `O(V + E)` for the graph and in-degree tracking.

**Common mistakes**
- Getting the edge direction backward (which node's in-degree should be decremented) — always double-check "this edge means A must come before B," so B's in-degree is what gets decremented when A is processed.
- Forgetting the final length check, which is the only way to detect that a cycle prevented a full ordering (the loop itself doesn't error out on a cycle — it just silently terminates early).

**Variations**
- DFS-based topological sort (postorder DFS, then reverse the result) is an equally valid alternative to Kahn's BFS-based approach, and is sometimes more natural when you're already doing DFS for another reason.
- Detecting a cycle without needing the full order: run the algorithm and simply check whether `len(order) == num_nodes`.

**Related patterns**
- [13.1 DFS / BFS Traversal](#131-dfs--bfs-traversal)
- `14-advanced-graphs`, several of whose algorithms assume or build on a directed-acyclic-graph structure.

---

<!-- nav:bottom -->
**◀ Previous:** [Graphs — Basics](01-basics.md) · **Next ▶:** [Graphs — Guided Solutions](03-guided-solutions.md)
