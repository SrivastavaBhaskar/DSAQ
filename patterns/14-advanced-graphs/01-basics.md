[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Graphs — Practice Solutions](../13-graphs/05-practice-solutions.md) · **Next ▶:** [Advanced Graphs — Pattern](02-pattern.md)

# Basics — Advanced Graphs

## Where this fits

1. **`01-basics.md`** (this file) — the Python knowledge this topic needs.
2. **`02-pattern.md`** — the general technique.
3. **`03-guided-solutions.md`** — classic problems, explained.
4. **`04-practice.md`** — problems with no hints.
5. **`05-practice-solutions.md`** — the answer key.

## Before you start

> This builds directly on [`13-graphs`](../13-graphs/01-basics.md) — you need BFS, adjacency lists, and (for §14.3) Union-Find already comfortable. What's new here is **weighted** edges — each connection now costs something, not just "connected or not."

## Weighted edges: a dict of dicts, or a list of (neighbor, weight) pairs

Plain graphs care about "is there an edge?" Weighted graphs also care about "how much does this edge cost?"

```python
weighted_graph = {
    "A": [("B", 4), ("C", 1)],
    "B": [("D", 1)],
    "C": [("B", 2), ("D", 5)],
    "D": [],
}
```

Each entry is now a `(neighbor, weight)` pair instead of just a neighbor. The edge `A -> C` costs `1`, while `A -> B` costs `4`.

## Why plain BFS breaks on weighted graphs

Plain BFS (`13-graphs` §13.1) finds shortest paths by counting *edges*, which only equals the shortest *cost* when every edge weighs the same. On a weighted graph, a path with more edges can still have a lower total cost:

```python
# A -> B directly costs 4.
# A -> C -> B costs 1 + 2 = 3, which is cheaper despite being "two hops."
```

Plain BFS would wrongly report the 1-hop path as best, since it only counts hops. This is exactly the gap Dijkstra's algorithm (§14.1) fills, using a heap to always expand the currently cheapest known path first, instead of a plain queue.

## Reusing the heap basics

Everything in `09-heap-priority-queue`'s basics applies directly here — you'll push `(cost, node)` tuples onto a min-heap and always process the cheapest one next:

```python
import heapq

heap = []
heapq.heappush(heap, (1, "C"))    # (cost so far, node)
heapq.heappush(heap, (4, "B"))
cost, node = heapq.heappop(heap)
print(cost, node)   # => 1 C   (cheapest path popped first)
```

## Turning a flat edge list into a weighted adjacency list

Weighted graph problems almost always hand you a flat list of `[u, v, weight]` triples, not the dict-of-lists shape shown above — building the adjacency list is the first step, just like in `13-graphs`:

```python
from collections import defaultdict

flights = [[0, 1, 100], [1, 2, 50], [0, 2, 300]]
graph = defaultdict(list)

for u, v, weight in flights:
    graph[u].append((v, weight))
    # graph[v].append((u, weight))   # add this line too, only if the graph is undirected
```

Whether to add the reverse edge depends entirely on the problem: flight prices, one-way streets, and course prerequisites are directed (an edge only goes one way), while road networks and physical connections are usually undirected (the edge goes both ways, so both lines are needed).

## Stale heap entries: why an outdated `(cost, node)` pair is safe to ignore

Dijkstra pushes a new `(cost, node)` entry onto the heap every time a *cheaper* path to that node is found — which means the same node can end up in the heap multiple times, with different costs, before it's ever popped:

```python
import heapq

heap = []
heapq.heappush(heap, (10, "B"))   # first path found to B costs 10
heapq.heappush(heap, (4, "B"))    # a cheaper path to B was found later

cost, node = heapq.heappop(heap)
print(cost, node)   # => 4 B   (the cheaper entry surfaces first, since it's a min-heap)
```

The `(10, "B")` entry is still sitting in the heap after this — it's now **stale**, since a cheaper way to reach `"B"` was already found and processed. It's harmless to leave it there as long as it's recognized and skipped once it's eventually popped: compare its cost against the *best known* distance to that node, and if the popped cost is worse, just discard the entry and move on. Removing a stale entry from the middle of a heap isn't possible in `O(log n)` anyway, so "leave it and skip it later" is the standard approach, not a workaround.

## Try it yourself

- Add an edge `"D" -> "A"` with weight `10` to `weighted_graph` above, creating a cycle — does that break a shortest-path search the way an unweighted cycle would break plain DFS?
- Given the `weighted_graph` above, compute by hand the cheapest total cost from `"A"` to `"D"`.
- Push three `(cost, node)` tuples onto a heap in a random order and pop them all — confirm they come out in increasing cost order.
- Build a weighted adjacency list from `edges = [[0, 1, 5], [1, 2, 3]]` as a directed graph, then again as an undirected graph — compare the two resulting dicts.
- Push `(10, "B")` then `(4, "B")` onto a heap, pop once, and write the check that would let you recognize the *other* `(10, "B")` entry as stale if it's popped later.

## ✅ You're ready when you can…

- [ ] Represent a weighted graph as an adjacency list of `(neighbor, weight)` pairs.
- [ ] Explain why plain BFS can give the wrong "shortest path" on a weighted graph.
- [ ] Push and pop `(cost, node)` tuples on a min-heap, understanding why the cheapest is always popped first.
- [ ] Build a weighted adjacency list from a flat `[u, v, weight]` edge list, for both directed and undirected graphs.
- [ ] Explain why a heap can end up holding multiple entries for the same node, and why that's safe as long as stale ones are detected and skipped.

When those feel natural, move on to [`02-pattern.md`](02-pattern.md).

---

<!-- nav:bottom -->
**◀ Previous:** [Graphs — Practice Solutions](../13-graphs/05-practice-solutions.md) · **Next ▶:** [Advanced Graphs — Pattern](02-pattern.md)
