[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Advanced Graphs — Basics](01-basics.md) · **Next ▶:** [Advanced Graphs — Guided Solutions](03-guided-solutions.md)

## 14. Advanced Graphs

Weighted graphs need algorithms that account for edge cost, not just edge count. Dijkstra handles the common case (non-negative weights) efficiently with a heap; Bellman-Ford trades speed for the ability to handle negative weights and detect negative cycles; and minimum spanning tree algorithms solve a different question entirely — connecting every node as cheaply as possible, with no "start" or "end."

---

### 14.1 Dijkstra

**Recognition clues**
- The graph has non-negative edge weights, and you need the shortest path from one source to all (or one specific) other nodes.
- Plain BFS would give the wrong answer because edges have different costs.

**Intuition**
Dijkstra is BFS with a priority queue instead of a plain queue: always expand the node currently known to be reachable at the *lowest total cost* next, rather than in raw discovery order. Because every future extension can only add non-negative cost, the first time a node is popped from the heap with a given cost, that cost is guaranteed to be its true shortest distance — it can never be improved later.

**Generic algorithm**
1. Initialize `dist[start] = 0`, all other distances as infinity.
2. Push `(0, start)` onto a min-heap.
3. While the heap is non-empty: pop the cheapest `(cost, node)`. If this cost is worse than the best known distance to `node`, skip it (stale entry).
4. For each neighbor, compute `new_cost = cost + edge_weight`. If it improves `dist[neighbor]`, update it and push `(new_cost, neighbor)`.
5. Repeat until the heap is empty; `dist` now holds shortest distances from `start` to every reachable node.

**Python template**
```python
import heapq
from collections import defaultdict

def dijkstra(graph: dict, start) -> dict:
    dist = defaultdict(lambda: float("inf"))
    dist[start] = 0
    heap = [(0, start)]

    while heap:
        cost, node = heapq.heappop(heap)
        if cost > dist[node]:
            continue        # a cheaper path to this node was already found
        for neighbor, weight in graph[node]:
            new_cost = cost + weight
            if new_cost < dist[neighbor]:
                dist[neighbor] = new_cost
                heapq.heappush(heap, (new_cost, neighbor))

    return dist
```

**Time complexity** `O((V + E) log V)` with a binary heap.
**Space complexity** `O(V + E)`.

**Common mistakes**
- Using Dijkstra on a graph with negative edge weights — the "once popped, never improved" guarantee relies on non-negative weights, and Dijkstra can silently give wrong answers otherwise (use Bellman-Ford instead).
- Forgetting the stale-entry check (`if cost > dist[node]: continue`) — without it, outdated heap entries (superseded by a cheaper path found later) can cause nodes to be reprocessed unnecessarily, or in some buggy implementations, incorrectly.

**Variations**
- Stopping early the moment the target node is popped (rather than computing distances to every node) when only one destination matters.
- Tracking parent pointers alongside distances to reconstruct the actual shortest path, not just its cost.

**Related patterns**
- [14.2 Bellman-Ford](#142-bellman-ford)
- `13-graphs` §13.1 DFS / BFS Traversal, the unweighted special case of this exact idea.
- `09-heap-priority-queue` §9.1, for the underlying heap mechanics.

---

### 14.2 Bellman-Ford

**Recognition clues**
- The graph may contain negative edge weights.
- You need to detect whether a negative cycle exists (a cycle whose total weight is negative, making "shortest path" undefined/unbounded).

**Intuition**
Instead of greedily expanding the cheapest-known node like Dijkstra, Bellman-Ford simply relaxes (attempts to improve) every edge, repeated `V - 1` times — this is enough repetitions to guarantee every possible shortest path (which can have at most `V - 1` edges in a graph with no negative cycle) has been fully propagated. A further relaxation pass that still finds an improvement proves a negative cycle exists.

**Generic algorithm**
1. Initialize `dist[start] = 0`, all others infinity.
2. Repeat `V - 1` times: for every edge `(u, v, weight)`, if `dist[u] + weight < dist[v]`, update `dist[v]`.
3. Run one more pass: if any edge can still be relaxed, a negative cycle exists (reachable from the start).

**Python template**
```python
def bellman_ford(num_nodes: int, edges: list[tuple[int, int, int]], start: int) -> list[float]:
    dist = [float("inf")] * num_nodes
    dist[start] = 0

    for _ in range(num_nodes - 1):
        for u, v, weight in edges:
            if dist[u] + weight < dist[v]:
                dist[v] = dist[u] + weight

    for u, v, weight in edges:
        if dist[u] + weight < dist[v]:
            raise ValueError("graph contains a negative-weight cycle")

    return dist
```

**Time complexity** `O(V * E)` — noticeably slower than Dijkstra's `O((V+E) log V)`, which is the price paid for handling negative weights.
**Space complexity** `O(V)`.

**Common mistakes**
- Running only `V - 1` passes and then trusting the result without the extra verification pass — that final pass is what actually detects a negative cycle; skipping it means silently returning an incorrect "shortest path" through a cycle that can be traversed infinitely to reduce cost further.
- Using Bellman-Ford when Dijkstra would suffice (all weights non-negative) — it's strictly slower, so only reach for it when negative weights are actually possible.

**Variations**
- SPFA (Shortest Path Faster Algorithm) is a queue-based optimization of Bellman-Ford that performs well in practice, though its worst case remains the same.
- Detecting *which* nodes are affected by a negative cycle (not just that one exists) requires an additional propagation pass after the standard detection pass.

**Related patterns**
- [14.1 Dijkstra](#141-dijkstra)

---

### 14.3 Minimum Spanning Tree (Prim / Kruskal)

**Recognition clues**
- The problem asks for the minimum total cost to connect all nodes (with edges), not the shortest path between two specific nodes.
- There's no single "start" or "end" — the goal is a tree spanning every node at minimum total edge weight.

**Intuition**
A minimum spanning tree connects every node using exactly `V - 1` edges at the lowest possible total weight, with no cycles. Kruskal's builds it by considering edges from cheapest to most expensive, adding each one unless it would create a cycle (checked via Union-Find). Prim's instead grows a single connected tree outward, always adding the cheapest edge that connects a new node to the tree so far (using a heap, much like Dijkstra).

**Generic algorithm (Kruskal's)**
1. Sort all edges by weight, ascending.
2. Initialize Union-Find with every node in its own component.
3. For each edge, in sorted order: if its endpoints are in different components, add the edge to the MST and union them.
4. Stop once `V - 1` edges have been added (the tree is complete).

**Python template**
```python
def kruskal_mst(num_nodes: int, edges: list[tuple[int, int, int]]) -> int:
    parent = list(range(num_nodes))

    def find(x: int) -> int:
        if parent[x] != x:
            parent[x] = find(parent[x])
        return parent[x]

    edges.sort(key=lambda e: e[2])   # sort by weight
    total_cost = 0
    edges_used = 0

    for u, v, weight in edges:
        root_u, root_v = find(u), find(v)
        if root_u != root_v:
            parent[root_u] = root_v
            total_cost += weight
            edges_used += 1
            if edges_used == num_nodes - 1:
                break

    return total_cost
```

**Time complexity** `O(E log E)` for Kruskal's (dominated by the sort); `O(E log V)` for Prim's with a heap.
**Space complexity** `O(V + E)`.

**Common mistakes**
- Forgetting that the graph might be disconnected — if fewer than `V - 1` edges can be added without creating a cycle, no spanning tree exists.
- Confusing MST with shortest-path algorithms — an MST minimizes *total* edge weight across the whole tree, which does **not** mean the path between any two specific nodes within that tree is their shortest possible path.

**Variations**
- Prim's is often preferred on dense graphs (many edges relative to nodes); Kruskal's is often preferred on sparse graphs, since its cost is dominated by sorting the edge list.
- "Minimum cost to connect all points" problems (like on a 2D grid) generate edges as the distance between every pair of points, then run standard Kruskal's or Prim's on that derived graph.

**Related patterns**
- `13-graphs` §13.2 Union-Find (Disjoint Set), the core mechanism behind Kruskal's cycle checks.
- [14.1 Dijkstra](#141-dijkstra), whose heap-based "always expand the cheapest frontier" idea Prim's directly reuses.

---

### 14.4 Eulerian Path (Hierholzer's Algorithm)

**Recognition clues**
- The problem asks to use every **edge** exactly once (not every node), such as reconstructing an itinerary from a set of tickets or a route from a set of flights.
- A plain traversal that stops the moment it hits a dead end would fail to use every edge, even though a valid full-edge-usage ordering exists.

**Intuition**
A greedy DFS that always takes the next available edge can walk itself into a dead end before every edge is used, even when a valid complete ordering exists — the dead end just needs to appear *earlier* in the final path, not later. Hierholzer's algorithm handles this by never deciding a node's final position until *all* of its outgoing edges have been consumed: a node is only appended to the result after its last edge has been used, which naturally pushes dead-ends toward the front once the whole result is reversed.

**Generic algorithm**
1. Build an adjacency structure where each edge can be consumed (removed) once used — a per-node heap or sorted list works well when a specific tie-breaking order (e.g. lexical) is required.
2. DFS from the designated start node: while the current node still has unused outgoing edges, consume one and recurse into it.
3. Once a node has no outgoing edges left, append it to the result.
4. After the DFS completes, reverse the result — this is the actual edge-order path.

**Python template**
```python
from collections import defaultdict
import heapq

def eulerian_path(edges: list[tuple[str, str]], start: str) -> list[str]:
    graph = defaultdict(list)
    for u, v in edges:
        heapq.heappush(graph[u], v)     # smallest option consumed first

    route = []

    def visit(node: str) -> None:
        while graph[node]:
            next_node = heapq.heappop(graph[node])
            visit(next_node)
        route.append(node)              # only after every outgoing edge is used

    visit(start)
    return route[::-1]
```

**Time complexity** `O(E log E)` when edges need sorted/heap-based tie-breaking; `O(V + E)` if any valid order is acceptable.
**Space complexity** `O(E)` for the consumable adjacency structure and the result.

**Common mistakes**
- Appending a node to the result *before* exhausting its outgoing edges (an ordinary preorder DFS) — this produces an incomplete or invalid path whenever a dead end is reached before all edges are used.
- Forgetting the final reversal — Hierholzer's algorithm builds the path in reverse order by construction, since a node is only recorded once nothing more can be done from it.

**Variations**
- An Eulerian *circuit* (start and end at the same node) exists exactly when every node has equal in-degree and out-degree; an Eulerian *path* (start and end may differ) exists when at most one node has `out-degree - in-degree = 1` (a valid start) and at most one has `in-degree - out-degree = 1` (a valid end).
- When multiple valid orderings exist and a specific one (e.g. lexically smallest) is required, a heap per node (as in the template) enforces the right tie-breaking; when any valid ordering suffices, a plain list/stack is enough and is faster.

**Related patterns**
- `13-graphs` §13.1 DFS / BFS Traversal, which this pattern extends by consuming edges instead of just marking nodes visited.
- `13-graphs` §13.3 Topological Sort, which shares the "process children first, prepend/append this node, and the result needs reversing or comes out backward" structural shape, despite answering a different question (node ordering vs. edge usage).

---

### 14.5 Floyd-Warshall (All-Pairs Shortest Path)

**Recognition clues**
- The problem needs shortest distances between **every pair** of nodes, not just from a single source — running Dijkstra from every node individually would work but is more machinery than necessary.
- The graph is small enough (`V` up to a few hundred) that an `O(V³)` algorithm is acceptable.

**Intuition**
Floyd-Warshall is dynamic programming over "which nodes are allowed to be used as an intermediate stop." Starting from direct edges only, it considers each node `k` in turn as a potential new intermediate stop for *every* pair `(i, j)`: if routing `i -> k -> j` beats the currently-known best `i -> j` distance, that route becomes the new best. After every node has been considered as a potential intermediate, `dist[i][j]` holds the true shortest distance between every pair.

**Generic algorithm**
1. Initialize an `n x n` distance matrix: `0` on the diagonal, each direct edge's weight where one exists, and infinity everywhere else.
2. For each node `k` from `0` to `n - 1` (the newly-allowed intermediate): for every pair `(i, j)`, if `dist[i][k] + dist[k][j] < dist[i][j]`, update `dist[i][j]`.
3. After all `n` values of `k` have been considered, `dist` holds all-pairs shortest distances.

**Python template**
```python
def floyd_warshall(n: int, edges: list[tuple[int, int, int]]) -> list[list[float]]:
    dist = [[float("inf")] * n for _ in range(n)]
    for i in range(n):
        dist[i][i] = 0
    for u, v, weight in edges:
        dist[u][v] = weight
        dist[v][u] = weight     # drop this line for a directed graph

    for k in range(n):                  # k must be the OUTERMOST loop
        for i in range(n):
            for j in range(n):
                if dist[i][k] + dist[k][j] < dist[i][j]:
                    dist[i][j] = dist[i][k] + dist[k][j]

    return dist
```

**Time complexity** `O(V³)`.
**Space complexity** `O(V²)` for the distance matrix.

**Common mistakes**
- Putting `k` anywhere other than the *outermost* loop — the algorithm's correctness depends on every pair `(i, j)` being reconsidered with node `k` as an allowed intermediate before moving on to `k + 1`; nesting `k` inside `i`/`j` breaks that guarantee.
- Forgetting to initialize `dist[i][i] = 0`, which can leave a node's distance to itself incorrectly at infinity.

**Variations**
- Detecting a negative cycle: after running the algorithm, if any `dist[i][i] < 0`, a negative cycle exists that some node can reach.
- Aggregate queries across all pairs (e.g. "which node reaches the fewest others within a threshold distance") read directly off the finished matrix, one row per source node, without any further graph traversal.

**Related patterns**
- [14.2 Bellman-Ford](#142-bellman-ford), whose single-source edge-relaxation idea Floyd-Warshall generalizes to all sources simultaneously via the intermediate-node DP.
- `15-1d-dynamic-programming` / `16-2d-dynamic-programming`, since Floyd-Warshall is itself a DP recurrence over "allowed intermediate nodes," not fundamentally a graph-traversal algorithm.

---

<!-- nav:bottom -->
**◀ Previous:** [Advanced Graphs — Basics](01-basics.md) · **Next ▶:** [Advanced Graphs — Guided Solutions](03-guided-solutions.md)
