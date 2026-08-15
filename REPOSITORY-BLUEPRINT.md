# Repository Blueprint — Regenerate the DSAQ "LeetCode Patterns" Guide From Scratch

**What this file is.** A single, self-contained build specification. Feed it to an AI coding agent (or follow it by hand) and it will regenerate this entire repository — every folder, every file, and content faithful to the original — starting from an empty directory. It captures the directory tree, the exact per-file schemas, the global writing conventions, and the complete content manifest (all 18 topics, their sub-patterns, and their problem lists).

**How to use it.** Give an agent this file with an instruction like: *"Follow REPOSITORY-BLUEPRINT.md exactly. Create every file in the tree with the specified schema and content. Do not deviate from the conventions."* Then verify against the Acceptance checklist.

### 1. Project identity

- **Name:** LeetCode Patterns — A Pattern-Based Guide to the NeetCode 250
- **Tagline:** *Learn algorithms by mastering patterns, not memorizing solutions.*
- **Format:** 100% Markdown. No code to run, no build system, no dependencies.
- **Language of examples:** Python 3 (type hints where natural, e.g. `list[int]`).
- **Audience:** complete beginners through interview-prep learners.
- **Organizing principle:** the NeetCode 250 roadmap, grouped **by pattern** into 18 self-contained topic folders. Each topic has the **same five files**.
- **Mission:** answer three questions for every problem — *What pattern is this? How does the pattern work? How do I recognize it in a new problem?*

### 2. Directory tree (create exactly this)

```
DSAQ/
├── readme.md                              ← repo landing page
├── REPOSITORY-BLUEPRINT.md                ← this file (optional to re-emit)
└── patterns/
    ├── patterns.md                        ← index of all 18 topics
    ├── 00-foundations.md                  ← Big-O primer, read once up front
    ├── 01-arrays-and-hashing/
    │   ├── 01-basics.md
    │   ├── 02-pattern.md
    │   ├── 03-guided-solutions.md
    │   ├── 04-practice.md
    │   └── 05-practice-solutions.md
    ├── 02-two-pointers/                   (same 5 files)
    ├── 03-sliding-window/
    ├── 04-stack/
    ├── 05-binary-search/
    ├── 06-linked-list/
    ├── 07-trees/
    ├── 08-tries/
    ├── 09-heap-priority-queue/
    ├── 10-backtracking/
    ├── 11-intervals/
    ├── 12-greedy/
    ├── 13-graphs/
    ├── 14-advanced-graphs/
    ├── 15-1d-dynamic-programming/
    ├── 16-2d-dynamic-programming/
    ├── 17-bit-manipulation/
    └── 18-math-and-geometry/              (same 5 files)
```

**Totals:** 18 topic folders × 5 files = 90, plus `readme.md`, `patterns/patterns.md`, and `patterns/00-foundations.md` = **93 Markdown files**. All lowercase filenames. Files are numbered so they sort in reading order in any file browser.

The 18 folder slugs, in order, are exactly:

```
01-arrays-and-hashing     02-two-pointers          03-sliding-window
04-stack                  05-binary-search         06-linked-list
07-trees                  08-tries                 09-heap-priority-queue
10-backtracking           11-intervals             12-greedy
13-graphs                 14-advanced-graphs       15-1d-dynamic-programming
16-2d-dynamic-programming 17-bit-manipulation      18-math-and-geometry
```

### 3. Global conventions (apply to every file)

1. **Breadcrumb nav line** — the first line of every file *except* `readme.md`:
   - `patterns/patterns.md` → `[← Repo Home](../readme.md)`
   - `patterns/00-foundations.md` → `[← Patterns Index](patterns.md) · [Repo Home](../readme.md)`
   - any `patterns/NN-topic/*.md` → `[← Patterns Index](../patterns.md) · [Repo Home](../readme.md)`
   Follow the breadcrumb with a blank line, then the `#`/`##` heading.
2. **Topic heading** — every file inside a topic folder uses `## N. Topic Name` (e.g. `## 1. Arrays & Hashing`), where `N` is the topic number without a leading zero and the name matches the topic table. `01-basics.md` is the exception: it uses `# Basics — Topic Name` (H1).
3. **Tone** — warm, plain-English, second person ("you"). `01-basics` is the gentlest (assumes zero coding); `02-pattern` is terse and reference-like; `03`/`05` are explanatory; `04` is bare problems only.
4. **Code fences** — always ```python```. Use `# =>` inline comments to show expected output in beginner examples. Keep code idiomatic and minimal.
5. **Complexity notation** — wrap Big-O in backticks: `O(n)`. End pattern entries with **Time complexity** and **Space complexity** lines.
6. **LeetCode references** — write `LC <number>`. In problem tables, link the number to `https://leetcode.com/problems/<slug>/`.
7. **Horizontal rules** (`---`) separate major sections. Every topic file ends with a trailing `---`.
8. **Cross-links** use relative paths and, within `02-pattern.md`, GitHub-style anchors (e.g. `[Hash Set](#12-hash-set-membership--dedup)`).
9. **No emoji** except the deliberate ones already used: breadcrumb `←`, the ✅ "You're ready when you can…" section in basics, ⚠️ for traps, 📈 / 📄 sparingly in the index. Do not add others.

### 4. File-by-file schemas

#### 4.1 `readme.md` (repo landing page)

H1 title + tagline blockquote, then these sections in order: **Overview** · **Learning Philosophy** (with two ASCII flow diagrams: the naive loop vs. this guide's loop) · **Repository Structure** (an ASCII tree + pointer to `patterns/patterns.md`) · **The Five Files In Every Topic Folder** (describe each of `01`–`05`) · **Study Workflow** (ASCII flow) · **Suggested Weekly Schedule** (Mon–Sun table) · **Covered Topics** (bulleted list of all 18) · **Recommended Study Rules** · **Goals** · **Acknowledgements** (credits the NeetCode 250 roadmap). No breadcrumb (this is the root). ~250 lines.

#### 4.2 `patterns/patterns.md` (index)

Breadcrumb `[← Repo Home](../readme.md)`. H1 + tagline. Sections: **Step 0 — Read This First** (links `00-foundations.md`) · **How Each Topic Folder Is Structured** (a 5-row table mapping each filename to its role and contents, plus the study-workflow sentence and the 30-minute practice rule) · **Topics** (a table with columns `#` | `Topic` | `Basics` | `Pattern` | `Guided` | `Practice` | `Solutions`, one row per topic, every cell linking to the relevant file) · **Suggested Order** (explains the numbering = NeetCode roadmap order).

#### 4.3 `patterns/00-foundations.md` (Big-O primer)

Breadcrumb, then `# Foundations — Big-O & Complexity (read this first)`. Beginner-friendly, no prior code needed. Sections: **Where this fits** (shows the reading path `00-foundations → pick a topic → 01-basics → 02-pattern → 03 → 04 → 05`) · **Why we measure "how slow" a program is** (phone-book analogy, defines `n`) · **Counting "steps"** (runnable `O(n)` sum example) · **The common complexity classes** (a table O(1)→O(n!) with "steps for n = 1,000,000" and typical source, plus an ASCII growth chart) · seeing `O(n²)` and `O(log n)` in code · **How to read the labels in this guide** (Time vs Space, the time-space trade-off) · **A few honest simplifications** (worst case, drop constants, growth not seconds) · **Try it yourself** (4 questions with answers) · ✅ **You're ready when you can…**

#### 4.4 `NN/01-basics.md` — "Start here" fundamentals

Breadcrumb, then `# Basics — Topic Name`. Written for a **complete beginner**. Standard skeleton:

- Friendly intro paragraph.
- `## Where this fits` — restates the 5-file reading order for the folder.
- `## Before you start` — a blockquote pointing back to the Big-O primer and/or prerequisite earlier topics; states what prior knowledge is assumed.
- Teaching sections with small **runnable** Python examples building up the exact Python + data-structure knowledge this topic needs (create/input the data, iterate it, the core building blocks introduced where first needed). Topic 1 assumes nothing; each later topic recaps what it reuses and links back, only teaching what's new.
- `## Try it yourself` — a handful of no-stakes exercises.
- `## ✅ You're ready when you can…` — a checklist of concrete skills, closing with a pointer to `02-pattern.md`.

#### 4.5 `NN/02-pattern.md` — the concept handbook (no specific problems)

Breadcrumb, then `## N. Topic Name` and a 1–3 sentence topic summary. Then one `### N.M Sub-pattern Name` block per sub-pattern (see the manifest). **Every sub-pattern block contains, in this order, these bold-labelled sections:**

```
**Recognition clues**    — bulleted "when you see X" triggers
**Intuition**            — why the technique works, prose
**Generic algorithm**    — numbered language-agnostic steps
**Python template**      — a ```python``` reusable skeleton function
**Time complexity**      — `O(...)`.
**Space complexity**     — `O(...)`.
**Common mistakes**      — bullets
**Variations**           — bullets
**Related patterns**     — bullets, cross-linking other sub-patterns/topics via anchors
```

No LeetCode problems are solved here — concepts only.

#### 4.6 `NN/03-guided-solutions.md` — the curated course

Breadcrumb, `## N. Topic Name`, a one-paragraph framing. Then one `### Problem Name (LC X)` block per guided problem (see manifest), each with these six bold bullets **in this order**:

```
- **Why this problem matters:** …
- **Which new idea it introduces:** …
- **What to focus on while reading the solution:** …
- **Key takeaway:** …
- **Common mistakes:** …
- **Recommended review schedule:** Day 1, Day 3, Day 7[, Day 21].
```

These problems are meant to be *studied* (read the solution first), so no full code is required here — the prose points the learner at the idea.

#### 4.7 `NN/04-practice.md` — the workbook (problems only)

Breadcrumb, `## N. Topic Name`, then a single Markdown table — **no hints, no solutions, no prose**:

```
| # | Problem | LC | Difficulty | One-line description |
|---|---------|----|-----------| ----|
| 1 | <name> | [LC <n>](https://leetcode.com/problems/<slug>/) | Easy/Medium/Hard | <one line> |
```

One row per practice problem from the manifest, then a trailing `---`.

#### 4.8 `NN/05-practice-solutions.md` — the answer key

Breadcrumb, `## N. Topic Name`, framing paragraph. One `### Problem Name (LC X) — Difficulty` block per practice problem (same problems, same order as `04-practice.md`), each with, in this order:

```
- **Pattern identification:** …
- **Recognition clues:** …
- **Step-by-step reasoning:** …
- **Complexity:** Time O(...), Space O(...).
- python: <annotated solution with brief inline comments>
- Common mistakes: …
- Alternative approaches: …
```

Focus every block on **why** the solution works.

### 5. The 18 topics (canonical names)

| # | Topic name (use verbatim) | Folder slug |
|---|---------------------------|-------------|
| 1 | Arrays & Hashing | `01-arrays-and-hashing` |
| 2 | Two Pointers | `02-two-pointers` |
| 3 | Sliding Window | `03-sliding-window` |
| 4 | Stack | `04-stack` |
| 5 | Binary Search | `05-binary-search` |
| 6 | Linked List | `06-linked-list` |
| 7 | Trees | `07-trees` |
| 8 | Tries | `08-tries` |
| 9 | Heap / Priority Queue | `09-heap-priority-queue` |
| 10 | Backtracking | `10-backtracking` |
| 11 | Intervals | `11-intervals` |
| 12 | Greedy | `12-greedy` |
| 13 | Graphs | `13-graphs` |
| 14 | Advanced Graphs | `14-advanced-graphs` |
| 15 | 1D Dynamic Programming | `15-1d-dynamic-programming` |
| 16 | 2D Dynamic Programming | `16-2d-dynamic-programming` |
| 17 | Bit Manipulation | `17-bit-manipulation` |
| 18 | Math & Geometry | `18-math-and-geometry` |

### 6. Content manifest

For each topic: the **sub-patterns** (headings for `02-pattern.md`), the **guided problems** (`03-guided-solutions.md`), and the **practice problems** (`04-practice.md` and, solved, `05-practice-solutions.md`). Difficulty and LC slug are given for practice problems; derive the LeetCode URL slug from the name where not obvious.

**Topic 1 — Arrays & Hashing**
- **Sub-patterns:** 1.1 Hash Map Lookups · 1.2 Hash Set (Membership & Dedup) · 1.3 Prefix Sum · 1.4 Frequency Counting
- **Guided:** Contains Duplicate (LC 217) · Two Sum (LC 1) · Group Anagrams (LC 49) · Top K Frequent Elements (LC 347) · Product of Array Except Self (LC 238)
- **Practice:** Majority Element (LC 169, Easy) · Longest Common Prefix (LC 14, Easy) · Product of Array Except Self (LC 238, Medium) · Valid Sudoku (LC 36, Medium) · Longest Consecutive Sequence (LC 128, Medium)

**Topic 2 — Two Pointers**
- **Sub-patterns:** 2.1 Opposite Ends · 2.2 Fast / Slow (Same Direction)
- **Guided:** Valid Palindrome (LC 125) · Two Sum II - Input Array Is Sorted (LC 167) · 3Sum (LC 15) · Container With Most Water (LC 11) · Trapping Rain Water (LC 42)
- **Practice:** Valid Palindrome II (LC 680, Easy) · Two Sum II — Input Array Is Sorted (LC 167, Medium) · 3Sum (LC 15, Medium) · 4Sum (LC 18, Medium) · Container With Most Water (LC 11, Medium)

**Topic 3 — Sliding Window**
- **Sub-patterns:** 3.1 Fixed-Size Window · 3.2 Dynamic / Variable-Size Window
- **Guided:** Best Time to Buy and Sell Stock (LC 121) · Longest Substring Without Repeating Characters (LC 3) · Longest Repeating Character Replacement (LC 424) · Minimum Window Substring (LC 76)
- **Practice:** Longest Repeating Character Replacement (LC 424, Medium) · Permutation in String (LC 567, Medium) · Minimum Window Substring (LC 76, Hard) · Sliding Window Maximum (LC 239, Hard)

**Topic 4 — Stack**
- **Sub-patterns:** 4.1 Basic Stack · 4.2 Monotonic Stack
- **Guided:** Valid Parentheses (LC 20) · Min Stack (LC 155) · Evaluate Reverse Polish Notation (LC 150) · Daily Temperatures (LC 739) · Largest Rectangle in Histogram (LC 84)
- **Practice:** Evaluate Reverse Polish Notation (LC 150, Medium) · Generate Parentheses (LC 22, Medium) · Daily Temperatures (LC 739, Medium) · Car Fleet (LC 853, Medium) · Largest Rectangle in Histogram (LC 84, Hard)

**Topic 5 — Binary Search**
- **Sub-patterns:** 5.1 Binary Search on an Array · 5.2 Binary Search on the Answer Space
- **Guided:** Binary Search (LC 704) · Search a 2D Matrix (LC 74) · Koko Eating Bananas (LC 875) · Find Minimum in Rotated Sorted Array (LC 153) · Search in Rotated Sorted Array (LC 33)
- **Practice:** Koko Eating Bananas (LC 875, Medium) · Find Minimum in Rotated Sorted Array (LC 153, Medium) · Search in Rotated Sorted Array (LC 33, Medium) · Time Based Key-Value Store (LC 981, Medium) · Median of Two Sorted Arrays (LC 4, Hard)

**Topic 6 — Linked List**
- **Sub-patterns:** 6.1 Fast & Slow Pointers · 6.2 In-Place Reversal · 6.3 Dummy Node
- **Guided:** Reverse Linked List (LC 206) · Merge Two Sorted Lists (LC 21) · Linked List Cycle (LC 141) · Remove Nth Node From End of List (LC 19) · Reorder List (LC 143)
- **Practice:** Reorder List (LC 143, Medium) · Remove Nth Node From End of List (LC 19, Medium) · Add Two Numbers (LC 2, Medium) · Copy List with Random Pointer (LC 138, Medium) · LRU Cache (LC 146, Medium)

**Topic 7 — Trees**
- **Sub-patterns:** 7.1 DFS (Pre / In / Post-Order) · 7.2 BFS (Level-Order) · 7.3 BST Properties
- **Guided:** Invert Binary Tree (LC 226) · Maximum Depth of Binary Tree (LC 104) · Same Tree (LC 100) · Binary Tree Level Order Traversal (LC 102) · Validate Binary Search Tree (LC 98)
- **Practice:** Binary Tree Right Side View (LC 199, Medium) · Count Good Nodes in Binary Tree (LC 1448, Medium) · Validate Binary Search Tree (LC 98, Medium) · Kth Smallest Element in a BST (LC 230, Medium) · Construct Binary Tree from Preorder and Inorder Traversal (LC 105, Medium)

**Topic 8 — Tries**
- **Sub-patterns:** 8.1 Prefix Tree
- **Guided:** Implement Trie (Prefix Tree) (LC 208) · Design Add and Search Words Data Structure (LC 211) · Word Search II (LC 212)
- **Practice:** Implement Trie (Prefix Tree) (LC 208, Medium) · Design Add and Search Words Data Structure (LC 211, Medium) · Word Search II (LC 212, Hard)

**Topic 9 — Heap / Priority Queue**
- **Sub-patterns:** 9.1 Top-K Elements · 9.2 Two Heaps (Running Median) · 9.3 Merge K Sorted
- **Guided:** Kth Largest Element in a Stream (LC 703) · Last Stone Weight (LC 1046) · K Closest Points to Origin (LC 973) · Task Scheduler (LC 621) · Find Median from Data Stream (LC 295)
- **Practice:** K Closest Points to Origin (LC 973, Medium) · Kth Largest Element in an Array (LC 215, Medium) · Task Scheduler (LC 621, Medium) · Design Twitter (LC 355, Medium) · Find Median from Data Stream (LC 295, Hard)

**Topic 10 — Backtracking**
- **Sub-patterns:** 10.1 Subsets · 10.2 Permutations · 10.3 Combinations · 10.4 Constraint Pruning
- **Guided:** Subsets (LC 78) · Combination Sum (LC 39) · Permutations (LC 46) · Word Search (LC 79) · N-Queens (LC 51)
- **Practice:** Subsets II (LC 90, Medium) · Combination Sum II (LC 40, Medium) · Word Search (LC 79, Medium) · Palindrome Partitioning (LC 131, Medium) · Letter Combinations of a Phone Number (LC 17, Medium)

**Topic 11 — Intervals**
- **Sub-patterns:** 11.1 Sort + Merge · 11.2 Sweep Line
- **Guided:** Insert Interval (LC 57) · Merge Intervals (LC 56) · Non-overlapping Intervals (LC 435) · Meeting Rooms II (LC 253)
- **Practice:** Insert Interval (LC 57, Medium) · Non-overlapping Intervals (LC 435, Medium) · Meeting Rooms II (LC 253, Medium) · Minimum Interval to Include Each Query (LC 1851, Hard)

**Topic 12 — Greedy**
- **Sub-patterns:** 12.1 Interval Scheduling · 12.2 Exchange Argument · 12.3 Kadane's Algorithm
- **Guided:** Maximum Subarray (LC 53) · Jump Game (LC 55) · Jump Game II (LC 45) · Gas Station (LC 134) · Hand of Straights (LC 846)
- **Practice:** Jump Game II (LC 45, Medium) · Gas Station (LC 134, Medium) · Hand of Straights (LC 846, Medium) · Partition Labels (LC 763, Medium) · Valid Parenthesis String (LC 678, Medium)

**Topic 13 — Graphs**
- **Sub-patterns:** 13.1 DFS / BFS Traversal · 13.2 Union-Find (Disjoint Set) · 13.3 Topological Sort (Kahn's)
- **Guided:** Number of Islands (LC 200) · Clone Graph (LC 133) · Rotting Oranges (LC 994) · Course Schedule (LC 207) · Pacific Atlantic Water Flow (LC 417)
- **Practice:** Rotting Oranges (LC 994, Medium) · Pacific Atlantic Water Flow (LC 417, Medium) · Course Schedule II (LC 210, Medium) · Redundant Connection (LC 684, Medium) · Word Ladder (LC 127, Hard)

**Topic 14 — Advanced Graphs**
- **Sub-patterns:** 14.1 Dijkstra · 14.2 Bellman-Ford · 14.3 Minimum Spanning Tree (Prim / Kruskal)
- **Guided:** Network Delay Time (LC 743) · Min Cost to Connect All Points (LC 1584) · Cheapest Flights Within K Stops (LC 787) · Swim in Rising Water (LC 778) · Alien Dictionary (LC 269)
- **Practice:** Network Delay Time (LC 743, Medium) · Min Cost to Connect All Points (LC 1584, Medium) · Cheapest Flights Within K Stops (LC 787, Medium) · Swim in Rising Water (LC 778, Hard) · Reconstruct Itinerary (LC 332, Hard)

**Topic 15 — 1D Dynamic Programming**
- **Sub-patterns:** 15.1 Top-Down Memoization · 15.2 Bottom-Up Tabulation · 15.3 Knapsack Basics
- **Guided:** Climbing Stairs (LC 70) · House Robber (LC 198) · House Robber II (LC 213) · Coin Change (LC 322) · Longest Increasing Subsequence (LC 300)
- **Practice:** House Robber II (LC 213, Medium) · Decode Ways (LC 91, Medium) · Coin Change (LC 322, Medium) · Longest Increasing Subsequence (LC 300, Medium) · Partition Equal Subset Sum (LC 416, Medium)

**Topic 16 — 2D Dynamic Programming**
- **Sub-patterns:** 16.1 Grid DP · 16.2 String DP (LCS / Edit Distance)
- **Guided:** Unique Paths (LC 62) · Longest Common Subsequence (LC 1143) · Coin Change II (LC 518) · Best Time to Buy and Sell Stock with Cooldown (LC 309) · Edit Distance (LC 72)
- **Practice:** Longest Common Subsequence (LC 1143, Medium) · Coin Change II (LC 518, Medium) · Target Sum (LC 494, Medium) · Edit Distance (LC 72, Medium) · Longest Increasing Path in a Matrix (LC 329, Hard)

**Topic 17 — Bit Manipulation**
- **Sub-patterns:** 17.1 XOR Tricks · 17.2 Masks & Subsets · 17.3 Bit Counting
- **Guided:** Single Number (LC 136) · Number of 1 Bits (LC 191) · Counting Bits (LC 338) · Reverse Bits (LC 190) · Missing Number (LC 268)
- **Practice:** Counting Bits (LC 338, Easy) · Reverse Bits (LC 190, Easy) · Missing Number (LC 268, Easy) · Sum of Two Integers (LC 371, Medium) · Reverse Integer (LC 7, Medium)

**Topic 18 — Math & Geometry**
- **Sub-patterns:** 18.1 Matrix Rotation · 18.2 GCD / LCM · 18.3 Fast Power
- **Guided:** Plus One (LC 66) · Happy Number (LC 202) · Rotate Image (LC 48) · Spiral Matrix (LC 54) · Set Matrix Zeroes (LC 73)
- **Practice:** Spiral Matrix (LC 54, Medium) · Set Matrix Zeroes (LC 73, Medium) · Happy Number (LC 202, Easy) · Pow(x, n) (LC 50, Medium) · Multiply Strings (LC 43, Medium)

### 7. Suggested generation order

1. Create the folder tree from §2.
2. Write `patterns/00-foundations.md` (§4.3) — it's referenced everywhere.
3. For each topic 1→18, in order, write its five files using the schemas in §4 and the manifest in §6. Topic 1's `01-basics.md` must assume zero prior knowledge; later `01-basics.md` files recap prerequisites and link back.
4. Write `patterns/patterns.md` (§4.2) once all topic paths exist so links resolve.
5. Write `readme.md` (§4.1) last.
6. Run the acceptance checklist (§8).

### 8. Acceptance checklist

- [ ] 93 Markdown files exist at exactly the paths in §2.
- [ ] Every file except `readme.md` opens with the correct breadcrumb (§3.1).
- [ ] Each topic's five files use `## N. Topic Name` (basics uses `# Basics — ...`).
- [ ] `02-pattern.md` sub-pattern headings match §6 exactly, and each block has all nine labelled sections in order (§4.5).
- [ ] `03`/`04`/`05` problem sets match §6 (same problems, same order across `04` and `05`).
- [ ] `04-practice.md` contains only the problem table — no hints or solutions.
- [ ] Every internal link resolves; `patterns.md` links to all 90 topic files.
- [ ] All code fences are `python`; complexity lines present where §4 requires.
- [ ] No stray emoji beyond the sanctioned set (§3.9).

Regenerating from this blueprint reproduces the repository's structure, conventions, and full problem coverage. Prose wording will vary; structure, schemas, topic names, sub-patterns, and problem lists will not.
