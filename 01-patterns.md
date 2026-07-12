## Pattern: Hash Map Lookup

### Recognition Clues

### Mental Model

### Intuition

### Generic Algorithm

### Python Template

### Complexity

### Common Mistakes

### Variations

### Related Problems

### Similar Patterns

### When NOT to Use It

# 01-patterns.md

# LeetCode Pattern Handbook

> **Purpose:** This handbook teaches the reusable algorithmic patterns that appear throughout the NeetCode 250 roadmap. The focus is on recognizing *when* to apply a pattern and *why* it works, rather than memorizing individual solutions.

---

# Table of Contents

1. How to Use This Handbook
2. Pattern Recognition Framework
3. Complexity Cheat Sheet
4. Arrays & Hashing
5. Two Pointers
6. Sliding Window
7. Stack
8. Binary Search
9. Linked Lists
10. Trees
11. Tries
12. Heap / Priority Queue
13. Backtracking
14. Intervals
15. Greedy
16. Graphs
17. Advanced Graphs
18. Dynamic Programming (1D)
19. Dynamic Programming (2D)
20. Bit Manipulation
21. Math & Geometry
22. Pattern Recognition Cheat Sheet
23. Interview Decision Tree

---

# How to Use This Handbook

This file is **not** a collection of LeetCode solutions.

Instead, it teaches the relatively small set of algorithmic ideas that repeatedly appear across hundreds of interview problems.

For every new pattern:

1. Read the recognition clues.
2. Understand the intuition.
3. Learn the generic algorithm.
4. Memorize the template—not the code.
5. Implement it from scratch.
6. Practice several variations.

If you can recognize a pattern, the implementation usually becomes much easier.

---

# Pattern Recognition Framework

Before writing any code, ask these questions:

### 1. What is the input?

Examples:

* Array
* String
* Linked List
* Tree
* Graph
* Matrix

---

### 2. What is being optimized?

Examples:

* Maximum
* Minimum
* Shortest
* Longest
* Earliest
* Latest

Optimization problems often suggest:

* Sliding Window
* Binary Search
* Dynamic Programming
* Greedy

---

### 3. What operations are repeated?

Examples:

* Searching
* Counting
* Merging
* Traversing
* Sorting

Repeated lookups often indicate a hash-based solution.

---

### 4. Are previous results useful?

If yes, consider:

* Prefix Sum
* Dynamic Programming
* Memoization

---

### 5. Does the input have structure?

Examples:

* Sorted
* Nearly sorted
* Binary tree
* Directed graph
* Cyclic graph

The structure often narrows down the possible approaches immediately.

---

# Complexity Cheat Sheet

| Operation     | Data Structure | Average Time |
| ------------- | -------------- | -----------: |
| Lookup        | HashMap        |         O(1) |
| Insert        | HashMap        |         O(1) |
| Delete        | HashMap        |         O(1) |
| Lookup        | Array          |         O(1) |
| Search        | Array          |         O(n) |
| Push/Pop      | Stack          |         O(1) |
| Push/Pop      | Queue          |         O(1) |
| Push/Pop      | Heap           |     O(log n) |
| Binary Search | Sorted Array   |     O(log n) |
| DFS/BFS       | Graph          |     O(V + E) |

---

# Arrays & Hashing

Arrays and hash tables form the foundation of many interview problems. Most beginners underuse hash maps and end up with quadratic solutions where a linear solution is possible.

The key idea is simple:

> **Spend extra memory to save time.**

---

## Pattern 1 — Hash Map Lookup

### Recognition Clues

Look for phrases such as:

* Find two numbers...
* Previous occurrence...
* Already seen...
* Duplicate...
* Frequency...
* Count occurrences...
* Lookup by value...
* Complement...

If a problem requires repeatedly searching through previously seen values, a hash map or hash set is often the right tool.

---

### Mental Model

Imagine carrying a notebook while walking through the array.

Instead of searching the entire array every time, you write down important information as you go.

When you encounter a new value, you first check your notebook.

If the information is already there, you can answer immediately.

Otherwise, you record the current value and continue.

---

### Generic Algorithm

1. Create an empty hash map or hash set.
2. Traverse the array once.
3. Check whether the required information already exists.
4. If yes, return the answer.
5. Otherwise, store the current information.
6. Continue until the traversal ends.

---

### Generic Python Template

```python
seen = {}

for i, value in enumerate(nums):

    # Check existing information
    if value in seen:
        ...

    # Store current information
    seen[value] = i
```

---

### Complexity

Time: **O(n)**

Space: **O(n)**

---

### Common Mistakes

* Searching the array instead of the hash map.
* Updating the map before checking when the order matters.
* Forgetting that duplicate keys overwrite previous values.
* Using a list when constant-time lookup is required.

---

### Variations

* Value → Index
* Value → Frequency
* Value → Boolean
* Character → Count
* Prefix Sum → Index
* Difference → Count

Learning these variations makes many seemingly different problems feel familiar.

---

### Representative Problems

This pattern appears in problems involving:

* Two Sum
* Contains Duplicate
* Valid Anagram
* Group Anagrams
* Top K Frequent Elements
* Longest Consecutive Sequence
* Isomorphic Strings

(You'll study these in `02-guided-learning.md`.)

---

### When NOT to Use It

Avoid this pattern when:

* The input is already sorted and a two-pointer solution is more efficient.
* Constant extra memory is required.
* The problem depends on ordering rather than membership.

---

### Interview Checklist

Before using a hash map, ask yourself:

* Do I need fast lookup?
* Am I repeatedly searching for previous values?
* Can I trade memory for speed?
* Can one traversal solve the problem?

If most answers are **yes**, a hash-based solution is a strong candidate.

---

## Pattern 2 — Hash Set Membership (Coming Next)

The next pattern builds on the same idea but focuses on fast existence checks rather than storing associated values.
