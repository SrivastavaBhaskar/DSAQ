[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Graphs — Pattern](02-pattern.md) · **Next ▶:** [Graphs — Practice](04-practice.md)

## 13. Graphs

Each entry below ends with a short **Sketch** — enough code to see the shape of the idea, not a full annotated walkthrough (that's what `05-practice-solutions.md` is for).

---

### Number of Islands (LC 200)

- **Why this problem matters:** it's the foundational grid-as-graph problem, and the first place "connected component counting" appears concretely.
- **Which new idea it introduces:** using DFS (or BFS) to "flood fill" and mark an entire connected region as visited in one traversal, then counting how many separate traversals are needed to cover the whole grid.
- **What to focus on while reading the solution:** notice the outer double loop only *starts* a new traversal when it finds an unvisited land cell — everything reachable from that cell gets consumed by the traversal before the outer loop continues, which is what makes the count correct.
- **Key takeaway:** "count connected components" is almost always "loop over every node; if unvisited, start a traversal and increment a counter" — the traversal itself doesn't need to return anything except its side effect of marking cells visited.
- **Common mistakes:** forgetting to mark cells visited during the traversal (or marking them incorrectly), which either infinite-loops or overcounts islands.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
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

---

### Clone Graph (LC 133)

- **Why this problem matters:** it's the graph analog of Copy List with Random Pointer (`06-linked-list`), and reinforces the "hash map from original to copy" technique in a setting with cycles.
- **Which new idea it introduces:** using a `visited`/`old_to_new` map that serves *two* purposes at once — preventing infinite loops on cycles, and remembering which copies have already been created so references can be reused instead of duplicated.
- **What to focus on while reading the solution:** notice the map is checked *before* recursing into a neighbor — if the neighbor's copy already exists, it's reused directly rather than triggering a fresh recursive clone.
- **Key takeaway:** whenever "copy a cyclic structure" comes up, a map from original-node-identity to its copy is both the cycle-breaker and the memoization — the same map does both jobs.
- **Common mistakes:** using a plain `visited` set without also storing the mapping to the copied node, then having no way to correctly wire up a copied neighbor's reference.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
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
            return old_to_new[n]           # already cloned — reuse it
        copy = Node(n.val)
        old_to_new[n] = copy
        for neighbor in n.neighbors:
            copy.neighbors.append(dfs(neighbor))
        return copy

    return dfs(node)
```

---

### Rotting Oranges (LC 994)

- **Why this problem matters:** it's the introductory multi-source BFS problem — the "source" of the traversal isn't a single node but every already-rotten orange simultaneously.
- **Which new idea it introduces:** seeding the BFS queue with *all* starting points at once (every initially rotten orange), rather than a single start node, so that the natural level-by-level order of BFS directly represents "minutes elapsed."
- **What to focus on while reading the solution:** notice why seeding with all sources at once (rather than running separate BFS per source and taking a minimum) is both correct and more efficient — since BFS processes nodes in order of distance, a single multi-source BFS naturally finds each cell's distance to its *nearest* source.
- **Key takeaway:** "minimum distance to the nearest of several starting points" is multi-source BFS, not several independent single-source BFS runs.
- **Common mistakes:** running BFS from a single "average" starting point, or running it separately for each rotten orange and taking the minimum result (`O(sources * cells)`, much slower than the `O(cells)` multi-source approach).
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
from collections import deque

def oranges_rotting(grid: list[list[int]]) -> int:
    rows, cols = len(grid), len(grid[0])
    queue = deque((r, c) for r in range(rows) for c in range(cols) if grid[r][c] == 2)
    fresh = sum(row.count(1) for row in grid)

    minutes = 0
    while queue and fresh > 0:
        minutes += 1
        for _ in range(len(queue)):
            r, c = queue.popleft()
            for dr, dc in [(-1, 0), (1, 0), (0, -1), (0, 1)]:
                nr, nc = r + dr, c + dc
                if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
                    grid[nr][nc] = 2
                    fresh -= 1
                    queue.append((nr, nc))

    return minutes if fresh == 0 else -1
```

---

### Course Schedule (LC 207)

- **Why this problem matters:** it's the introductory topological-sort / cycle-detection problem, reframing "can all courses be completed" as "does this dependency graph have a cycle."
- **Which new idea it introduces:** applying Kahn's algorithm not to produce an ordering, but purely as a cycle-detection tool — the answer is simply whether every node ends up processed.
- **What to focus on while reading the solution:** notice the algorithm doesn't need to track *which* courses are involved in a cycle, only whether one exists — this simplifies the implementation compared to full topological sort output.
- **Key takeaway:** "is a valid ordering possible" and "does a cycle exist" are the same question for a directed graph — Kahn's algorithm answers both simultaneously via the same in-degree/queue mechanism.
- **Common mistakes:** building the edges backward (prerequisite → course instead of course → prerequisite, or vice versa) — always re-derive which direction matches "in-degree" for this specific problem's definition of a prerequisite.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
from collections import deque, defaultdict

def can_finish(num_courses: int, prerequisites: list[list[int]]) -> bool:
    graph = defaultdict(list)
    in_degree = [0] * num_courses

    for course, prereq in prerequisites:      # prereq must come before course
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

---

### Pacific Atlantic Water Flow (LC 417)

- **Why this problem matters:** it's the capstone traversal problem in this topic, and teaches the "reverse the search direction" trick — instead of checking every cell against both oceans individually, run traversals *from* each ocean's border inward.
- **Which new idea it introduces:** running two independent multi-source traversals (one seeded from every Pacific-adjacent border cell, one from every Atlantic-adjacent border cell), each following the *reverse* of water's actual flow direction (flowing "uphill," since you're asking "could water starting here have flowed to this ocean"), then intersecting the two visited sets.
- **What to focus on while reading the solution:** notice why running the traversal outward from the ocean borders (rather than checking, for every cell, "can it reach the Pacific AND the Atlantic" via two full independent searches per cell) turns an expensive per-cell search into two efficient whole-grid traversals.
- **Key takeaway:** when a problem asks "which cells satisfy a reachability condition to two (or more) separate targets," check whether reversing the search direction — starting from the targets instead of from every candidate cell — turns a slow per-cell search into a small, fixed number of full-grid traversals.
- **Common mistakes:** running the traversal in the "forward" (natural water-flow) direction from every single cell, which is correct but far more expensive (`O(cells²)`) than the reversed, ocean-outward approach (`O(cells)`).
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def pacific_atlantic(heights: list[list[int]]) -> list[list[int]]:
    rows, cols = len(heights), len(heights[0])

    def bfs(starts: set[tuple[int, int]]) -> set[tuple[int, int]]:
        visited = set(starts)
        stack = list(starts)
        while stack:
            r, c = stack.pop()
            for dr, dc in [(-1, 0), (1, 0), (0, -1), (0, 1)]:
                nr, nc = r + dr, c + dc
                if (0 <= nr < rows and 0 <= nc < cols and (nr, nc) not in visited
                        and heights[nr][nc] >= heights[r][c]):    # reverse flow: uphill
                    visited.add((nr, nc))
                    stack.append((nr, nc))
        return visited

    pacific = {(0, c) for c in range(cols)} | {(r, 0) for r in range(rows)}
    atlantic = {(rows - 1, c) for c in range(cols)} | {(r, cols - 1) for r in range(rows)}

    return [list(cell) for cell in bfs(pacific) & bfs(atlantic)]
```

---

<!-- nav:bottom -->
**◀ Previous:** [Graphs — Pattern](02-pattern.md) · **Next ▶:** [Graphs — Practice](04-practice.md)
