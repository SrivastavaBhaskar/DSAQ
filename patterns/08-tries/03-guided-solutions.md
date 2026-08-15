[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Tries — Pattern](02-pattern.md) · **Next ▶:** [Tries — Practice](04-practice.md)

## 8. Tries

Each entry below ends with a short **Sketch** — enough code to see the shape of the idea, not a full annotated walkthrough (that's what `05-practice-solutions.md` is for).

---

### Implement Trie (Prefix Tree) (LC 208)

- **Why this problem matters:** it's the foundational implementation exercise — every other trie problem assumes you can build this from memory.
- **Which new idea it introduces:** the `children` dict + `is_end_of_word` flag combination, and the shared `_walk` helper that both `search` and `starts_with` can reuse.
- **What to focus on while reading the solution:** notice how little `search` and `starts_with` differ — factoring out the shared walk logic avoids duplicating the traversal code.
- **Key takeaway:** get this implementation fully memorized; nearly every harder trie problem starts by pasting this class in and extending it.
- **Common mistakes:** forgetting `is_end_of_word`, which makes `search("ca")` incorrectly return `True` after only inserting `"cat"`.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
class Trie:
    def __init__(self):
        self.children = {}
        self.is_end_of_word = False

    def insert(self, word: str) -> None:
        node = self
        for char in word:
            if char not in node.children:
                node.children[char] = Trie()
            node = node.children[char]
        node.is_end_of_word = True

    def search(self, word: str) -> bool:
        node = self
        for char in word:
            if char not in node.children:
                return False
            node = node.children[char]
        return node.is_end_of_word
```

---

### Design Add and Search Words Data Structure (LC 211)

- **Why this problem matters:** it introduces wildcard search, which breaks the simple "walk straight down" assumption from the basic trie.
- **Which new idea it introduces:** when a `.` wildcard is encountered, the search must branch into *every* child at that position (DFS), instead of following a single deterministic path.
- **What to focus on while reading the solution:** notice the search function becomes recursive here, whereas the basic trie's search was a simple loop — wildcards fundamentally require exploring multiple paths, which loops alone can't express cleanly.
- **Key takeaway:** a trie search degrades from `O(k)` to potentially `O(26^k)` in the worst case once wildcards are allowed, because each `.` can fan out into every possible child.
- **Common mistakes:** forgetting to check `is_end_of_word` at the very end of the recursion (after all characters, including wildcards, are consumed) — a common bug is returning `True` as soon as a valid path is found, without checking word-end.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
class WordDictionary:
    def __init__(self):
        self.root = {}

    def add_word(self, word: str) -> None:
        node = self.root
        for char in word:
            node = node.setdefault(char, {})
        node["$"] = True   # end-of-word marker

    def search(self, word: str) -> bool:
        def dfs(node: dict, i: int) -> bool:
            if i == len(word):
                return "$" in node
            if word[i] == ".":
                return any(dfs(child, i + 1) for key, child in node.items() if key != "$")
            return word[i] in node and dfs(node[word[i]], i + 1)

        return dfs(self.root, 0)
```

---

### Word Search II (LC 212)

- **Why this problem matters:** it's the capstone trie problem, combining a trie with DFS backtracking over a 2D grid (see `10-backtracking`), and shows why a trie beats searching for each word independently.
- **Which new idea it introduces:** using the trie to *prune* the grid search early — if the current path's next letter has no corresponding trie child, that entire branch of the grid search can stop immediately, rather than continuing to explore a doomed path.
- **What to focus on while reading the solution:** compare the complexity of searching for each word independently on the grid (`O(words * grid cells * 4^word length)`) against searching all words simultaneously via one shared trie walk — the trie turns "many independent searches" into "one shared search with early pruning."
- **Key takeaway:** a trie's real power shows up when you're checking membership against *many* words at once, not just one — building one shared trie is far better than repeating a full search per word.
- **Common mistakes:** not removing found words from the trie (or otherwise marking them) to avoid duplicate results when a word can be found via multiple paths on the grid; forgetting to mark grid cells as visited during the current DFS path (and unmark them on backtrack) to avoid reusing the same cell twice in one word.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def find_words(board: list[list[str]], words: list[str]) -> list[str]:
    root = {}
    for word in words:
        node = root
        for char in word:
            node = node.setdefault(char, {})
        node["$"] = word

    rows, cols = len(board), len(board[0])
    result = []

    def dfs(r: int, c: int, node: dict) -> None:
        char = board[r][c]
        if char not in node:
            return
        nxt = node[char]
        if "$" in nxt:
            result.append(nxt.pop("$"))
        board[r][c] = "#"
        for dr, dc in [(-1, 0), (1, 0), (0, -1), (0, 1)]:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols:
                dfs(nr, nc, nxt)
        board[r][c] = char

    for r in range(rows):
        for c in range(cols):
            dfs(r, c, root)
    return result
```

---

### Replace Words (LC 648)

- **Why this problem matters:** it's the direct, practical application of the basic prefix tree to a "dictionary lookup" real-world scenario — replacing each word in a sentence with its shortest matching root from a dictionary.
- **Which new idea it introduces:** stopping a trie walk the moment `is_end_of_word` is found true, rather than always walking the full word — since the problem wants the *shortest* matching root, the first `is_end_of_word` encountered while walking is guaranteed to be the shortest one (a longer root sharing the same prefix would be found later in the same walk, but the shortest one always comes first along the path from the root).
- **What to focus on while reading the solution:** notice that no backtracking or DFS branching is needed here — a single deterministic walk down the trie, stopping early on the first `is_end_of_word`, is sufficient, because roots are checked in strictly increasing length order as the walk progresses character by character.
- **Key takeaway:** "find the shortest/first matching prefix" is often solvable with an early-exit during a plain trie walk — you don't always need to reach for wildcard-style DFS branching just because a trie is involved.
- **Common mistakes:** walking the full word into the trie without stopping at the first `is_end_of_word`, which finds the *longest* matching root (or the full word itself) instead of the shortest one the problem asks for.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def replace_words(dictionary: list[str], sentence: str) -> str:
    root = {}
    for word in dictionary:
        node = root
        for char in word:
            node = node.setdefault(char, {})
        node["$"] = word

    def find_root(word: str) -> str:
        node = root
        for char in word:
            if char not in node:
                return word
            node = node[char]
            if "$" in node:
                return node["$"]
        return word

    return " ".join(find_root(w) for w in sentence.split())
```

---

### Longest Word in Dictionary (LC 720)

- **Why this problem matters:** it introduces a validity condition that depends on the trie's *shape* rather than a single word's presence — a word only "counts" if every one of its prefixes was also independently inserted as a complete word.
- **Which new idea it introduces:** combining a trie build with a DFS traversal that only continues into a child if that child's node is *itself* marked `is_end_of_word` — pruning any branch representing a word that couldn't be built one character at a time from other dictionary words.
- **What to focus on while reading the solution:** notice the DFS explores the trie itself (not a grid, and not the original word list) — the trie's structure directly encodes the "can this be built one letter at a time" constraint, so the traversal only needs to check one flag per node.
- **Key takeaway:** sometimes the right way to check a "buildable step by step" constraint is to insert everything into a trie first, then traverse the trie's own structure looking for the longest path where every node along the way is a valid stopping point.
- **Common mistakes:** checking whether each *prefix* of a candidate word exists as a substring in the original list (an `O(n * k²)` approach) instead of walking the trie directly, which reuses the shared-node structure to check all prefixes in one pass.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def longest_word(words: list[str]) -> str:
    root = {}
    for word in words:
        node = root
        for char in word:
            node = node.setdefault(char, {})
        node["$"] = True

    best = ""

    def dfs(node: dict, path: str) -> None:
        nonlocal best
        if len(path) > len(best) or (len(path) == len(best) and path < best):
            best = path
        for char, child in node.items():
            if char != "$" and "$" in child:
                dfs(child, path + char)

    dfs(root, "")
    return best
```

---

<!-- nav:bottom -->
**◀ Previous:** [Tries — Pattern](02-pattern.md) · **Next ▶:** [Tries — Practice](04-practice.md)
