[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Advanced Graphs — Practice](04-practice.md) · **Next ▶:** [1D Dynamic Programming — Basics](../15-1d-dynamic-programming/01-basics.md)

## 14. Advanced Graphs

---

### Network Delay Time (LC 743) — Medium

- **Pattern identification:** Dijkstra (§14.1), textbook application.
- **Recognition clues:** "time for a signal to reach all nodes from a source" with weighted edges is a direct single-source shortest-path request.
- **Step-by-step reasoning:** run Dijkstra from the source, computing shortest distance to every node. The answer is the maximum of all shortest distances (the last node to receive the signal); if any node is unreachable, return `-1`.
- **Complexity:** Time `O((V + E) log V)`, Space `O(V + E)`.
- python:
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
            continue
        dist[node] = cost
        for neighbor, weight in graph[node]:
            if neighbor not in dist:
                heapq.heappush(heap, (cost + weight, neighbor))

    return max(dist.values()) if len(dist) == n else -1
```
- Common mistakes: forgetting the `len(dist) == n` check, which catches nodes that were never reached at all (as opposed to nodes reached slowly).
- Alternative approaches: Bellman-Ford also solves this correctly (all weights are non-negative here, so Dijkstra is the better fit), and is worth knowing as a fallback if weights could be negative.

---

### Min Cost to Connect All Points (LC 1584) — Medium

- **Pattern identification:** Minimum Spanning Tree (§14.3), Prim's variant, on a derived complete graph.
- **Recognition clues:** "minimum cost to connect all points" with no single source/destination is the definition of an MST problem.
- **Step-by-step reasoning:** treat every point as a node in a complete graph, with edge weights equal to Manhattan distance between each pair. Run Prim's algorithm: start from any point, repeatedly add the cheapest edge connecting the growing tree to an unconnected point, using a heap to track candidate edges efficiently.
- **Complexity:** Time `O(n² log n)` (or `O(n²)` with an optimized dense-graph Prim's), Space `O(n²)` for edges (or `O(n)` with the optimized version).
- python:
```python
import heapq

def min_cost_connect_points(points: list[list[int]]) -> int:
    n = len(points)
    visited = [False] * n
    min_heap = [(0, 0)]   # (cost, point index)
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
- Common mistakes: using Euclidean distance instead of the required Manhattan distance; forgetting the `visited[u]` check, which can cause a point to be counted (and its cost added) more than once.
- Alternative approaches: Kruskal's, generating and sorting all `O(n²)` pairwise edges first, then applying Union-Find — equally valid, and can be simpler to reason about, though Prim's avoids fully materializing every edge upfront.

---

### Cheapest Flights Within K Stops (LC 787) — Medium

- **Pattern identification:** Bellman-Ford (§14.2), bounded to `K + 1` relaxation rounds.
- **Recognition clues:** a stop-count constraint on an otherwise-standard shortest-path problem is the signature case where plain Dijkstra's greedy finalization is unsafe.
- **Step-by-step reasoning:** run Bellman-Ford-style edge relaxation for exactly `K + 1` rounds (representing at most `K + 1` edges used, i.e. `K` stops). Use a temporary copy of the distance array each round so that a round's updates don't chain together within the same round (which would effectively allow more hops than the round count permits).
- **Complexity:** Time `O(K * E)`, Space `O(V)`.
- python:
```python
def find_cheapest_price(n: int, flights: list[list[int]], src: int, dst: int, k: int) -> int:
    dist = [float("inf")] * n
    dist[src] = 0

    for _ in range(k + 1):
        new_dist = dist[:]
        for u, v, price in flights:
            if dist[u] + price < new_dist[v]:
                new_dist[v] = dist[u] + price
        dist = new_dist

    return dist[dst] if dist[dst] != float("inf") else -1
```
- Common mistakes: updating `dist` in place during a round instead of using a snapshot (`new_dist`), which can incorrectly allow a single round to chain multiple hops together, violating the stop limit.
- Alternative approaches: a modified Dijkstra where the heap state includes the number of stops used (not just node and cost) also works, exploring more states than plain Dijkstra but correctly respecting the constraint.

---

### Path with Maximum Probability (LC 1514) — Medium

- **Pattern identification:** Dijkstra (§14.1), with the "combine" operation changed from addition to multiplication and the heap ordered to surface the *largest* accumulated value first.
- **Recognition clues:** "maximize the product of edge probabilities along a path" is a shortest-path-shaped problem where the objective is a running product instead of a running sum, and "best" means largest instead of smallest.
- **Step-by-step reasoning:** since every probability is between 0 and 1, multiplying more of them together can only ever shrink the running product — so the "cheapest so far" idea flips to "most probable so far," and a *max*-heap (via negation) replaces the usual min-heap. Otherwise the algorithm is identical to Dijkstra: pop the currently most-probable node, skip it if a better probability to it was already found, and relax each neighbor by multiplying in the edge's probability.
- **Complexity:** Time `O((V + E) log V)`, Space `O(V + E)`.
- python:
```python
import heapq
from collections import defaultdict

def max_probability(n: int, edges: list[list[int]], succ_prob: list[float], start: int, end: int) -> float:
    graph = defaultdict(list)
    for (u, v), p in zip(edges, succ_prob):
        graph[u].append((v, p))
        graph[v].append((u, p))

    best_prob = [0.0] * n
    best_prob[start] = 1.0
    heap = [(-1.0, start)]      # negate: min-heap acts as a max-heap on probability

    while heap:
        neg_p, node = heapq.heappop(heap)
        p = -neg_p
        if node == end:
            return p
        if p < best_prob[node]:
            continue             # stale entry: a better probability was already found

        for neighbor, edge_p in graph[node]:
            new_p = p * edge_p
            if new_p > best_prob[neighbor]:
                best_prob[neighbor] = new_p
                heapq.heappush(heap, (-new_p, neighbor))

    return 0.0
```
- Common mistakes: pushing `(p, node)` without negation, which turns the min-heap into exactly the wrong-direction search (surfacing the *least* probable path first); using `<=`/`>=` inconsistently in the stale-entry check, which can cause a correct entry to be skipped as though it were stale.
- Alternative approaches: Bellman-Ford-style relaxation (multiplying instead of adding, repeated enough rounds) also works, but is slower than the heap-based approach for graphs without negative-equivalent (i.e. probability-inflating) edges.

---

### Number of Ways to Arrive at Destination (LC 1976) — Medium

- **Pattern identification:** Dijkstra (§14.1), with the algorithm's state extended to also count the number of distinct shortest paths reaching each node, not just the shortest distance itself.
- **Recognition clues:** "how many *different* shortest paths exist" (not just the shortest distance) needs Dijkstra's usual relaxation step to also track a per-node path count, updated differently depending on whether a new path *beats* or merely *ties* the current best.
- **Step-by-step reasoning:** run Dijkstra as usual, but alongside `dist[node]` also maintain `ways[node]`. When relaxing an edge to `neighbor` finds a strictly *better* distance, overwrite `ways[neighbor]` with `ways[node]` (previous ways are no longer relevant — a strictly shorter path was just found). When it finds a distance that *ties* the current best, add `ways[node]` to `ways[neighbor]` instead (this is another, equally-short way to arrive there).
- **Complexity:** Time `O((V + E) log V)`, Space `O(V + E)`.
- python:
```python
import heapq
from collections import defaultdict

def count_paths(n: int, roads: list[list[int]]) -> int:
    MOD = 10**9 + 7
    graph = defaultdict(list)
    for u, v, w in roads:
        graph[u].append((v, w))
        graph[v].append((u, w))

    dist = [float("inf")] * n
    ways = [0] * n
    dist[0], ways[0] = 0, 1
    heap = [(0, 0)]

    while heap:
        d, node = heapq.heappop(heap)
        if d > dist[node]:
            continue
        for neighbor, w in graph[node]:
            new_dist = d + w
            if new_dist < dist[neighbor]:
                dist[neighbor] = new_dist
                ways[neighbor] = ways[node]              # strictly better: replace
                heapq.heappush(heap, (new_dist, neighbor))
            elif new_dist == dist[neighbor]:
                ways[neighbor] = (ways[neighbor] + ways[node]) % MOD   # tie: accumulate

    return ways[n - 1] % MOD
```
- Common mistakes: always adding to `ways[neighbor]` instead of distinguishing "strictly better" (overwrite) from "exactly tied" (accumulate) — treating every relaxation as an accumulation double-counts paths that arrive via a since-outdated, no-longer-shortest route; forgetting the modulo, since path counts can grow very large on bigger graphs.
- Alternative approaches: none structurally different — this is standard Dijkstra with one extra piece of state carried alongside distance, the same technique used whenever a shortest-path problem also asks "how many" or "which."

---

### Find the City With the Smallest Number of Neighbors at a Threshold Distance (LC 1334) — Medium

- **Pattern identification:** Floyd-Warshall (§14.5), all-pairs shortest paths, followed by a per-row aggregate query.
- **Recognition clues:** needing shortest distances between *every* pair of cities (not from one source) on a small graph is exactly Floyd-Warshall's use case, and the problem's small constraints (`n` up to 100) make its `O(n³)` cost acceptable.
- **Step-by-step reasoning:** run Floyd-Warshall to compute the full all-pairs distance matrix. Then, for each city, count how many *other* cities are reachable within the given threshold by scanning that city's row in the finished matrix. The answer is the city with the fewest such reachable neighbors — on a tie, the problem asks for the *largest* city index, which falls out naturally by using `<=` (not `<`) when comparing counts, so a later tie overwrites an earlier one.
- **Complexity:** Time `O(n³)` for Floyd-Warshall (dominates the `O(n²)` final scan), Space `O(n²)`.
- python:
```python
def find_the_city(n: int, edges: list[list[int]], distance_threshold: int) -> int:
    dist = [[float("inf")] * n for _ in range(n)]
    for i in range(n):
        dist[i][i] = 0
    for u, v, w in edges:
        dist[u][v] = w
        dist[v][u] = w

    for k in range(n):
        for i in range(n):
            for j in range(n):
                if dist[i][k] + dist[k][j] < dist[i][j]:
                    dist[i][j] = dist[i][k] + dist[k][j]

    best_city, best_count = -1, float("inf")
    for i in range(n):
        count = sum(1 for j in range(n) if i != j and dist[i][j] <= distance_threshold)
        if count <= best_count:              # <=, not <, so ties favor the larger index
            best_count = count
            best_city = i

    return best_city
```
- Common mistakes: using `<` instead of `<=` in the final tie-breaking comparison, which returns the *smallest* qualifying city index instead of the largest the problem requires; running Dijkstra from every node individually instead of Floyd-Warshall — a valid `O(V(V+E)log V)` alternative, but more code for a graph small enough that Floyd-Warshall's simplicity wins.
- Alternative approaches: Dijkstra run once per node (`13-graphs`-style repeated single-source search) computes the same all-pairs matrix and can be faster on sparse graphs with many nodes, but Floyd-Warshall's three-line nested loop is simpler to write correctly under time pressure for the small `n` this problem guarantees.

---

### Swim in Rising Water (LC 778) — Hard

- **Pattern identification:** Dijkstra-style minimax path (§14.1, generalized combine operation).
- **Recognition clues:** "minimum time such that a path exists using only cells with elevation up to that time" is minimizing the *maximum* elevation along a path, not a summed cost — a minimax variant of shortest path.
- **Step-by-step reasoning:** use a heap ordered by "the maximum elevation encountered so far on this path." Starting from `(0, 0)`, always expand the path with the smallest such running maximum next; when a neighbor is visited, its path cost is `max(current path max, neighbor's own elevation)`. The first time the destination is popped, its associated value is the answer.
- **Complexity:** Time `O(n² log n)` for an `n x n` grid, Space `O(n²)`.
- python:
```python
import heapq

def swim_in_water(grid: list[list[int]]) -> int:
    n = len(grid)
    visited = [[False] * n for _ in range(n)]
    heap = [(grid[0][0], 0, 0)]   # (max elevation on path so far, row, col)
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
- Common mistakes: summing elevations instead of taking their running maximum, which solves a different (incorrect) problem; forgetting to mark cells visited at push time, which can push duplicate states.
- Alternative approaches: binary search on the answer (`05-binary-search` §5.2) combined with a feasibility BFS/DFS ("can we reach the destination using only cells `<= T`?") also solves this in `O(n² log n)`, and is a natural alternative framing.

---

### Alien Dictionary (LC 269) — Hard

- **Pattern identification:** `13-graphs` §13.3 Topological Sort, applied to a graph that first has to be *derived* from indirect evidence rather than given directly.
- **Recognition clues:** "find a valid character ordering consistent with this lexically-sorted word list" has no explicit edges anywhere in the input — the ordering constraints have to be inferred from how adjacent words in the list differ.
- **Step-by-step reasoning:** register every character that appears anywhere in the input as a node (even ones with no discovered ordering constraints, since they still need to appear somewhere in the output). Compare each pair of adjacent words: the first position where they differ establishes exactly one edge (that character precedes the other); stop comparing that pair right there, since anything after the first difference is irrelevant to ordering. If one word is a longer version of the next with no differing character found, that's an immediate contradiction (a valid alphabet can never make a word come before its own prefix). With the graph built, run Kahn's algorithm exactly as in ordinary topological sort; if every character gets processed, the result is a valid alphabet, otherwise a cycle in the discovered constraints makes no valid ordering possible.
- **Complexity:** Time `O(C)` where `C` is the total number of characters across all words (each adjacent pair contributes at most one edge), Space `O(1)` for a bounded alphabet.
- python:
```python
from collections import defaultdict, deque

def alien_order(words: list[str]) -> str:
    graph = defaultdict(set)
    in_degree = {c: 0 for word in words for c in word}

    for w1, w2 in zip(words, words[1:]):
        min_len = min(len(w1), len(w2))
        if w1[:min_len] == w2[:min_len] and len(w1) > len(w2):
            return ""                          # longer word can't precede its own prefix
        for c1, c2 in zip(w1, w2):
            if c1 != c2:
                if c2 not in graph[c1]:
                    graph[c1].add(c2)
                    in_degree[c2] += 1
                break                            # only the first difference matters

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
- Common mistakes: comparing every pair of words instead of only *adjacent* ones in the sorted list, which can manufacture ordering constraints that don't actually follow from the input; forgetting the "longer word before its own prefix" contradiction check, which silently accepts an impossible input as if it were valid; continuing to compare characters past the first difference between two words, which can introduce incorrect edges (only the first differing character is a real constraint — anything after it could differ for reasons unrelated to alphabet order).
- Alternative approaches: DFS-based topological sort (mark each node's state as unvisited/in-progress/done, flag a cycle the moment an in-progress node is revisited, then reverse the postorder result) works equally well as the graph-construction step is unchanged.

---

### Reconstruct Itinerary (LC 332) — Hard

- **Pattern identification:** Eulerian Path (Hierholzer's Algorithm) (§14.4), with greedy lexical tie-breaking.
- **Recognition clues:** "use every ticket exactly once" (not every node) is the defining signature of an Eulerian path problem, distinct from ordinary node-visiting traversal.
- **Step-by-step reasoning:** build an adjacency list sorted lexically per departure airport (using a min-heap or pre-sorted list, so the smallest lexical option is always tried first). Perform a DFS that consumes an edge (ticket) each time it's used, and — critically — appends the current airport to the result only *after* all of its outgoing edges have been fully explored (Hierholzer's algorithm), then reverses the final result. This "add after full exploration, then reverse" step correctly handles dead-ends by placing them earlier in the final path rather than getting stuck.
- **Complexity:** Time `O(E log E)` for sorting/heap operations across all tickets, Space `O(E)`.
- python:
```python
from collections import defaultdict
import heapq

def find_itinerary(tickets: list[list[str]]) -> list[str]:
    graph = defaultdict(list)
    for src, dst in tickets:
        heapq.heappush(graph[src], dst)

    route = []

    def visit(airport: str) -> None:
        while graph[airport]:
            next_airport = heapq.heappop(graph[airport])
            visit(next_airport)
        route.append(airport)     # add only after exhausting this airport's tickets

    visit("JFK")
    return route[::-1]
```
- Common mistakes: appending to the route *before* fully exploring an airport's remaining tickets (a plain preorder DFS), which fails to produce a valid Eulerian path whenever a dead end is encountered before all tickets are used; forgetting to reverse the final result, since Hierholzer's algorithm naturally builds the path backward.
- Alternative approaches: a plain backtracking DFS that tries lexically smallest options first and backtracks on dead ends also works, but can be far slower (`O((E)!)` worst case) than Hierholzer's algorithm, which guarantees linear-in-edges performance.

---

<!-- nav:bottom -->
**◀ Previous:** [Advanced Graphs — Practice](04-practice.md) · **Next ▶:** [1D Dynamic Programming — Basics](../15-1d-dynamic-programming/01-basics.md)
