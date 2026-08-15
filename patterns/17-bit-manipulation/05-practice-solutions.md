[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Bit Manipulation — Practice](04-practice.md) · **Next ▶:** [Math & Geometry — Basics](../18-math-and-geometry/01-basics.md)

## 17. Bit Manipulation

---

### Single Number (LC 136) — Easy

- **Pattern identification:** XOR Tricks (§17.1), the foundational template.
- **Recognition clues:** "every element appears twice except one" with an implied `O(1)`-space expectation is the signature XOR-cancellation setup.
- **Step-by-step reasoning:** XOR every element together into a running accumulator. Every value that appears twice cancels itself out (`x ^ x == 0`), and XOR-ing with `0` changes nothing, so whatever remains after processing the whole array is the one unpaired value.
- **Complexity:** Time `O(n)`, Space `O(1)`.
- python:
```python
def single_number(nums: list[int]) -> int:
    result = 0
    for num in nums:
        result ^= num
    return result
```
- Common mistakes: reaching for a `Counter`/hash-set approach out of habit, which works (`O(n)` space) but misses the `O(1)`-space technique the problem is testing for.
- Alternative approaches: sorting the array and checking adjacent pairs also works (`O(n log n)` time, `O(1)` extra space if sorting in place), but is strictly slower than the linear XOR scan.

---

### Number of 1 Bits (LC 191) — Easy

- **Pattern identification:** Bit Counting (§17.3), the `n & (n-1)` template.
- **Recognition clues:** "count the number of set bits" is the direct definition of this sub-pattern.
- **Step-by-step reasoning:** repeatedly clear the lowest set bit with `n &= n - 1`, counting how many clears it takes to reach `0` — that count is exactly the number of 1-bits, since each clear removes precisely one.
- **Complexity:** Time `O(number of set bits)`, at most `O(32)`, Space `O(1)`.
- python:
```python
def hamming_weight(n: int) -> int:
    count = 0
    while n:
        n &= n - 1
        count += 1
    return count
```
- Common mistakes: looping over all 32 fixed bit positions and checking each with `(n >> i) & 1` — correct, but does more work than necessary whenever most bits are 0, unlike the `n & (n-1)` approach which only loops once per set bit.
- Alternative approaches: `bin(n).count("1")` is a concise Python one-liner that relies on string conversion — correct and fast in practice, but doesn't build the underlying bit-manipulation intuition.

---

### Counting Bits (LC 338) — Easy

- **Pattern identification:** Bit Counting (§17.3), DP relationship over a range.
- **Recognition clues:** "for every number from 0 to n" is the signal to look for a DP recurrence instead of `n` independent computations.
- **Step-by-step reasoning:** `bits[i] = bits[i >> 1] + (i & 1)` — `i >> 1` removes `i`'s lowest bit, and its bit count is already computed; adding back `i & 1` (whether that removed bit was a 1) completes the count for `i`.
- **Complexity:** Time `O(n)`, Space `O(n)` for the output.
- python:
```python
def count_bits(n: int) -> list[int]:
    bits = [0] * (n + 1)
    for i in range(1, n + 1):
        bits[i] = bits[i >> 1] + (i & 1)
    return bits
```
- Common mistakes: computing each entry independently with the `n & (n-1)` trick (correct, but `O(n log n)` instead of this DP's `O(n)`).
- Alternative approaches: `bin(i).count("1")` for each `i` is a concise one-liner in Python, but relies on string conversion and doesn't build the DP-recurrence intuition.

---

### Power of Two (LC 231) — Easy

- **Pattern identification:** Bit Counting (§17.3), the `n & (n-1)` trick applied as a structural check rather than a count.
- **Recognition clues:** a power of two has exactly one bit set in its binary representation (`1`, `10`, `100`, ...) — "exactly one bit set" is precisely what `n & (n-1) == 0` detects, since clearing the (only) set bit leaves nothing behind.
- **Step-by-step reasoning:** a positive integer is a power of two exactly when it has exactly one set bit. Clearing the lowest set bit with `n & (n - 1)` removes that one bit; if the result is `0`, there was only ever one bit to begin with. The positivity check (`n > 0`) is required separately, since `0` itself has no set bits and would otherwise pass the same test incorrectly.
- **Complexity:** Time `O(1)`, Space `O(1)`.
- python:
```python
def is_power_of_two(n: int) -> bool:
    return n > 0 and (n & (n - 1)) == 0
```
- Common mistakes: forgetting the `n > 0` guard, which would incorrectly classify `0` as a power of two (`0 & -1 == 0` in Python's arbitrary-precision arithmetic); repeatedly dividing by 2 in a loop and checking for a remainder — correct, but `O(log n)` instead of this `O(1)` bit trick.
- Alternative approaches: `bin(n).count("1") == 1` (combined with `n > 0`) checks the same property via string conversion — correct, but slower and less idiomatic than the direct bitwise check.

---

### Missing Number (LC 268) — Easy

- **Pattern identification:** XOR Tricks (§17.1), index/value cancellation.
- **Recognition clues:** "n distinct numbers from range 0 to n" with one missing is the signature XOR-cancellation setup between indices and values.
- **Step-by-step reasoning:** XOR every index from `0` to `n` together with every value in the array. Every present number cancels with its corresponding index; the missing number is left over uncancelled.
- **Complexity:** Time `O(n)`, Space `O(1)`.
- python:
```python
def missing_number(nums: list[int]) -> int:
    result = len(nums)          # account for index n, since indices only go 0..n-1
    for i, num in enumerate(nums):
        result ^= i ^ num
    return result
```
- Common mistakes: forgetting to include the final index `n` (initializing `result = len(nums)` handles this), since the array's own indices only naturally cover `0..n-1`.
- Alternative approaches: `sum(range(len(nums) + 1)) - sum(nums)` uses the arithmetic-series formula instead of XOR — equally valid and arguably simpler, though it doesn't demonstrate the XOR technique.

---

### Single Number II (LC 137) — Medium

- **Pattern identification:** XOR Tricks (§17.1), generalized from "count modulo 2" to "count modulo 3."
- **Recognition clues:** "every element appears three times except one" breaks plain XOR (which only cancels *pairs*, i.e. counts modulo 2) — the exact variation called out in `02-pattern.md`'s §17.1 Variations.
- **Step-by-step reasoning:** for each of the 32 bit positions independently, sum how many numbers in the array have that bit set. Since every number except the answer contributes a multiple of 3 to that sum, the sum modulo 3 reveals exactly whether the *answer* has that bit set (contributing 1 more than a multiple of 3) or not. Assembling the result bit by bit from these per-position checks reconstructs the answer directly.
- **Complexity:** Time `O(32 * n) = O(n)`, Space `O(1)`.
- python:
```python
def single_number(nums: list[int]) -> int:
    result = 0
    for shift in range(32):
        bit_sum = sum((num >> shift) & 1 for num in nums)
        if bit_sum % 3:
            result |= (1 << shift)

    if result >= 2 ** 31:                # convert from unsigned 32-bit back to signed
        result -= 2 ** 32
    return result
```
- Common mistakes: using plain XOR (which only handles "appears twice" cases) instead of a per-bit modulo-3 count; forgetting the final signed-conversion step, which matters because Python has no native fixed-width negative representation — without it, a negative answer would be reconstructed as a large positive number instead.
- Alternative approaches: a bit-twiddling trick using two accumulator variables (`ones`/`twos`, updated with specific XOR/AND combinations) solves this in a single pass without the nested 32-position loop, but is considerably harder to derive and verify correct than the straightforward per-bit counting shown here.

---

### Single Number III (LC 260) — Medium

- **Pattern identification:** XOR Tricks (§17.1), extended with a partitioning step to separate two unpaired values.
- **Recognition clues:** "exactly two elements appear once, every other element appears twice" means a single XOR of everything collapses to `a ^ b` (the two answers XORed together) rather than isolating either one individually — the array needs to be split into two groups, one containing `a` and the other `b`, before XOR-ing each group separately.
- **Step-by-step reasoning:** XOR the entire array together first; every paired value cancels, leaving `xor_all = a ^ b`. Since `a != b`, at least one bit differs between them — `xor_all & (-xor_all)` isolates the *lowest* such differing bit (using two's-complement negation to extract it). Partition every number in the array by whether that specific bit is set; `a` and `b` land in different partitions (since they differ there), while every paired value's two copies always land in the *same* partition together (so they still cancel within it). XOR-ing each partition separately recovers `a` and `b` individually.
- **Complexity:** Time `O(n)`, Space `O(1)`.
- python:
```python
def single_number3(nums: list[int]) -> list[int]:
    xor_all = 0
    for num in nums:
        xor_all ^= num

    diff_bit = xor_all & (-xor_all)      # isolate the lowest bit where a and b differ

    a = 0
    for num in nums:
        if num & diff_bit:
            a ^= num
    b = xor_all ^ a

    return [a, b]
```
- Common mistakes: trying to isolate `a` and `b` with a single XOR pass over the whole array (impossible — a single running XOR can only ever produce `a ^ b`, never separate them without a partitioning step); picking an arbitrary bit position instead of one where `a` and `b` are actually guaranteed to differ, which would put both into the same partition and fail to separate them.
- Alternative approaches: using a hash set to track "seen once" vs. "seen twice, remove" also solves this correctly, but uses `O(n)` space instead of the `O(1)` space the XOR-partitioning approach achieves.

---

### Reverse Bits (LC 190) — Easy

- **Pattern identification:** Bit-by-Bit Construction & Simulated Arithmetic (§17.4).
- **Recognition clues:** "reverse the bits of a 32-bit integer" requires processing every one of the 32 fixed positions.
- **Step-by-step reasoning:** loop 32 times; each iteration, shift the result left by 1 to make room, extract the input's current lowest bit with `n & 1`, OR it into the result, then shift the input right by 1 to expose the next bit.
- **Complexity:** Time `O(32) = O(1)`, Space `O(1)`.
- python:
```python
def reverse_bits(n: int) -> int:
    result = 0
    for _ in range(32):
        result = (result << 1) | (n & 1)
        n >>= 1
    return result
```
- Common mistakes: forgetting the loop must run exactly 32 times regardless of how many bits are actually set, since trailing zero bits still matter for a correct reversal.
- Alternative approaches: `int(format(n, '032b')[::-1], 2)` reverses via string manipulation — correct and concise in Python, but doesn't build direct bit-level intuition.

---

### Sum of Two Integers (LC 371) — Medium

- **Pattern identification:** Bit-by-Bit Construction & Simulated Arithmetic (§17.4), simulated addition.
- **Recognition clues:** "add without using + or -" forces simulating binary addition manually via XOR (sum without carry) and AND+shift (carry propagation).
- **Step-by-step reasoning:** XOR gives the sum of two bits ignoring carry; AND followed by a left shift gives exactly where a carry is generated. Repeatedly apply `a, b = a ^ b, (a & b) << 1` until there's no carry left (`b == 0`).
- **Complexity:** Time `O(1)` (bounded by fixed integer width), Space `O(1)`.
- python:
```python
def get_sum(a: int, b: int) -> int:
    mask = 0xFFFFFFFF   # simulate 32-bit overflow behavior
    while b != 0:
        carry = (a & b) << 1
        a = (a ^ b) & mask
        b = carry & mask

    return a if a <= 0x7FFFFFFF else ~(a ^ mask)   # convert back from unsigned to signed
```
- Common mistakes: forgetting the 32-bit masking, which matters in Python specifically because Python integers have unlimited precision (unlike fixed-width integers in languages like Java or C++) — without masking, negative numbers and overflow behave incorrectly.
- Alternative approaches: none simpler — this bit-level carry simulation is the intended technique for this exact constraint.

---

### Reverse Integer (LC 7) — Medium

- **Pattern identification:** Bit-by-Bit Construction & Simulated Arithmetic (§17.4), the base-10 digit-extraction variation.
- **Recognition clues:** "reverse digits of a signed 32-bit integer, handling overflow" requires digit-by-digit processing plus an explicit range check, since Python has no native fixed-width integer overflow to rely on.
- **Step-by-step reasoning:** repeatedly extract the last digit (`x % 10`, adjusted for sign) and build the reversed number by multiplying the running result by 10 and adding the digit, exactly like manual long-division-based digit extraction. After each step, check whether the result has exceeded the signed 32-bit range, and return 0 immediately if so (per the problem's overflow convention).
- **Complexity:** Time `O(log₁₀ n)` (number of digits), Space `O(1)`.
- python:
```python
def reverse(x: int) -> int:
    sign = -1 if x < 0 else 1
    x = abs(x)
    result = 0

    while x != 0:
        digit = x % 10
        x //= 10
        result = result * 10 + digit
        if result > 2**31 - 1:
            return 0

    return sign * result
```
- Common mistakes: checking for overflow only *after* fully computing the reversed number, instead of checking after each digit is added — this can cause a silent, incorrect overflow inside Python's unlimited-precision integers if the check is skipped or placed at the wrong point; forgetting to handle the sign separately before processing digits.
- Alternative approaches: converting to a string, stripping the sign, reversing the string, and converting back is simpler in Python and handles the digit extraction implicitly, but the explicit overflow check is still required either way.

---

<!-- nav:bottom -->
**◀ Previous:** [Bit Manipulation — Practice](04-practice.md) · **Next ▶:** [Math & Geometry — Basics](../18-math-and-geometry/01-basics.md)
