[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Tries — Basics](01-basics.md) · **Next ▶:** [Tries — Guided Solutions](03-guided-solutions.md)

## 8. Tries

A trie exists for one reason: answering "does any word start with this prefix?" (or "does this exact word exist?") in time proportional to the *word's length*, not the *number of words stored* — something a plain hash set of strings cannot do for prefix queries.

---

### 8.1 Prefix Tree

**Recognition clues**
- The problem involves many words and repeated prefix queries (autocomplete, spell-check, word search on a grid with a fixed dictionary).
- You need to check "does any stored word start with X?" rather than just "is X itself stored?"
- Storing a plain `set` of words would make prefix queries `O(n * k)` (checking every word), which is too slow at scale.

**Intuition**
Words that share a prefix share the same path through the trie, so the "does any word start with X" question becomes "can I walk X's characters from the root without hitting a missing child?" — a question answerable in `O(len(X))`, completely independent of how many words are stored.

**Generic algorithm (insert)**
1. Start at the root.
2. For each character in the word: if the current node has no child for that character, create one.
3. Move to that child.
4. After the last character, mark the current node as `is_end_of_word = True`.

**Generic algorithm (search / prefix check)**
1. Start at the root.
2. For each character: if the current node has no child for that character, the word/prefix doesn't exist — return `False`.
3. Move to that child.
4. After the last character, return `True` for a prefix check, or `node.is_end_of_word` for an exact word check.

**Python template**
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

    def starts_with(self, prefix: str) -> bool:
        return self._walk(prefix) is not None

    def _walk(self, s: str) -> "TrieNode | None":
        node = self.root
        for char in s:
            if char not in node.children:
                return None
            node = node.children[char]
        return node
```

**Worked example**
After `insert(root, "cat")`, `insert(root, "car")`, `insert(root, "dog")`:

```
root
 ├── c
 │    └── a
 │         ├── t  (end)
 │         └── r  (end)
 └── d
      └── o
           └── g  (end)
```

Trace `search(root, "car")` and `starts_with(root, "ca")`:

| operation | walk | final check | result |
|---|---|---|---|
| `search("car")` | root → c → a → r | `r.is_end_of_word`? yes | `True` |
| `search("ca")` | root → c → a | `a.is_end_of_word`? no | `False` |
| `starts_with("ca")` | root → c → a | walk succeeded, no `is_end_of_word` check needed | `True` |
| `search("cow")` | root → c → (no child `"o"`) | walk fails immediately at `c` | `False` |

Notice `search("cow")` fails at the very first mismatch (`c` has no child `"o"`) — it never needs to check the rest of `"cow"`, which is exactly the `O(k)` behavior that makes tries efficient: a failed lookup costs at most the length of the query, regardless of how many words are stored.

**Time complexity** `O(k)` for insert, search, or prefix check, where `k` is the length of the word/prefix — independent of how many words are stored.
**Space complexity** `O(total characters across all inserted words)` in the worst case (no shared prefixes); much less when words share prefixes.

**Common mistakes**
- Forgetting `is_end_of_word`, which makes it impossible to distinguish "this is a stored word" from "this is just a prefix of some other stored word."
- Using a fixed-size array of 26 children (common in other languages) when a `dict` in Python is simpler and handles non-lowercase-letter alphabets for free.
- Re-searching from the root on every query when a search involves wildcards or multiple branches (see Variations) — this needs backtracking/DFS through the trie instead of a straight walk.

**Variations**
- Wildcard search (e.g. `.` matches any character) requires DFS-branching at wildcard positions instead of a single deterministic walk.
- Combining a trie with DFS on a 2D grid (Word Search II) to prune impossible paths early — if the trie has no child for the next required letter, that branch of the grid search can stop immediately.
- Counting words with a given prefix by storing a count at each node — see [8.2 Trie Augmented with Counts](#82-trie-augmented-with-counts).

**Related patterns**
- [8.2 Trie Augmented with Counts](#82-trie-augmented-with-counts)
- `07-trees` §7.1 DFS, since a trie is itself a tree and most trie operations are tree walks.
- `10-backtracking`, for wildcard search and Word Search II's grid+trie combination.

---

### 8.2 Trie Augmented with Counts

**Recognition clues**
- The problem asks "how many words share this prefix" or "sum the values of all keys with this prefix" — an aggregate over a whole group of words, not just a single word's existence.
- Repeated calls would otherwise require walking the trie down to every matching word individually.

**Intuition**
Every insert already walks the exact chain of nodes that represents a word's prefixes, one character at a time — so accumulating a running total *at each node along the way* costs nothing extra beyond the insert itself. Once that bookkeeping is in place, any aggregate query about "everything under this prefix" is answered the moment you reach the prefix's end node, with no further traversal.

**Generic algorithm**
1. Add an aggregate field to `TrieNode` (a count, a sum, or any other value that can be accumulated incrementally) alongside `children` and `is_end_of_word`.
2. During insert, update that field on *every* node visited along the path — not just the final node — since every one of those nodes represents a prefix that the new word contributes to.
3. For a query, walk to the queried prefix's end node exactly as in a normal prefix check; if the walk succeeds, the node's aggregate field is the answer directly.
4. If the walk fails (a missing child), the aggregate is the identity value (0 for counts/sums) — no words share that prefix.

**Python template**
```python
class CountingTrieNode:
    def __init__(self):
        self.children: dict[str, "CountingTrieNode"] = {}
        self.prefix_count = 0

class CountingTrie:
    def __init__(self):
        self.root = CountingTrieNode()

    def insert(self, word: str) -> None:
        node = self.root
        for char in word:
            node = node.children.setdefault(char, CountingTrieNode())
            node.prefix_count += 1     # every node on the path gains one more word

    def count_with_prefix(self, prefix: str) -> int:
        node = self.root
        for char in prefix:
            if char not in node.children:
                return 0
            node = node.children[char]
        return node.prefix_count
```

**Time complexity** `O(k)` for both insert and query, identical to plain prefix tree operations — the aggregation adds no asymptotic cost.
**Space complexity** `O(total characters across all inserted words)`, same as a plain trie (one extra field per node is a constant-factor increase).

**Common mistakes**
- Only updating the aggregate on the *final* node of an insert instead of every node along the path — this answers "how many words equal this exact string," not "how many words share this prefix," which is a different (and usually wrong) question for this pattern.
- Forgetting to handle deletions (if the trie supports removing words) — a real implementation needs to *decrement* the aggregate along the same path a removal walks, which is easy to forget if insert and delete aren't written as careful mirror images of each other.

**Variations**
- Summing associated values instead of counting words (e.g. "sum of all values whose key has this prefix," as in Map Sum Pairs) — same technique, `+=` the value instead of `+= 1`.
- Combining with `is_end_of_word` to answer both "is this an exact word" and "how many words share this prefix" from the same structure.

**Related patterns**
- [8.1 Prefix Tree](#81-prefix-tree), whose insert/search this pattern extends without changing its asymptotic cost.
- `01-arrays-and-hashing` §1.3 Prefix Sum, a conceptually similar "accumulate as you go, answer instantly later" trade.

---

<!-- nav:bottom -->
**◀ Previous:** [Tries — Basics](01-basics.md) · **Next ▶:** [Tries — Guided Solutions](03-guided-solutions.md)
