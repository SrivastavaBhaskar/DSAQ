[← Patterns Index](patterns.md) · [Repo Home](../readme.md)

<!-- nav:top -->
**Next ▶:** [Arrays & Hashing — Basics](01-arrays-and-hashing/01-basics.md)

# Foundations — Big-O & Complexity (read this first)

You don't need to know how to code to read this page. All you need is curiosity about one question: *if a program has to do more work, how much slower does it get?* Everything else in this guide leans on the vocabulary built here, so it's worth ten quiet minutes now.

---

## Where this fits

This file is the only thing you read before picking a topic. After this, the path is:

```
00-foundations.md → pick a topic folder → 01-basics.md → 02-pattern.md → 03-guided-solutions.md → 04-practice.md → 05-practice-solutions.md
```

Every topic's `02-pattern.md` will casually say things like "this runs in `O(n)` time," and this page is where that phrase gets its meaning.

---

## Why we measure "how slow" a program is

Imagine two ways to find a name in a phone book:

- **Flip through page by page** from the front until you find it.
- **Open to the middle**, see whether the name comes before or after, and repeat on the correct half.

For a phone book with 10 names, both methods feel instant. For a phone book with 10 million names, the first method could mean flipping through millions of pages; the second finds any name in about 24 comparisons. The *difference in strategy* — not the speed of your fingers — is what determines how the search scales.

We call the size of the input `n`. In the phone book example, `n` is the number of names. In code, `n` is usually the length of a list, string, or the number of nodes in a tree/graph. Big-O notation describes how the number of steps (or amount of memory) grows *as `n` grows*, ignoring the exact hardware.

---

## Counting "steps"

Here's a tiny, runnable example. Suppose we sum every number in a list:

```python
def sum_list(nums: list[int]) -> int:
    total = 0
    for num in nums:          # runs once per element
        total += num
    return total

print(sum_list([1, 2, 3, 4, 5]))  # => 15
```

The loop body runs once for every element. If `nums` has 5 elements, the loop runs 5 times. If it has 5 million elements, the loop runs 5 million times. The number of steps grows *linearly* with `n` — we write this as `O(n)`.

Compare that to just returning the first element:

```python
def first_element(nums: list[int]) -> int:
    return nums[0]
```

This takes exactly one step no matter how long `nums` is. That's `O(1)` — "constant time."

---

## The common complexity classes

| Notation | Name | Steps for `n = 1,000,000` | Typical source |
|---|---|---|---|
| `O(1)` | Constant | 1 | array index, hash map lookup |
| `O(log n)` | Logarithmic | ~20 | binary search, balanced tree height |
| `O(n)` | Linear | 1,000,000 | single loop over the input |
| `O(n log n)` | Linearithmic | ~20,000,000 | efficient sorting (merge sort, `sorted()`) |
| `O(n²)` | Quadratic | 1,000,000,000,000 | nested loop over the same input |
| `O(2ⁿ)` | Exponential | astronomically large | trying every subset |
| `O(n!)` | Factorial | astronomically larger | trying every permutation |

An ASCII sketch of how fast these grow relative to each other:

```
steps
  ^
  |                                            O(n!)
  |                                      O(2ⁿ)
  |                              O(n²)
  |                     O(n log n)
  |             O(n)
  |     O(log n)
  | O(1)
  +----------------------------------------------> n
```

The lower a curve sits, the more input it can handle before becoming too slow to use.

### Seeing `O(n²)` in code

Nested loops over the same collection multiply, they don't add:

```python
def has_duplicate_pair(nums: list[int]) -> bool:
    for i in range(len(nums)):
        for j in range(len(nums)):
            if i != j and nums[i] == nums[j]:
                return True
    return False
```

For each of the `n` outer iterations, the inner loop runs `n` times too: `n * n = O(n²)`. (You'll see in `01-arrays-and-hashing` how a hash set turns this into `O(n)`.)

### Seeing `O(log n)` in code

Any process that **throws away half the remaining work each step** is logarithmic:

```python
def binary_search(nums: list[int], target: int) -> int:
    lo, hi = 0, len(nums) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1
```

Each iteration halves the search space, so the number of iterations to shrink `n` items down to 1 is `log₂(n)`.

---

## How to read the labels in this guide

Every pattern and solution in this guide ends with two lines:

- **Time complexity** — how the number of operations grows with input size `n` (and sometimes a second variable, like `m` for a second string or `k` for a heap size).
- **Space complexity** — how the *extra* memory used (beyond the input itself) grows with `n`. A hash map that stores one entry per element is `O(n)` space; a few extra variables is `O(1)` space.

There's often a **time–space trade-off**: you can frequently make code faster by using more memory to remember results (a hash map, a `memo` dictionary) instead of recomputing them. You'll see this trade-off explicitly in `01-arrays-and-hashing` and again throughout `15-1d-dynamic-programming`.

---

## A few honest simplifications

- Complexities in this guide describe the **worst case** unless stated otherwise — the input that makes the algorithm work hardest.
- We **drop constants**: an algorithm that does `2n` steps and one that does `n` steps are both `O(n)`, because the *shape* of growth is what matters, not a fixed multiplier.
- Big-O describes **growth, not seconds**. An `O(n²)` algorithm can still be faster than an `O(n)` one for small `n` — the notation only tells you what happens as `n` gets large.

---

## Try it yourself

1. A function loops over a list once, then loops over it again separately (not nested). What's the time complexity?
   <br>*Answer: `O(n) + O(n) = O(2n)`, which we simplify to `O(n)`.*
2. A function has three nested loops, each running `n` times. What's the time complexity?
   <br>*Answer: `O(n³)`.*
3. A function stores one boolean per input element in a `set`. What's the space complexity?
   <br>*Answer: `O(n)`.*
4. Which is faster for very large `n`: `O(n log n)` or `O(n²)`?
   <br>*Answer: `O(n log n)` — it grows much more slowly.*

---

## ✅ You're ready when you can…

- [ ] Explain, in your own words, what `n` represents in a Big-O expression.
- [ ] Look at a single loop and identify it as `O(n)`.
- [ ] Look at nested loops over the same input and identify `O(n²)`.
- [ ] Look at a "halving" loop (like binary search) and identify `O(log n)`.
- [ ] Explain the difference between time complexity and space complexity.

When all of those feel comfortable, head to [`patterns.md`](patterns.md) and pick your first topic — start with **Arrays & Hashing** if you're going in order.

---

<!-- nav:bottom -->
**Next ▶:** [Arrays & Hashing — Basics](01-arrays-and-hashing/01-basics.md)
