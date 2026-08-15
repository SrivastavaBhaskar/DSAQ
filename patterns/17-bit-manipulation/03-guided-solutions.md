[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Bit Manipulation — Pattern](02-pattern.md) · **Next ▶:** [Bit Manipulation — Practice](04-practice.md)

## 17. Bit Manipulation

Each entry below ends with a short **Sketch** — enough code to see the shape of the idea, not a full annotated walkthrough (that's what `05-practice-solutions.md` is for).

---

### Single Number (LC 136)

- **Why this problem matters:** it's the direct, textbook application of XOR's self-cancellation property, and the problem the technique is named for.
- **Which new idea it introduces:** using a single running XOR accumulator to solve in `O(1)` space what looks like it should need a hash set (`O(n)` space).
- **What to focus on while reading the solution:** convince yourself, using XOR's three properties from `01-basics.md`, why the *order* elements appear in doesn't matter — XOR is commutative and associative, so every pair cancels regardless of position.
- **Key takeaway:** whenever a problem's expected space complexity is `O(1)` and involves "everything is paired except one," check for an XOR trick before reaching for a hash set.
- **Common mistakes:** defaulting to a `Counter`/hash-set approach purely out of habit, missing the intended `O(1)`-space technique.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def single_number(nums: list[int]) -> int:
    result = 0
    for num in nums:
        result ^= num
    return result
```

---

### Number of 1 Bits (LC 191)

- **Why this problem matters:** it's the introductory bit-counting problem, and the natural place to learn the `n & (n-1)` trick.
- **Which new idea it introduces:** clearing the lowest set bit with `n & (n-1)`, which lets you count only as many times as there are 1-bits, rather than checking every bit position regardless of how many are actually set.
- **What to focus on while reading the solution:** trace `n & (n-1)` on a small binary number by hand (e.g. `0b1100`) to see exactly which bit gets cleared and why.
- **Key takeaway:** `n & (n-1)` is worth memorizing outright — it appears constantly across bit-counting and power-of-two-related problems.
- **Common mistakes:** looping over a fixed 32 bit positions and checking each with `(n >> i) & 1` — correct, but strictly more iterations than necessary compared to the `n & (n-1)` approach when few bits are set.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def hamming_weight(n: int) -> int:
    count = 0
    while n:
        n &= n - 1        # clears the lowest set bit
        count += 1
    return count
```

---

### Counting Bits (LC 338)

- **Why this problem matters:** it combines bit counting with dynamic programming, showing that "compute this for every number from 0 to n" is often an `O(n)` DP problem in disguise, not `n` independent `O(log n)` computations.
- **Which new idea it introduces:** the relationship `bits[i] = bits[i >> 1] + (i & 1)` — every number's bit count can be derived from a smaller number's *already-computed* bit count, plus a single bit check.
- **What to focus on while reading the solution:** notice `i >> 1` is exactly `i` with its last bit removed — so its bit count, if already computed, tells you almost everything about `i`'s bit count except for that one last bit.
- **Key takeaway:** whenever a problem asks for a bit-related (or generally numeric) property across an entire range `0..n`, look for a DP recurrence relating each number to a smaller, already-computed one, rather than recomputing from scratch for each.
- **Common mistakes:** calling `count_set_bits` (via the `n & (n-1)` trick) independently for every number from 0 to n, which works but is `O(n log n)` instead of the DP approach's `O(n)`.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def count_bits(n: int) -> list[int]:
    bits = [0] * (n + 1)
    for i in range(1, n + 1):
        bits[i] = bits[i >> 1] + (i & 1)
    return bits
```

---

### Reverse Bits (LC 190)

- **Why this problem matters:** it's the standard exercise in directly manipulating a fixed-width integer's binary structure, bit by bit.
- **Which new idea it introduces:** building a result by repeatedly shifting it left and inserting the next extracted bit from the input, processing the input from its lowest bit to its highest.
- **What to focus on while reading the solution:** notice the loop runs exactly 32 times (or whatever fixed width the problem specifies) regardless of how many bits are actually set — unlike bit-counting, bit-reversal must consider every position, since even 0-bits affect the reversed result's structure.
- **Key takeaway:** not every bit manipulation problem benefits from a "skip the zero bits" trick like `n & (n-1)` — reversal fundamentally needs to visit every fixed position.
- **Common mistakes:** converting to a string, reversing the string, and converting back — this works and is a legitimate simpler alternative in Python, but doesn't build the direct bit-manipulation intuition the problem is meant to teach.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def reverse_bits(n: int) -> int:
    result = 0
    for _ in range(32):
        result = (result << 1) | (n & 1)
        n >>= 1
    return result
```

---

### Missing Number (LC 268)

- **Why this problem matters:** it shows a second, distinct application of XOR's cancellation trick — here canceling matched index/value pairs instead of matched duplicate values.
- **Which new idea it introduces:** XOR-ing every index `0..n` together with every value in the array — since the array contains all numbers `0..n` except one, every number that *is* present cancels with its corresponding index, leaving only the missing number.
- **What to focus on while reading the solution:** notice the array has `n` elements but represents the range `0..n` (which has `n+1` numbers) — this size mismatch is exactly what encodes "one number is missing," and is why the index range must explicitly include `n` even though the array's own indices only go up to `n-1`.
- **Key takeaway:** XOR-cancellation isn't limited to "find the unpaired value" — it generalizes to "find the unpaired match between two related sequences" (here, indices and values), as long as you can define what should cancel.
- **Common mistakes:** only XOR-ing the array's elements without also including the full index range `0..n`, which fails to encode the missing number's contribution at all.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def missing_number(nums: list[int]) -> int:
    result = len(nums)              # account for index n up front
    for i, num in enumerate(nums):
        result ^= i ^ num
    return result
```

---

<!-- nav:bottom -->
**◀ Previous:** [Bit Manipulation — Pattern](02-pattern.md) · **Next ▶:** [Bit Manipulation — Practice](04-practice.md)
