[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Tries — Practice](04-practice.md) · **Next ▶:** [Heap / Priority Queue — Basics](../09-heap-priority-queue/01-basics.md)

## 8. Tries

---

### Implement Trie (Prefix Tree) (LC 208) — Medium

- **Pattern identification:** Prefix Tree (§8.1), the base implementation.
- **Recognition clues:** the problem statement literally asks for insert/search/startsWith — a direct request for the pattern's core operations.
- **Step-by-step reasoning:** each node holds a `children` dict and an `is_end_of_word` flag. Insert walks/creates nodes character by character, marking the last one. Search walks the same way, requiring `is_end_of_word` at the end. `startsWith` is identical to search but skips that final check.
- **Complexity:** Time `O(k)` per operation, Space `O(total characters inserted)`.
- python:
```python
class TrieNode:
    def __init__(self):
        self.children: dict[str, "TrieNode"] = {}
        self.is_end_of_word = False

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        node = self.root
        for char in word:
            node = node.children.setdefault(char, TrieNode())
        node.is_end_of_word = True

    def search(self, word: str) -> bool:
        node = self._walk(word)
        return node is not None and node.is_end_of_word

    def startsWith(self, prefix: str) -> bool:
        return self._walk(prefix) is not None

    def _walk(self, s: str):
        node = self.root
        for char in s:
            if char not in node.children:
                return None
            node = node.children[char]
        return node
```
- Common mistakes: forgetting `is_end_of_word`, which conflates "is a stored word" with "is a prefix of some stored word."
- Alternative approaches: a fixed-size 26-element array per node (indexed by `ord(char) - ord('a')`) is a common alternative in lower-level languages, trading dict overhead for a bit more code and a fixed alphabet assumption.

---

### Design Add and Search Words Data Structure (LC 211) — Medium

- **Pattern identification:** Prefix Tree (§8.1) with wildcard-driven DFS branching.
- **Recognition clues:** "'.' matches any letter" means a straight-line walk isn't enough — the search must branch at every wildcard.
- **Step-by-step reasoning:** insert works exactly like a normal trie. Search is recursive: at a regular character, follow the single matching child (or fail); at a `.`, recurse into *every* child and return `True` if any branch succeeds. The base case checks `is_end_of_word` once the whole word (wildcards included) has been consumed.
- **Complexity:** Time `O(k)` per search with no wildcards, up to `O(26^k)` worst case with many wildcards; Space `O(total characters inserted)`.
- python:
```python
class TrieNode:
    def __init__(self):
        self.children: dict[str, "TrieNode"] = {}
        self.is_end_of_word = False

class WordDictionary:
    def __init__(self):
        self.root = TrieNode()

    def addWord(self, word: str) -> None:
        node = self.root
        for char in word:
            node = node.children.setdefault(char, TrieNode())
        node.is_end_of_word = True

    def search(self, word: str) -> bool:
        def dfs(node: TrieNode, i: int) -> bool:
            if i == len(word):
                return node.is_end_of_word
            char = word[i]
            if char == ".":
                return any(dfs(child, i + 1) for child in node.children.values())
            if char not in node.children:
                return False
            return dfs(node.children[char], i + 1)

        return dfs(self.root, 0)
```
- Common mistakes: forgetting the `is_end_of_word` check in the base case, causing prefixes to incorrectly count as full matches; using a loop instead of recursion for the wildcard case, which can't cleanly express "try every branch, succeed if any one does."
- Alternative approaches: none fundamentally different — this is the standard trie-plus-DFS approach for wildcard search.

---

### Word Search II (LC 212) — Hard

- **Pattern identification:** Prefix Tree (§8.1) combined with DFS backtracking on a grid (`10-backtracking`).
- **Recognition clues:** "find all dictionary words on a grid" with many words to search for simultaneously is the signature use case for building one shared trie instead of searching per word.
- **Step-by-step reasoning:** build a trie from all target words. DFS from every grid cell, walking both the grid and the trie in lockstep — if the current grid letter has no matching trie child, prune this branch immediately. When a trie node marks `is_end_of_word`, record the found word (and mark it so it isn't added twice). Mark cells visited during the current path and unmark them on backtrack.
- **Complexity:** Time `O(rows * cols * 4^L)` worst case where `L` is the longest word (bounded much tighter in practice by trie pruning), Space `O(total characters in words)` for the trie.
- python:
```python
class TrieNode:
    def __init__(self):
        self.children: dict[str, "TrieNode"] = {}
        self.word: str | None = None   # store the full word here at its end node

def find_words(board: list[list[str]], words: list[str]) -> list[str]:
    root = TrieNode()
    for word in words:
        node = root
        for char in word:
            node = node.children.setdefault(char, TrieNode())
        node.word = word

    rows, cols = len(board), len(board[0])
    result = []

    def dfs(r: int, c: int, node: TrieNode) -> None:
        char = board[r][c]
        if char not in node.children:
            return
        next_node = node.children[char]
        if next_node.word:
            result.append(next_node.word)
            next_node.word = None       # avoid duplicate results

        board[r][c] = "#"               # mark visited
        for dr, dc in [(-1, 0), (1, 0), (0, -1), (0, 1)]:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols:
                dfs(nr, nc, next_node)
        board[r][c] = char               # unmark (backtrack)

    for r in range(rows):
        for c in range(cols):
            dfs(r, c, root)

    return result
```
- Common mistakes: not marking cells visited during the DFS path (allowing a word to reuse the same cell twice); not un-marking `next_node.word` after recording it, which would (harmlessly, but wastefully) keep matching the same trie end-node on future paths.
- Alternative approaches: searching for each word independently with a plain grid DFS (no trie) works but repeats near-identical DFS work for every word, and can't share the early-pruning benefit a common trie provides.

---

### Map Sum Pairs (LC 677) — Medium

- **Pattern identification:** Trie Augmented with Counts (§8.2), summing values instead of counting words.
- **Recognition clues:** "sum values of all keys with a given prefix" is exactly the §8.2 aggregation shape, with `+= value` in place of `+= 1`.
- **Step-by-step reasoning:** store a running sum at every node along each inserted key's path. Since a key can be re-inserted with a new value (overwriting the old one, not adding to it), track each key's individual value separately (a plain dict) so a re-insert can first subtract the old contribution before adding the new one along the same path.
- **Complexity:** Time `O(k)` per insert/query where `k` is the key length, Space `O(total characters across all keys)`.
- python:
```python
class MapSum:
    def __init__(self):
        self.root = {}
        self.key_values: dict[str, int] = {}   # tracks each key's current value, for overwrites

    def insert(self, key: str, val: int) -> None:
        delta = val - self.key_values.get(key, 0)
        self.key_values[key] = val

        node = self.root
        node["$sum"] = node.get("$sum", 0) + delta
        for char in key:
            node = node.setdefault(char, {})
            node["$sum"] = node.get("$sum", 0) + delta

    def sum(self, prefix: str) -> int:
        node = self.root
        for char in prefix:
            if char not in node:
                return 0
            node = node[char]
        return node.get("$sum", 0)
```
- Common mistakes: forgetting that a key can be inserted twice with different values, meant to *overwrite* rather than *add* — naively adding `val` on every insert (without subtracting the previous value first) silently double-counts re-inserted keys.
- Alternative approaches: a simpler (but slower) implementation stores every `(key, val)` pair in a plain list and, for each `sum` query, filters and sums matching keys directly — `O(n * k)` per query instead of `O(k)`, acceptable only for small inputs.

---

### Search Suggestions System (LC 1268) — Medium

- **Pattern identification:** Prefix Tree (§8.1), combined with sorting to answer "top 3 lexicographically smallest" at each prefix.
- **Recognition clues:** "up to 3 lexicographically smallest suggestions after each character typed" is a repeated prefix query against a fixed product list — the kind of repeated-prefix-lookup workload a trie is built for, though the "smallest 3" requirement means each node needs quick access to its best candidates too.
- **Step-by-step reasoning:** sort the product list once up front, so that lexicographic order is already established. Build a trie where each node stores up to 3 suggestions (the smallest words passing through it, appended in sorted-insert order and capped at 3). Then, for each prefix of `searchWord` (growing one character at a time), walk the trie and read off that node's stored suggestions directly.
- **Complexity:** Time `O(n log n)` for the sort plus `O(n * k)` to build the trie (capped-list insert), `O(m)` to answer all `m` prefix queries, Space `O(n * k)`.
- python:
```python
def suggested_products(products: list[str], search_word: str) -> list[list[str]]:
    products.sort()
    root = {}
    for word in products:
        node = root
        for char in word:
            node = node.setdefault(char, {"$suggestions": []})
            if len(node["$suggestions"]) < 3:
                node["$suggestions"].append(word)

    result = []
    node = root
    for char in search_word:
        if node is not None and char in node:
            node = node[char]
            result.append(node["$suggestions"])
        else:
            node = None
            result.append([])
    return result
```
- Common mistakes: sorting *after* building the trie, or not sorting at all — the "3 lexicographically smallest" guarantee only holds if products are inserted in sorted order, so each node's first-3-seen suggestions are automatically the smallest; recomputing sorted suggestions per query via a fresh scan instead of caching them at insert time, which is much slower.
- Alternative approaches: for each prefix, binary search (`05-binary-search` §5.3) the sorted product list for the prefix's boundary range, then take up to 3 from that range — avoids building a trie entirely, and is a perfectly reasonable alternative given the array is already sorted.

---

### Index Pairs of a String (LC 1065) — Easy

- **Pattern identification:** Prefix Tree (§8.1), searching for dictionary words starting at every position in a text.
- **Recognition clues:** "find all index pairs where a substring matches a word in a dictionary" is a repeated "does a word from the dictionary start here" check across every starting position in `text` — exactly the workload a trie accelerates versus checking each dictionary word against each position independently.
- **Step-by-step reasoning:** insert every dictionary word into a trie. Then, for each starting index in `text`, walk the trie character by character as far as possible; every time the walk passes through an `is_end_of_word` node, record the `(start, current)` index pair as a match. This finds *all* matching words starting at each position (not just the first), in one walk per starting index.
- **Complexity:** Time `O(n * L)` where `n = len(text)` and `L` is the longest dictionary word (bounded by how far a single walk can go), Space `O(total characters in words)`.
- python:
```python
def index_pairs(text: str, words: list[str]) -> list[list[int]]:
    root = {}
    for word in words:
        node = root
        for char in word:
            node = node.setdefault(char, {})
        node["$"] = True

    result = []
    for start in range(len(text)):
        node = root
        for end in range(start, len(text)):
            char = text[end]
            if char not in node:
                break
            node = node[char]
            if "$" in node:
                result.append([start, end])

    return sorted(result)
```
- Common mistakes: stopping the inner walk at the *first* `is_end_of_word` found, which misses cases where multiple dictionary words share a prefix (e.g. both `"a"` and `"ab"` are dictionary words starting at the same position) — the walk must continue as far as possible, recording every match along the way, not just the first.
- Alternative approaches: checking every dictionary word against every starting position directly (`O(n * words * L)`) is far slower than the shared-trie walk, which amortizes the dictionary lookup across all words at once.

---

### Prefix and Suffix Search (LC 745) — Hard

- **Pattern identification:** Prefix Tree (§8.1), applied to a combined key that encodes both a prefix and suffix constraint simultaneously.
- **Recognition clues:** "query by prefix AND suffix at the same time" can't be answered by a single ordinary trie keyed only on prefixes — the standard trick is to build a trie over combined keys like `suffix + "#" + word`, transforming the two-sided query into a single-prefix lookup.
- **Step-by-step reasoning:** for each dictionary word, insert every one of its `suffix + "#" + word` combinations (one for each possible suffix length, including the empty suffix and the full word) into a single trie, storing the word's index at each node visited (later insertions with a higher index simply overwrite earlier ones, which conveniently gives "the highest index" for free). To answer a query `(prefix, suffix)`, walk the trie down the combined key `suffix + "#" + prefix` and read off the stored index.
- **Complexity:** Time `O(L²)` per word during construction (L = word length, since every suffix is inserted), `O(p + s)` per query, Space `O(total characters across all suffix+word combinations)`.
- python:
```python
class WordFilter:
    def __init__(self, words: list[str]):
        self.root = {}
        for index, word in enumerate(words):
            for k in range(len(word) + 1):
                suffix = word[k:]
                key = suffix + "#" + word
                node = self.root
                for char in key:
                    node = node.setdefault(char, {})
                    node["$index"] = index    # later (higher) indices overwrite earlier ones

    def f(self, prefix: str, suffix: str) -> int:
        node = self.root
        key = suffix + "#" + prefix
        for char in key:
            if char not in node:
                return -1
            node = node[char]
        return node.get("$index", -1)
```
- Common mistakes: inserting only the full word (not every suffix of it) into the combined-key trie, which fails to match queries whose suffix constraint doesn't happen to be the word's true starting substring; forgetting that later insertions should overwrite earlier `$index` values along the shared path — this is what makes "the highest index" fall out automatically rather than needing an explicit max computation.
- Alternative approaches: for each query, filtering the word list directly with `word.startswith(prefix) and word.endswith(suffix)`, tracked with a simple loop — far simpler to write, but `O(n * L)` per query instead of `O(p + s)`, too slow if queries are frequent relative to the dictionary size.

---

<!-- nav:bottom -->
**◀ Previous:** [Tries — Practice](04-practice.md) · **Next ▶:** [Heap / Priority Queue — Basics](../09-heap-priority-queue/01-basics.md)
