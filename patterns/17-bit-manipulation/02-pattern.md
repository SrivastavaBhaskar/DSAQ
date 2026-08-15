[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Bit Manipulation — Basics](01-basics.md) · **Next ▶:** [Bit Manipulation — Guided Solutions](03-guided-solutions.md)

## 17. Bit Manipulation

Bit manipulation problems trade obvious-but-slower array/hash-based solutions for `O(1)`-space bitwise tricks, by exploiting the mathematical properties of binary representation — especially XOR's self-cancellation, and the direct correspondence between bits and subsets.

---

### 17.1 XOR Tricks

**Recognition clues**
- The problem involves finding a "single" or "missing" or "odd one out" element among otherwise-paired or otherwise-complete data.
- The expected space complexity is `O(1)`, ruling out a hash set/map approach.

**Intuition**
XOR-ing a value with itself produces 0, and XOR-ing with 0 changes nothing. So if every element in a collection appears an even number of times except one, XOR-ing the entire collection together cancels out every paired value, leaving only the unpaired one — no hash set required.

**Generic algorithm**
1. Initialize a running result to `0`.
2. XOR every element of the input into the running result, one at a time.
3. Whatever remains after processing every element is the answer.

**Python template**
```python
def find_single_number(nums: list[int]) -> int:
    result = 0
    for num in nums:
        result ^= num
    return result
```

**Time complexity** `O(n)`.
**Space complexity** `O(1)`.

**Common mistakes**
- Reaching for a hash set (`O(n)` space) out of habit when the problem's constraints explicitly ask for `O(1)` space — always check whether an XOR trick applies first.
- Applying this to problems where elements repeat an *odd* number of times more than once (e.g. "every element appears three times except one") — a single running XOR doesn't directly solve that variant; it requires tracking bit counts modulo 3 instead (see Variations).

**Variations**
- "Missing number" from a range `0..n`: XOR every index `0..n` together with every array value — indices and values that match cancel, leaving the missing one.
- "Every element appears three times except one": track, per bit position, a running count modulo 3, since simple XOR (which is really "count modulo 2") no longer isolates the answer.

**Related patterns**
- [17.2 Masks & Subsets](#172-masks--subsets)
- `01-arrays-and-hashing` §1.2 Hash Set, the `O(n)`-space technique this pattern replaces.

---

### 17.2 Masks & Subsets

**Recognition clues**
- The problem involves enumerating all subsets of a small set (usually `n <= 20` or so), or checking membership in a fixed small collection very frequently.
- You need to represent a combination of boolean flags (used/unused, visited/unvisited) compactly.

**Intuition**
Every integer from `0` to `2ⁿ - 1`, read in binary, corresponds to exactly one subset of `n` items — bit `i` being `1` means "item `i` is included." This gives a direct, dense way to enumerate every subset by simply counting from `0` to `2ⁿ - 1`, and to check/update membership with `O(1)` bitwise operations instead of a hash set.

**Generic algorithm**
1. Represent a subset as an integer bitmask, where bit `i` indicates whether item `i` is included.
2. To enumerate all subsets of `n` items, loop `mask` from `0` to `2ⁿ - 1`.
3. To check whether item `i` is in the current mask, use `(mask >> i) & 1` (or `mask & (1 << i)`).
4. To add item `i`, use `mask | (1 << i)`; to remove it, use `mask & ~(1 << i)`.

**Python template**
```python
def enumerate_subsets(items: list[str]) -> list[list[str]]:
    n = len(items)
    result = []

    for mask in range(1 << n):        # 2^n possible masks
        subset = [items[i] for i in range(n) if mask & (1 << i)]
        result.append(subset)

    return result
```

**Time complexity** `O(2ⁿ * n)` to enumerate all subsets and build each one.
**Space complexity** `O(1)` per mask (an integer), `O(2ⁿ * n)` if materializing every subset.

**Common mistakes**
- Using bitmasks for `n` larger than roughly 20-25, where `2ⁿ` becomes computationally infeasible — this technique is specifically for small, fixed-size sets.
- Off-by-one errors between "bit position" and "item index" — always be explicit about which bit corresponds to which item.

**Variations**
- Bitmask DP: using a mask as part of a DP state (e.g. `dp[mask][last]` for the Traveling Salesman Problem) to track "which subset of items has been used so far" compactly.
- Combining with backtracking (`10-backtracking`) to prune subset enumeration early instead of generating every mask blindly.

**Related patterns**
- [17.1 XOR Tricks](#171-xor-tricks)
- `10-backtracking` §10.1 Subsets, the recursive equivalent of enumerating subsets via bitmasks.

---

### 17.3 Bit Counting

**Recognition clues**
- The problem asks how many 1-bits (or 0-bits) an integer has, or asks you to compute this for a range of numbers efficiently.
- You need to reverse the bits of an integer, or otherwise manipulate its binary structure directly.

**Intuition**
`n & (n - 1)` is a classic trick that clears the lowest set bit of `n` — subtracting 1 flips every bit from the lowest set bit downward, so ANDing with the original number removes exactly that one bit. Repeating this operation until `n` becomes 0 counts the 1-bits in exactly as many iterations as there are 1-bits, rather than checking every bit position one by one.

**Generic algorithm (counting 1-bits)**
1. Initialize a counter to 0.
2. While `n` is non-zero: apply `n = n & (n - 1)` (clears the lowest set bit), and increment the counter.
3. Return the counter once `n` reaches 0.

**Python template**
```python
def count_set_bits(n: int) -> int:
    count = 0
    while n:
        n &= (n - 1)     # clears the lowest set bit
        count += 1
    return count
```

**Time complexity** `O(number of set bits)`, at most `O(log n)` for the bit-length of `n`.
**Space complexity** `O(1)`.

**Common mistakes**
- Checking every bit position with a fixed-width loop (e.g. always looping 32 times) when the number of set bits is much smaller — `n & (n-1)` is strictly faster whenever most bits are 0.
- For "counting bits from 0 to n" problems, recomputing each number's bit count from scratch instead of reusing a DP relationship (`bits[i] = bits[i >> 1] + (i & 1)`), which turns an `O(n log n)` brute force into `O(n)`.

**Variations**
- Reversing the bits of a 32-bit integer: process bit by bit, shifting the result left and the input right at each step, extracting the input's lowest bit and inserting it as the result's next bit.
- Counting bits for every number from `0` to `n` at once: use the DP relationship `bits[i] = bits[i >> 1] + (i & 1)`, since `i >> 1` is `i` with its lowest bit removed, and its bit count is already known.

**Related patterns**
- [17.1 XOR Tricks](#171-xor-tricks)
- `15-1d-dynamic-programming` §15.2 Bottom-Up Tabulation, for the "counting bits for a whole range" DP variation.

---

### 17.4 Bit-by-Bit Construction & Simulated Arithmetic

**Recognition clues**
- The problem asks you to reconstruct or reverse a fixed-width integer's bit structure, or to perform an arithmetic operation (add, subtract) using only bitwise operators — no `+`, `-`, or built-in numeric reversal allowed.
- Phrases like "without using the + or - operator," or "reverse the bits of a 32-bit integer."

**Intuition**
Any fixed-width integer can be built up one unit at a time by repeatedly extracting the lowest unit from a source value and shifting it into an accumulating result — the same "process the smallest unit, shift, repeat" loop underlies bit reversal, and generalizes to reconstructing a number in any base (see Variations). Addition itself can be simulated purely with bitwise operators by splitting it into two independent pieces: "sum ignoring carry" is exactly what XOR computes, and "where a carry gets generated" is exactly AND, shifted one position left to land where that carry is due — repeating this until no carry remains produces the true sum.

**Generic algorithm (bit-by-bit construction)**
1. Initialize `result = 0`.
2. Loop a fixed number of times (the integer's bit width): shift `result` left by 1 to make room, extract the source's current lowest bit, OR it into `result`, then shift the source right by 1.
3. After the fixed number of iterations, `result` holds the fully reconstructed value.

**Generic algorithm (simulated addition)**
1. While there's a nonzero carry: compute the sum-without-carry as `a ^ b`, and the carry as `(a & b) << 1`.
2. Set `a` to the sum-without-carry and `b` to the carry; repeat.
3. Once `b` (the carry) reaches `0`, `a` holds the final sum. Mask to a fixed width throughout if simulating fixed-width overflow behavior (necessary in Python specifically — see `01-basics.md`).

**Python template**
```python
def reverse_bits(n: int, width: int = 32) -> int:
    result = 0
    for _ in range(width):
        result = (result << 1) | (n & 1)
        n >>= 1
    return result

def get_sum(a: int, b: int) -> int:
    mask = 0xFFFFFFFF
    while b != 0:
        a, b = (a ^ b) & mask, ((a & b) << 1) & mask
    return a if a <= 0x7FFFFFFF else ~(a ^ mask)
```

**Time complexity** `O(width)` for bit-by-bit construction — a constant for a fixed width. `O(1)` amortized for simulated addition, since a carry can only propagate as many times as there are bits.
**Space complexity** `O(1)`.

**Common mistakes**
- For bit-by-bit construction: running the loop for the number of *set* bits instead of the fixed width — unlike the `n & (n-1)` bit-counting trick, reconstruction must visit every position, including `0` bits, since they still affect the result's structure.
- For simulated addition: forgetting to mask to the target width — since Python integers are unlimited-precision with no native overflow, simulating fixed-width arithmetic requires explicit masking, plus one extra step converting the final unsigned, masked result back to a signed value if the target type is signed.

**Variations**
- The same "extract the lowest unit, shift, repeat" loop generalizes to bases other than 2 — reversing an integer's *decimal* digits extracts with `% 10` and shifts with `// 10` instead of `& 1` and `>> 1`, with an overflow check inserted after each digit if the result must stay within a fixed range.
- Simulated subtraction follows the same XOR/carry idea, using two's-complement negation (`~b + 1`, itself computable via the same addition simulation) to turn subtraction into addition.

**Related patterns**
- [17.3 Bit Counting](#173-bit-counting), which also manipulates a fixed-width integer's structure, but by counting/clearing bits rather than reconstructing the whole value.
- `01-arrays-and-hashing` §1.1, for the general "process one unit at a time, accumulate a running result" shape this pattern shares with plain array-scanning techniques.

---

<!-- nav:bottom -->
**◀ Previous:** [Bit Manipulation — Basics](01-basics.md) · **Next ▶:** [Bit Manipulation — Guided Solutions](03-guided-solutions.md)
