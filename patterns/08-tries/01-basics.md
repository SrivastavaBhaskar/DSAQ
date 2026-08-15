[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Trees — Practice Solutions](../07-trees/05-practice-solutions.md) · **Next ▶:** [Tries — Pattern](02-pattern.md)

# Basics — Tries

## Where this fits

1. **`01-basics.md`** (this file) — the Python knowledge this topic needs.
2. **`02-pattern.md`** — the general technique.
3. **`03-guided-solutions.md`** — classic problems, explained.
4. **`04-practice.md`** — problems with no hints.
5. **`05-practice-solutions.md`** — the answer key.

## Before you start

> This combines the recursive/pointer-based node structure from [`07-trees`](../07-trees/01-basics.md) with the `dict` usage from [`01-arrays-and-hashing`](../01-arrays-and-hashing/01-basics.md). Each trie node is a small tree node whose "children" are looked up by character instead of just "left"/"right."

## A trie node has a dictionary of children, not just two

A trie (pronounced "try," from re**trie**val) stores strings letter by letter, sharing common prefixes between words.

```python
class TrieNode:
    def __init__(self):
        self.children: dict[str, "TrieNode"] = {}
        self.is_end_of_word = False
```

Instead of a fixed `left`/`right`, each node can branch into as many children as there are distinct next-letters — one dict entry per letter.

## Inserting a word, one character at a time

```python
def insert(root: TrieNode, word: str) -> None:
    node = root
    for char in word:
        if char not in node.children:
            node.children[char] = TrieNode()
        node = node.children[char]     # descend into (or create) the child
    node.is_end_of_word = True         # mark where a full word ends

root = TrieNode()
insert(root, "cat")
insert(root, "car")
```

After this, `root.children["c"].children["a"]` is shared by both `"cat"` and `"car"` — that shared node has two children, `"t"` and `"r"`.

## Searching for a word or a prefix

```python
def search(root: TrieNode, word: str) -> bool:
    node = root
    for char in word:
        if char not in node.children:
            return False
        node = node.children[char]
    return node.is_end_of_word     # must land exactly on a marked word-end

def starts_with(root: TrieNode, prefix: str) -> bool:
    node = root
    for char in prefix:
        if char not in node.children:
            return False
        node = node.children[char]
    return True     # just needs to exist, doesn't need is_end_of_word

print(search(root, "cat"))          # => True
print(search(root, "ca"))           # => False (not marked as a full word)
print(starts_with(root, "ca"))      # => True
```

Notice `search` and `starts_with` walk the trie identically — the only difference is the final check (`is_end_of_word` vs. just "did we get this far without failing").

## Tracing the shared structure by hand

After `insert(root, "cat")` and `insert(root, "car")`, here's what the trie actually looks like:

```
root
 └── c
      └── a
           ├── t  (is_end_of_word = True)   <- "cat"
           └── r  (is_end_of_word = True)   <- "car"
```

Trace `insert(root, "car")` step by step, given `"cat"` was already inserted:

| char | is it already a child of the current node? | action | move to |
|---|---|---|---|
| `c` | yes (created by `"cat"`'s insert) | reuse it | `root.children["c"]` |
| `a` | yes (created by `"cat"`'s insert) | reuse it | `...children["a"]` |
| `r` | no | create a new `TrieNode` | the new `"r"` node |

Only one new node (`"r"`) had to be created — `"c"` and `"a"` were already there from inserting `"cat"`, and got reused automatically because the `if char not in node.children` check found them. This sharing is the entire reason a trie uses less memory than storing every word as an independent string when many words share prefixes.

## Counting how many words share a prefix

A very common trie extension is answering "how many stored words start with this prefix" without walking every word individually. The trick is storing a running count *at each node*, incremented every time an insert passes through it:

```python
class TrieNode:
    def __init__(self):
        self.children: dict[str, "TrieNode"] = {}
        self.is_end_of_word = False
        self.prefix_count = 0        # how many inserted words pass through this node

def insert_with_count(root: TrieNode, word: str) -> None:
    node = root
    for char in word:
        if char not in node.children:
            node.children[char] = TrieNode()
        node = node.children[char]
        node.prefix_count += 1        # this node is now part of one more word's path
    node.is_end_of_word = True

def count_words_with_prefix(root: TrieNode, prefix: str) -> int:
    node = root
    for char in prefix:
        if char not in node.children:
            return 0
        node = node.children[char]
    return node.prefix_count
```

Once the prefix's end node is found, `prefix_count` answers the question directly in `O(1)` — no further traversal needed, because every word passing through that node already incremented it during insertion.

## Try it yourself

- Insert `"dog"`, `"dorm"`, and `"do"` into a fresh trie, then trace which nodes get shared, drawing the tree like the diagram above.
- Predict what `search(root, "do")` returns after inserting `"dog"` and `"dorm"` but not `"do"` itself.
- Using `insert_with_count`, insert `"cat"`, `"car"`, `"cart"`, then predict `count_words_with_prefix(root, "ca")` and `count_words_with_prefix(root, "cart")` before checking.

## ✅ You're ready when you can…

- [ ] Define a `TrieNode` with a `children` dict and an `is_end_of_word` flag.
- [ ] Insert a word into a trie, one character at a time.
- [ ] Explain the difference between `search` (exact word) and `starts_with` (prefix only).
- [ ] Explain why shared prefixes only need to be stored once in a trie, using a concrete example.
- [ ] Explain how a per-node counter, incremented during insert, answers "how many words share this prefix" in O(1) after the walk.

When those feel natural, move on to [`02-pattern.md`](02-pattern.md).

---

<!-- nav:bottom -->
**◀ Previous:** [Trees — Practice Solutions](../07-trees/05-practice-solutions.md) · **Next ▶:** [Tries — Pattern](02-pattern.md)
