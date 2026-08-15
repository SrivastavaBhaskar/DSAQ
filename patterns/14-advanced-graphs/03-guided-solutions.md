[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Advanced Graphs — Pattern](02-pattern.md) · **Next ▶:** [Advanced Graphs — Practice](04-practice.md)

## 14. Advanced Graphs

Each entry below ends with a short **Sketch** — enough code to see the shape of the idea, not a full annotated walkthrough (that's what `05-practice-solutions.md` is for).

---

### Network Delay Time (LC 743)

- **Why this problem matters:** it's the direct, textbook application of Dijkstra's algorithm — the problem statement almost literally describes "shortest path from one source to all nodes."
- **Which new idea it introduces:** applying the Dijkstra template end-to-end, and interpreting "time for a signal to reach all nodes" as "the maximum of all shortest distances from the source."
- **What to focus on while reading the solution:** notice the final answer requires checking that *every* node was reached at all (if any distance remains infinity, some node is unreachable, and the answer is `-1`).
- **Key takeaway:** once you recognize a problem as "shortest paths from one source," the Dijkstra template is close to a direct copy-paste — the real work is in correctly modeling the graph and the final aggregation step.
- **Common mistakes:** forgetting to check for unreachable nodes at the end, which would otherwise return an infinite or nonsensical "maximum delay."
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
import heapq
from collections import defaultdict

def network_delay_time(times: list[list[int]], n: int, k: int) -> int:
    graph = defaultdict(list)
    for u, v, w in times:
        graph[u].append((v, w))

    dist = {}
    heap = [(0, k)]

    while heap:
        cost, node = heapq.heappop(heap)
        if node in dist:
            continue                       # stale entry: already finalized more cheaply
        dist[node] = cost
        for neighbor, weight in graph[node]:
            if neighbor not in dist:
                heapq.heappush(heap, (cost + weight, neighbor))

    return max(dist.values()) if len(dist) == n else -1
```

---

### Min Cost to Connect All Points (LC 1584)

- **Why this problem matters:** it's the introductory Minimum Spanning Tree problem, and shows how to derive a graph (all pairwise Manhattan distances) from raw geometric input before applying a standard MST algorithm.
- **Which new idea it introduces:** generating the graph itself — since any point can connect to any other, the "edges" aren't given, they're every pairwise distance, an `O(n²)` set of candidate edges before MST logic even begins.
- **What to focus on while reading the solution:** compare Prim's approach (grow a tree from one point, always adding the nearest unconnected point, without ever needing to materialize all `O(n²)` edges explicitly upfront if implemented with a heap) against Kruskal's (materialize and sort all edges first) — for dense graphs like this one, Prim's is often more efficient.
- **Key takeaway:** not every graph problem hands you an adjacency list — sometimes deriving the graph (here, a complete graph of pairwise distances) is the first real step.
- **Common mistakes:** using Euclidean distance instead of the Manhattan distance the problem specifically requires; building all `O(n²)` edges explicitly and sorting them (`O(n² log n)`, viable for this problem's constraints) without realizing Prim's can avoid full materialization for a better constant factor.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
import heapq

def min_cost_connect_points(points: list[list[int]]) -> int:
    n = len(points)
    visited = [False] * n
    min_heap = [(0, 0)]      # (cost, point index)
    total_cost = 0
    edges_used = 0

    while edges_used < n:
        cost, u = heapq.heappop(min_heap)
        if visited[u]:
            continue
        visited[u] = True
        total_cost += cost
        edges_used += 1

        for v in range(n):
            if not visited[v]:
                dist = abs(points[u][0] - points[v][0]) + abs(points[u][1] - points[v][1])
                heapq.heappush(min_heap, (dist, v))

    return total_cost
```

---

### Cheapest Flights Within K Stops (LC 787)

- **Why this problem matters:** it shows a scenario where plain Dijkstra needs modification — the "K stops" constraint means the cheapest overall path might not be the one Dijkstra would greedily find first, since a path using more (but valid) stops could still be needed.
- **Which new idea it introduces:** using a Bellman-Ford-style relaxation, bounded to exactly `K + 1` rounds, since Dijkstra's "never revisit a finalized node" assumption breaks when a path constraint (stop count) limits which routes are actually usable.
- **What to focus on while reading the solution:** notice why a plain Dijkstra (which finalizes the cheapest cost to each node the first time it's popped) can miss a valid answer here — the cheapest *unconstrained* path might use too many stops, requiring the algorithm to still consider more expensive but stop-limited alternatives.
- **Key takeaway:** when a shortest-path problem has an extra constraint beyond "minimize total weight" (like a maximum number of edges used), plain Dijkstra's greedy finalization can be unsafe — a bounded Bellman-Ford-style relaxation (or Dijkstra with state expanded to include the constraint) is the safer tool.
- **Common mistakes:** using plain Dijkstra and finalizing distances too early, which can produce a cheaper-but-infeasible path that actually requires too many stops.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def find_cheapest_price(n: int, flights: list[list[int]], src: int, dst: int, k: int) -> int:
    dist = [float("inf")] * n
    dist[src] = 0

    for _ in range(k + 1):
        new_dist = dist[:]                       # snapshot: this round's updates don't chain
        for u, v, price in flights:
            if dist[u] + price < new_dist[v]:
                new_dist[v] = dist[u] + price
        dist = new_dist

    return dist[dst] if dist[dst] != float("inf") else -1
```

---

### Swim in Rising Water (LC 778)

- **Why this problem matters:** it reframes "minimum time to reach the destination" as a minimax path problem — minimize the *maximum* elevation encountered along the path, not the sum of elevations — solved with a Dijkstra-like heap approach.
- **Which new idea it introduces:** replacing the usual "running sum of edge weights" with "running maximum of cell elevations visited so far," and popping from the heap by that running maximum instead of a running total.
- **What to focus on while reading the solution:** notice the algorithm's structure is nearly identical to Dijkstra's — only the "combine" operation changes, from addition to `max()`. This is a good example of how the *shape* of Dijkstra generalizes beyond literal shortest-path-by-sum problems.
- **Key takeaway:** Dijkstra's core idea — always expand the frontier's currently-best option next via a heap — generalizes to any "combine costs along a path" operation that's monotonic, not just addition; recognizing this lets you adapt the template rather than treating it as rigid.
- **Common mistakes:** trying to use plain BFS or DFS with a fixed "can we reach the end by time T" check repeated for every possible T (a valid, if slower, binary-search-based alternative — see `05-binary-search` §5.2) without recognizing the more direct heap-based minimax approach.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
import heapq

def swim_in_water(grid: list[list[int]]) -> int:
    n = len(grid)
    visited = [[False] * n for _ in range(n)]
    heap = [(grid[0][0], 0, 0)]      # (max elevation on path so far, row, col)
    visited[0][0] = True

    while heap:
        elevation, r, c = heapq.heappop(heap)
        if (r, c) == (n - 1, n - 1):
            return elevation

        for dr, dc in [(-1, 0), (1, 0), (0, -1), (0, 1)]:
            nr, nc = r + dr, c + dc
            if 0 <= nr < n and 0 <= nc < n and not visited[nr][nc]:
                visited[nr][nc] = True
                heapq.heappush(heap, (max(elevation, grid[nr][nc]), nr, nc))

    return -1
```

---

### Alien Dictionary (LC 269)

- **Why this problem matters:** it's a capstone problem that requires *constructing* a graph from indirect evidence (word ordering) before a standard topological sort can be applied.
- **Which new idea it introduces:** deriving edges by comparing adjacent words in the given (alien-sorted) list — the first differing letter between two adjacent words establishes exactly one ordering constraint (that letter comes before the corresponding letter in the next word).
- **What to focus on while reading the solution:** notice the care needed around edge cases: a word that's a *longer* version of the previous word with no differing letter found is fine, but a *shorter* word appearing right after a longer word sharing the same prefix is impossible in any valid alphabet ordering, and must be detected explicitly.
- **Key takeaway:** some graph problems aren't handed a graph at all — the real skill is recognizing what "edge" means from indirect information (here, adjacent-word comparisons), before any standard algorithm (`13-graphs` §13.3 topological sort) can be applied.
- **Common mistakes:** comparing every pair of words instead of only adjacent ones in the sorted list (unnecessary and can introduce incorrect constraints); forgetting to also include every letter that appears anywhere in the input as a node, even ones with no established ordering constraints relative to others.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
from collections import defaultdict, deque

def alien_order(words: list[str]) -> str:
    graph = defaultdict(set)
    in_degree = {c: 0 for word in words for c in word}

    for w1, w2 in zip(words, words[1:]):
        min_len = min(len(w1), len(w2))
        if w1[:min_len] == w2[:min_len] and len(w1) > len(w2):
            return ""                     # longer word can't precede its own prefix
        for c1, c2 in zip(w1, w2):
            if c1 != c2:
                if c2 not in graph[c1]:
                    graph[c1].add(c2)
                    in_degree[c2] += 1
                break

    queue = deque(c for c in in_degree if in_degree[c] == 0)
    order = []
    while queue:
        c = queue.popleft()
        order.append(c)
        for neighbor in graph[c]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)

    return "".join(order) if len(order) == len(in_degree) else ""
```

---

<!-- nav:bottom -->
**◀ Previous:** [Advanced Graphs — Pattern](02-pattern.md) · **Next ▶:** [Advanced Graphs — Practice](04-practice.md)
