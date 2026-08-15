# LeetCode Patterns — A Pattern-Based Guide to the NeetCode 250

> *Learn algorithms by mastering patterns, not memorizing solutions.*

---

## Overview

This repository is a self-contained, 100%-Markdown study guide for technical interview preparation. It's organized around the [NeetCode 250](https://neetcode.io/) roadmap, but instead of presenting problems in isolation, it groups them **by pattern** — 18 topics, each covering one recurring algorithmic technique (Two Pointers, Sliding Window, Backtracking, Dynamic Programming, and so on).

There's no code to run and no build system. Every example is a small, readable Python 3 snippet meant to be read, not executed as part of a pipeline. The guide is written for anyone from a complete beginner (no prior coding assumed in the very first topic) through someone actively prepping for interviews.

The mission of every problem covered here is to answer three questions:

1. **What pattern is this?**
2. **How does the pattern work?**
3. **How do I recognize it in a new problem I haven't seen before?**

Memorizing 250 individual solutions doesn't transfer to problem #251. Recognizing "this is a sliding window problem" does.

---

## Learning Philosophy

Most people study LeetCode problems one at a time, in whatever order a list hands them:

```
See a random problem
        │
        ▼
Struggle, or look up the solution
        │
        ▼
Memorize this specific solution
        │
        ▼
See a slightly different problem next week
        │
        ▼
Start over, from scratch  ──┐
        ▲                   │
        └───────────────────┘
```

This guide follows a different loop — learn the *pattern* first, then see it applied across several problems, so recognition transfers:

```
Learn the underlying pattern
        │
        ▼
See it applied in several guided examples
        │
        ▼
Practice recognizing + applying it yourself
        │
        ▼
See a new, unfamiliar problem
        │
        ▼
Recognize the pattern instantly  ──┐
        ▲                          │
        └──────────────────────────┘
```

---

## Repository Structure

```
DSAQ/
├── readme.md                              ← you are here
├── REPOSITORY-BLUEPRINT.md                ← full build spec for this repo
└── patterns/
    ├── patterns.md                        ← index of all 18 topics, start here
    ├── 00-foundations.md                  ← Big-O primer, read once up front
    ├── 01-arrays-and-hashing/
    ├── 02-two-pointers/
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
    └── 18-math-and-geometry/
```

Head to [`patterns/patterns.md`](patterns/patterns.md) for the full index with links to every file.

---

## The Five Files In Every Topic Folder

Every one of the 18 topic folders contains exactly the same five files, meant to be read in order:

- **`01-basics.md`** — "Start here." The raw Python and data-structure knowledge this specific topic needs, taught from scratch (topic 1) or recapped and linked back to earlier topics (everywhere else). Gentle, assumes very little.
- **`02-pattern.md`** — The concept handbook. Every sub-pattern in the topic, covered with recognition clues, intuition, a generic language-agnostic algorithm, a reusable Python template, time/space complexity, common mistakes, variations, and related patterns. No specific LeetCode problems are solved here — concepts only.
- **`03-guided-solutions.md`** — The curated course. A handful of classic problems, each explained in terms of why it matters, what new idea it introduces, what to focus on, a key takeaway, common mistakes, and a spaced-repetition review schedule.
- **`04-practice.md`** — The workbook. A bare table of problems: name, LeetCode link, difficulty, one-line description. No hints, no solutions — you solve these yourself.
- **`05-practice-solutions.md`** — The answer key. The same problems from `04`, fully solved and explained, with an emphasis on *why* the solution works, not just what the code does.

---

## Study Workflow

```
┌─────────────────┐
│ 00-foundations   │  (once, up front)
└────────┬─────────┘
         ▼
┌─────────────────┐
│   01-basics      │
└────────┬─────────┘
         ▼
┌─────────────────┐
│   02-pattern     │
└────────┬─────────┘
         ▼
┌─────────────────────┐
│ 03-guided-solutions  │
└────────┬─────────────┘
         ▼
┌─────────────────┐        give yourself
│  04-practice     │  ───►  a real 30 minutes
└────────┬─────────┘        before peeking
         ▼
┌───────────────────────┐
│ 05-practice-solutions  │
└────────────────────────┘
```

---

## Suggested Weekly Schedule

A reasonable pace for working through the whole guide over about 9 weeks, two topics per week:

| Day | Focus |
|-----|-------|
| Monday | New topic's `01-basics` + `02-pattern` |
| Tuesday | New topic's `03-guided-solutions` |
| Wednesday | New topic's `04-practice` (attempt) + `05-practice-solutions` (review) |
| Thursday | Second topic's `01-basics` + `02-pattern` |
| Friday | Second topic's `03-guided-solutions` |
| Saturday | Second topic's `04-practice` + `05-practice-solutions` |
| Sunday | Spaced review of Day-3/Day-7/Day-21 problems flagged in earlier `03-guided-solutions` files, or rest |

Adjust freely — the guide has no dependencies on a calendar, only on the topic order suggested in `patterns/patterns.md`.

---

## Covered Topics

1. Arrays & Hashing
2. Two Pointers
3. Sliding Window
4. Stack
5. Binary Search
6. Linked List
7. Trees
8. Tries
9. Heap / Priority Queue
10. Backtracking
11. Intervals
12. Greedy
13. Graphs
14. Advanced Graphs
15. 1D Dynamic Programming
16. 2D Dynamic Programming
17. Bit Manipulation
18. Math & Geometry

---

## Recommended Study Rules

- **Read `00-foundations.md` once, before anything else.** Every later file assumes you're comfortable with `O(n)`-style notation.
- **Don't skip `01-basics.md`, even if a topic looks familiar.** It often introduces the exact Python idiom (like `heapq`'s min-heap-only behavior, or the dummy-node trick) that the rest of the folder assumes.
- **Give yourself a genuine attempt on `04-practice.md` before reading `05-practice-solutions.md`.** Thirty real minutes of productive struggle is where the pattern actually sticks.
- **Follow the spaced-review schedule in `03-guided-solutions.md`.** Day 1 / Day 3 / Day 7 (/ Day 21) review isn't decoration — it's what moves a pattern from "I understood it once" to "I recognize it instantly."
- **When you get a guided or practice problem wrong, ask why *the pattern* didn't come to mind, not just why the code was wrong.** The goal is recognition, not this one problem's solution.

---

## Goals

By the end of this guide, you should be able to:

- Look at an unfamiliar problem and identify, within a minute or two, which of the 18 patterns (or which combination of them) applies.
- Recite the generic algorithm and complexity for any sub-pattern from memory, without needing to look it up.
- Explain *why* a technique works, not just recite the steps — especially for greedy and DP problems, where "why is this correct" is the actual hard part.
- Walk into a technical interview with a mental toolkit organized by pattern, instead of a pile of memorized individual solutions.

---

## Acknowledgements

The topic list, ordering, and problem selection in this guide are built around the excellent [NeetCode 250](https://neetcode.io/) roadmap. This repository is an independent, from-scratch study guide inspired by that roadmap's structure — all explanations, code, and prose here are original.

---
