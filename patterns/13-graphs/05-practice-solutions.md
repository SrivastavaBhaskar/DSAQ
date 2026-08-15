[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Graphs — Practice](04-practice.md) · **Next ▶:** [Advanced Graphs — Basics](../14-advanced-graphs/01-basics.md)

## 13. Graphs

---

### Number of Islands (LC 200) — Medium

- **Pattern identification:** DFS / BFS Traversal (§13.1), connected-component counting via flood fill.
- **Recognition clues:** "count connected regions of land in a grid" is the textbook connected-components question, with the grid acting as an implicit graph (cell adjacency = edges).
- **Step-by-step reasoning:** scan every cell; whenever an unvisited land cell (`"1"`) is found, it's the start of a *new* island — run a DFS (or BFS) from it, marking every reachable land cell visited, and increment the island count. Cells already visited (or water) are skipped by the outer scan, since they were already consumed by an earlier traversal or were never land to begin with.
- **Complexity:** Time `O(rows * cols)`, Space `O(rows * cols)` for the visited set (or recursion stack).
- python:
```python
def num_islands(grid: list[list[str]]) -> int:
    rows, cols = len(grid), len(grid[0])
    visited = set()

    def dfs(r: int, c: int) -> None:
        if (r < 0 or r >= rows or c < 0 or c >= cols
                or grid[r][c] == "0" or (r, c) in visited):
            return
        visited.add((r, c))
        for dr, dc in [(-1, 0), (1, 0), (0, -1), (0, 1)]:
            dfs(r + dr, c + dc)

    islands = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == "1" and (r, c) not in visited:
                dfs(r, c)
                islands += 1

    return islands
```
- Common mistakes: mutating the grid in place (e.g. setting visited cells to `"0"`) without realizing this also works fine here but silently changes the input — using a separate `visited` set is safer when the grid shouldn't be modified; forgetting the bounds/water/visited check at the *top* of the recursive call, which is what makes the recursion terminate correctly on every branch.
- Alternative approaches: Union-Find (§13.2), unioning each land cell with its land neighbors as the grid is scanned, then counting distinct roots among land cells — equally valid, and often preferred when islands need to be merged incrementally (e.g. cells being added over time) rather than counted from a static grid.

---

### Clone Graph (LC 133) — Medium

- **Pattern identification:** DFS / BFS Traversal (§13.1), combined with a hash map from original node identity to its copy.
- **Recognition clues:** "deep copy a connected graph" (which may contain cycles) needs both a way to avoid infinite recursion on a cycle and a way to avoid creating duplicate copies of the same node reached via different paths — a single `old_to_new` map solves both.
- **Step-by-step reasoning:** recursively clone starting from the given node. Before cloning a node, check whether it's already in `old_to_new`; if so, return the existing copy immediately (this is both the cycle-breaker and the "don't duplicate" memoization). Otherwise, create a new copy, register it in the map *before* recursing into neighbors (so a cycle back to this node finds the in-progress copy instead of recursing again), then populate the copy's neighbor list by recursively cloning each original neighbor.
- **Complexity:** Time `O(V + E)`, Space `O(V)` for the map (plus recursion depth).
- python:
```python
class Node:
    def __init__(self, val: int = 0, neighbors: list["Node"] | None = None):
        self.val = val
        self.neighbors = neighbors if neighbors is not None else []

def clone_graph(node: "Node | None") -> "Node | None":
    if node is None:
        return None

    old_to_new: dict[Node, Node] = {}

    def dfs(n: Node) -> Node:
        if n in old_to_new:
            return old_to_new[n]
        copy = Node(n.val)
        old_to_new[n] = copy
        for neighbor in n.neighbors:
            copy.neighbors.append(dfs(neighbor))
        return copy

    return dfs(node)
```
- Common mistakes: registering the new copy in `old_to_new` *after* recursing into its neighbors instead of before, which reintroduces infinite recursion the moment a cycle leads back to a node still being processed; using a plain `visited` set instead of a map, leaving no way to actually retrieve and reuse an already-created copy.
- Alternative approaches: an iterative BFS version (using a queue instead of recursion) works identically and avoids Python's recursion limit on very large graphs, at the cost of slightly more bookkeeping code.

---

### Course Schedule (LC 207) — Medium

- **Pattern identification:** Topological Sort (Kahn's) (§13.3), used purely for cycle detection rather than to produce an ordering.
- **Recognition clues:** "can all courses be finished" given prerequisite pairs is "does this directed dependency graph contain a cycle" — if it does, some course would depend on itself transitively and could never be scheduled.
- **Step-by-step reasoning:** build the graph so an edge from a prerequisite to the course it unlocks, and compute each course's in-degree (number of unmet prerequisites). Run Kahn's algorithm: repeatedly process courses with zero remaining prerequisites, decrementing the in-degree of whatever they unlock. If every course eventually gets processed, no cycle exists and all courses are completable; if some remain stuck at a nonzero in-degree, they're part of a cycle.
- **Complexity:** Time `O(V + E)`, Space `O(V + E)`.
- python:
```python
from collections import deque, defaultdict

def can_finish(num_courses: int, prerequisites: list[list[int]]) -> bool:
    graph = defaultdict(list)
    in_degree = [0] * num_courses

    for course, prereq in prerequisites:
        graph[prereq].append(course)
        in_degree[course] += 1

    queue = deque(c for c in range(num_courses) if in_degree[c] == 0)
    processed = 0

    while queue:
        node = queue.popleft()
        processed += 1
        for neighbor in graph[node]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)

    return processed == num_courses
```
- Common mistakes: building the edge in the wrong direction (course → prereq instead of prereq → course), which inverts what "in-degree zero" means and breaks the algorithm; trying to detect the cycle with a simple DFS `visited` set without also tracking the *current recursion path* (a node revisited from a completely different, already-finished branch is not a cycle — only revisiting a node still on the active path is).
- Alternative approaches: DFS-based cycle detection, tracking each node's state as unvisited/in-progress/done and flagging a cycle the moment an in-progress node is revisited — equally valid, and the more natural choice if a DFS is already being used elsewhere in the solution.

---

### Rotting Oranges (LC 994) — Medium

- **Pattern identification:** DFS / BFS Traversal (§13.1), multi-source BFS.
- **Recognition clues:** "minutes until rot spreads everywhere it can" from multiple starting points simultaneously is the defining multi-source BFS setup.
- **Step-by-step reasoning:** seed the queue with every initially rotten orange's position (all at minute 0), and count fresh oranges. BFS outward level by level, rotting fresh neighbors and decrementing the fresh count; each level processed corresponds to one minute elapsed. If fresh oranges remain after the BFS exhausts, return `-1`.
- **Complexity:** Time `O(rows * cols)`, Space `O(rows * cols)`.
- python:
```python
from collections import deque

def oranges_rotting(grid: list[list[int]]) -> int:
    rows, cols = len(grid), len(grid[0])
    queue = deque()
    fresh = 0

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 2:
                queue.append((r, c))
            elif grid[r][c] == 1:
                fresh += 1

    minutes = 0
    directions = [(-1, 0), (1, 0), (0, -1), (0, 1)]

    while queue and fresh > 0:
        minutes += 1
        for _ in range(len(queue)):
            r, c = queue.popleft()
            for dr, dc in directions:
                nr, nc = r + dr, c + dc
                if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
                    grid[nr][nc] = 2
                    fresh -= 1
                    queue.append((nr, nc))

    return minutes if fresh == 0 else -1
```
- Common mistakes: incrementing `minutes` even on iterations where nothing new rots (guard with `fresh > 0` and only increment inside the loop that actually processes a level); forgetting to seed the queue with *all* initially rotten oranges, not just the first one found.
- Alternative approaches: running a separate BFS from each rotten orange and taking the minimum time per fresh cell is correct but far slower (`O(rotten * cells)`) than seeding one multi-source BFS.

---

### Pacific Atlantic Water Flow (LC 417) — Medium

- **Pattern identification:** DFS / BFS Traversal (§13.1), reversed multi-source search from both targets.
- **Recognition clues:** "reachable from two different targets" with a large grid rules out per-cell reachability checks (`O(cells²)`); reversing the search direction from each ocean's border is the standard fix.
- **Step-by-step reasoning:** run one DFS/BFS from every cell adjacent to the Pacific border, moving to neighbors with height `>=` the current cell (reverse of natural downhill flow), marking a `pacific_reachable` set. Do the same from the Atlantic border into an `atlantic_reachable` set. The answer is every cell present in both sets.
- **Complexity:** Time `O(rows * cols)`, Space `O(rows * cols)`.
- python:
```python
def pacific_atlantic(heights: list[list[int]]) -> list[list[int]]:
    rows, cols = len(heights), len(heights[0])

    def bfs(starts: set[tuple[int, int]]) -> set[tuple[int, int]]:
        visited = set(starts)
        queue = list(starts)
        while queue:
            r, c = queue.pop()
            for dr, dc in [(-1, 0), (1, 0), (0, -1), (0, 1)]:
                nr, nc = r + dr, c + dc
                if (
                    0 <= nr < rows and 0 <= nc < cols
                    and (nr, nc) not in visited
                    and heights[nr][nc] >= heights[r][c]     # reverse flow: uphill or equal
                ):
                    visited.add((nr, nc))
                    queue.append((nr, nc))
        return visited

    pacific_starts = {(0, c) for c in range(cols)} | {(r, 0) for r in range(rows)}
    atlantic_starts = {(rows - 1, c) for c in range(cols)} | {(r, cols - 1) for r in range(rows)}

    pacific_reachable = bfs(pacific_starts)
    atlantic_reachable = bfs(atlantic_starts)

    return [list(cell) for cell in pacific_reachable & atlantic_reachable]
```
- Common mistakes: running the traversal in the natural downhill direction from every individual cell (correct but far too slow); getting the direction of the height comparison backward (it should allow moving to a neighbor with height `>=` current, since we're simulating "could water have flowed from there to here").
- Alternative approaches: DFS (recursive) instead of BFS works identically; the key insight (reverse from both targets, intersect) is the same regardless of traversal style.

---

### Course Schedule II (LC 210) — Medium

- **Pattern identification:** Topological Sort (Kahn's) (§13.3), returning the order instead of just detecting a cycle.
- **Recognition clues:** "return a valid course ordering, or empty if impossible" is literally the definition of topological sort's output.
- **Step-by-step reasoning:** build the graph from prerequisite pairs (prerequisite → course), compute in-degrees, and run Kahn's algorithm, collecting the processed order. If the final order doesn't include every course, a cycle exists and the answer is empty.
- **Complexity:** Time `O(V + E)`, Space `O(V + E)`.
- python:
```python
from collections import deque, defaultdict

def find_order(num_courses: int, prerequisites: list[list[int]]) -> list[int]:
    graph = defaultdict(list)
    in_degree = [0] * num_courses

    for course, prereq in prerequisites:
        graph[prereq].append(course)
        in_degree[course] += 1

    queue = deque([c for c in range(num_courses) if in_degree[c] == 0])
    order = []

    while queue:
        node = queue.popleft()
        order.append(node)
        for neighbor in graph[node]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)

    return order if len(order) == num_courses else []
```
- Common mistakes: reversing the edge direction (course → prereq instead of prereq → course), which inverts the meaning of in-degree and produces an invalid or reversed ordering.
- Alternative approaches: DFS-based topological sort (postorder, then reverse) works equally well and is a common alternative worth knowing.

---

### Redundant Connection (LC 684) — Medium

- **Pattern identification:** Union-Find (Disjoint Set) (§13.2), cycle detection while building incrementally.
- **Recognition clues:** "find the edge that creates a cycle" while processing edges one at a time is the textbook Union-Find use case — `union` returning "already connected" directly identifies the redundant edge.
- **Step-by-step reasoning:** process edges in the given order, calling `union` on each pair. The first edge whose `union` call fails (both endpoints already share a root) is exactly the redundant edge — it's the one that would create a cycle.
- **Complexity:** Time `O(n * α(n))` (effectively `O(n)`), Space `O(n)`.
- python:
```python
def find_redundant_connection(edges: list[list[int]]) -> list[int]:
    n = len(edges)
    parent = list(range(n + 1))
    rank = [0] * (n + 1)

    def find(x: int) -> int:
        if parent[x] != x:
            parent[x] = find(parent[x])
        return parent[x]

    def union(x: int, y: int) -> bool:
        root_x, root_y = find(x), find(y)
        if root_x == root_y:
            return False
        if rank[root_x] < rank[root_y]:
            root_x, root_y = root_y, root_x
        parent[root_y] = root_x
        if rank[root_x] == rank[root_y]:
            rank[root_x] += 1
        return True

    for u, v in edges:
        if not union(u, v):
            return [u, v]

    return []
```
- Common mistakes: using plain DFS/BFS to detect the cycle after processing all edges (works, but requires rebuilding and re-scanning the graph, whereas Union-Find identifies the exact offending edge inline as edges are added); forgetting path compression/union by rank, which is fine for correctness here but slower for larger inputs.
- Alternative approaches: DFS-based cycle detection (adding edges one at a time and checking for a cycle via DFS after each addition) works but is `O(n²)` in the worst case, versus Union-Find's near-linear time.

---

### Number of Connected Components in an Undirected Graph (LC 323) — Medium

- **Pattern identification:** Union-Find (Disjoint Set) (§13.2), the direct "count components" variation.
- **Recognition clues:** "count connected components" from a raw edge list (not an adjacency list, and no traversal seeding needed) is the signature Union-Find counting setup: start with every node in its own component, and merge as edges are processed.
- **Step-by-step reasoning:** initialize a component counter at `n` (every node starts isolated). Process each edge with `union`; every time `union` *successfully* merges two previously-separate components (returns `True`), decrement the counter — a successful merge means two components became one. Edges connecting nodes already in the same component don't change the count.
- **Complexity:** Time `O(n + m * α(n))` ≈ `O(n + m)` where `m` is the number of edges, Space `O(n)`.
- python:
```python
def count_components(n: int, edges: list[list[int]]) -> int:
    parent = list(range(n))
    rank = [0] * n

    def find(x: int) -> int:
        if parent[x] != x:
            parent[x] = find(parent[x])
        return parent[x]

    def union(x: int, y: int) -> bool:
        root_x, root_y = find(x), find(y)
        if root_x == root_y:
            return False
        if rank[root_x] < rank[root_y]:
            root_x, root_y = root_y, root_x
        parent[root_y] = root_x
        if rank[root_x] == rank[root_y]:
            rank[root_x] += 1
        return True

    components = n
    for u, v in edges:
        if union(u, v):
            components -= 1

    return components
```
- Common mistakes: decrementing the component count unconditionally for every edge instead of only when `union` actually merges two distinct components — an edge between two nodes already in the same component doesn't reduce the count, and counting it anyway undercounts the result; recomputing connectivity with a full DFS/BFS per query instead of incrementally maintaining the count as edges are unioned.
- Alternative approaches: plain DFS/BFS over the adjacency list, counting how many traversals are needed to cover every node (the same "loop and traverse from unvisited nodes" shape as Number of Islands) — equally valid for a static edge list, though Union-Find is the more natural fit when edges arrive incrementally.

---

### Graph Valid Tree (LC 261) — Medium

- **Pattern identification:** Union-Find (Disjoint Set) (§13.2), combined with the structural edge-count fact that defines a tree.
- **Recognition clues:** "is this a valid tree" for an undirected graph reduces to two independent conditions that must both hold: exactly `n - 1` edges (a tree's defining edge count), and no cycles among them (equivalently: every `union` call must succeed).
- **Step-by-step reasoning:** first check the edge count — a connected, acyclic graph on `n` nodes has exactly `n - 1` edges; anything else (too few edges means disconnected, too many means a cycle) can be rejected immediately without even touching Union-Find. With that check passed, process every edge with `union`; if any `union` call fails (both endpoints already share a root), a cycle exists and the graph isn't a tree. If every edge unions successfully and the count was exactly right, the graph is both cycle-free and, given the edge count, guaranteed fully connected.
- **Complexity:** Time `O(n * α(n))` ≈ `O(n)`, Space `O(n)`.
- python:
```python
def valid_tree(n: int, edges: list[list[int]]) -> bool:
    if len(edges) != n - 1:
        return False              # wrong edge count: disconnected or contains a cycle

    parent = list(range(n))
    rank = [0] * n

    def find(x: int) -> int:
        if parent[x] != x:
            parent[x] = find(parent[x])
        return parent[x]

    def union(x: int, y: int) -> bool:
        root_x, root_y = find(x), find(y)
        if root_x == root_y:
            return False
        if rank[root_x] < rank[root_y]:
            root_x, root_y = root_y, root_x
        parent[root_y] = root_x
        if rank[root_x] == rank[root_y]:
            rank[root_x] += 1
        return True

    return all(union(u, v) for u, v in edges)
```
- Common mistakes: skipping the upfront `len(edges) != n - 1` check and relying on Union-Find alone — Union-Find alone only detects cycles, not disconnection, so a graph with too *few* edges (multiple separate valid trees) could pass a cycle check while still not being a single valid tree; forgetting that the edge-count check is what upgrades "no cycles" into "no cycles AND fully connected" without needing a separate connectivity check.
- Alternative approaches: DFS/BFS from any single node, checking that it reaches all `n` nodes *and* that no already-visited node is revisited via a different path (a cycle) — correct, but requires more careful bookkeeping than the edge-count-plus-Union-Find shortcut shown here.

---

### Word Ladder (LC 127) — Hard

- **Pattern identification:** DFS / BFS Traversal (§13.1), shortest path in an unweighted, implicitly-defined graph.
- **Recognition clues:** "shortest transformation sequence" between two words, changing one letter at a time through valid dictionary words, is shortest-path-in-an-unweighted-graph — the signature use case for BFS.
- **Step-by-step reasoning:** treat each word as a graph node; an edge exists between two words if they differ by exactly one letter. Rather than precomputing all edges (expensive), generate each word's neighbors on the fly by trying every possible single-letter substitution and checking dictionary membership. BFS from the start word, and the level at which the end word is reached is the answer.
- **Complexity:** Time `O(n * L * 26)` where `n` is the number of words and `L` is word length (generating neighbors on the fly), Space `O(n)`.
- python:
```python
from collections import deque

def ladder_length(begin_word: str, end_word: str, word_list: list[str]) -> int:
    word_set = set(word_list)
    if end_word not in word_set:
        return 0

    queue = deque([(begin_word, 1)])
    visited = {begin_word}

    while queue:
        word, steps = queue.popleft()
        if word == end_word:
            return steps

        for i in range(len(word)):
            for c in "abcdefghijklmnopqrstuvwxyz":
                candidate = word[:i] + c + word[i + 1:]
                if candidate in word_set and candidate not in visited:
                    visited.add(candidate)
                    queue.append((candidate, steps + 1))

    return 0
```
- Common mistakes: precomputing a full adjacency list up front by comparing every pair of words (`O(n² * L)`), which is far slower than generating each word's neighbors on the fly via letter substitution; forgetting to mark candidates visited at generation time (not dequeue time), which can enqueue duplicates.
- Alternative approaches: bidirectional BFS (searching simultaneously from both `begin_word` and `end_word`, meeting in the middle) significantly reduces the practical search space and is a common follow-up optimization for this exact problem.

---

<!-- nav:bottom -->
**◀ Previous:** [Graphs — Practice](04-practice.md) · **Next ▶:** [Advanced Graphs — Basics](../14-advanced-graphs/01-basics.md)
