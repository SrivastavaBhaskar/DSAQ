[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Math & Geometry — Basics](01-basics.md) · **Next ▶:** [Math & Geometry — Guided Solutions](03-guided-solutions.md)

## 18. Math & Geometry

This closing topic collects self-contained numeric and geometric techniques that don't need a dedicated data structure — matrix manipulation, number theory basics, and efficient exponentiation each solve a narrow, recognizable class of problem.

---

### 18.1 Matrix Rotation

**Recognition clues**
- The problem asks you to rotate a 2D grid (usually 90°, sometimes 180°), traverse it in a spiral, or otherwise systematically permute its cells.
- An in-place, `O(1)`-extra-space solution is often explicitly requested.

**Intuition**
A 90° clockwise rotation decomposes into two simpler, well-understood operations: transposing the matrix (reflecting across the main diagonal, swapping `matrix[r][c]` with `matrix[c][r]`) and then reversing each row. Composing simple, provably-correct transformations is usually easier to get right than deriving a single-step rotation formula directly.

**Generic algorithm (rotate 90° clockwise, in place)**
1. Transpose: for each cell above the diagonal, swap it with its mirror below the diagonal.
2. Reverse each row in place.
3. (For 90° counter-clockwise: transpose, then reverse each *column* instead — or equivalently, reverse each row first, then transpose.)

**Python template**
```python
def rotate(matrix: list[list[int]]) -> None:
    n = len(matrix)
    for r in range(n):
        for c in range(r + 1, n):
            matrix[r][c], matrix[c][r] = matrix[c][r], matrix[r][c]
    for row in matrix:
        row.reverse()
```

**Time complexity** `O(n²)` for an `n x n` matrix — every cell is touched a constant number of times.
**Space complexity** `O(1)` extra (in-place).

**Common mistakes**
- Transposing the *entire* matrix (including cells below the diagonal) instead of only the upper triangle, which swaps every pair twice and undoes the transpose.
- Confusing clockwise and counter-clockwise rotation direction, which changes whether you reverse rows or columns, and in which order relative to the transpose.

**Variations**
- Spiral traversal: walk the matrix boundary by boundary, shrinking the boundary inward after each full loop.
- Set Matrix Zeroes: use the first row/column of the matrix itself as marker space to achieve `O(1)` extra space, instead of allocating separate marker arrays.

**Related patterns**
- `13-graphs` §13.1, since grid traversal mechanics are shared.

---

### 18.2 GCD / LCM

**Recognition clues**
- The problem involves simplifying a fraction, finding a common cycle length, or otherwise needs the "largest shared factor" or "smallest shared multiple" of two numbers.

**Intuition**
The Euclidean algorithm rests on the fact that `gcd(a, b) == gcd(b, a % b)` — any common divisor of `a` and `b` must also divide their remainder, so repeatedly replacing the pair with `(b, a % b)` shrinks the numbers while preserving their GCD, until one reaches zero. LCM then follows directly from GCD via the identity `lcm(a, b) = a * b / gcd(a, b)`.

**Generic algorithm**
1. To find `gcd(a, b)`: while `b != 0`, replace `(a, b)` with `(b, a % b)`.
2. Return `a` once `b` reaches 0.
3. For `lcm(a, b)`, compute `a * b // gcd(a, b)`.

**Python template**
```python
def gcd(a: int, b: int) -> int:
    while b:
        a, b = b, a % b
    return a

def lcm(a: int, b: int) -> int:
    return a * b // gcd(a, b)
```

**Time complexity** `O(log(min(a, b)))`.
**Space complexity** `O(1)`.

**Common mistakes**
- Computing `a * b` before dividing by the GCD in the LCM formula for very large numbers, risking unnecessary intermediate overflow in languages with fixed-width integers (not a practical issue in Python, but worth knowing).
- Python's standard library already provides `math.gcd` and `math.lcm` — reimplementing from scratch is a good learning exercise, but know the built-ins exist for production code.

**Variations**
- Extended Euclidean algorithm: also finds integers `x, y` such that `ax + by = gcd(a, b)`, used in modular inverse computations (less common in interview settings, but good to know exists).

**Related patterns**
- [18.3 Fast Power](#183-fast-power)

---

### 18.3 Fast Power

**Recognition clues**
- The problem asks to compute `x^n` (or a similar repeated-operation quantity) for potentially large `n`, often with an `O(log n)` expectation.

**Intuition**
Repeated squaring exploits the identity `x^n = (x^(n/2))^2` (adjusted for an extra factor of `x` when `n` is odd) — each recursive halving of the exponent cuts the remaining work in half, giving `O(log n)` total multiplications instead of `O(n)`.

**Generic algorithm**
1. Base case: `x^0 = 1`.
2. Recursively compute `half = x^(n // 2)`.
3. If `n` is even, the answer is `half * half`.
4. If `n` is odd, the answer is `half * half * x` (one extra factor to account for the remainder).
5. Handle negative `n` by computing the positive-exponent result and taking its reciprocal.

**Python template**
```python
def fast_power(x: float, n: int) -> float:
    if n < 0:
        return 1 / fast_power(x, -n)
    if n == 0:
        return 1

    half = fast_power(x, n // 2)
    if n % 2 == 0:
        return half * half
    return half * half * x
```

**Time complexity** `O(log n)`.
**Space complexity** `O(log n)` for the recursion stack (or `O(1)` with an iterative version using bit-shifting on `n`).

**Common mistakes**
- Computing `power(x, n // 2)` *twice* (once conceptually for each "copy") instead of storing it in a variable once and squaring that — this silently reintroduces `O(n)` behavior by doubling the recursive calls at every level.
- Forgetting to handle negative exponents, or forgetting the parity check (`n % 2`) that determines whether an extra factor of `x` is needed.

**Variations**
- Iterative fast exponentiation using `n`'s binary representation directly (multiply the result by `x` whenever the current bit is 1, and square `x` itself at every step) avoids recursion entirely.
- Modular exponentiation (`x^n mod m`), common in cryptography-adjacent problems, applies the modulo at every multiplication step to keep numbers bounded.

**Related patterns**
- [18.2 GCD / LCM](#182-gcd--lcm)
- `05-binary-search` §5.1, since both techniques repeatedly halve a problem size to achieve `O(log n)`.

---

### 18.4 Digit-Array Arithmetic

**Recognition clues**
- A number is represented as an array of digits or a string, either because it's too large for a native fixed-width integer in other languages, or because the problem explicitly forbids converting it to one.
- The operation asked for — add one, add two large numbers, multiply two large numbers — is exactly elementary-school digit-by-digit arithmetic with carries.

**Intuition**
Work from the least significant digit (the end of the array/string) backward, exactly as when doing arithmetic by hand: combine the current digit(s) with any running carry, record the result digit, and carry forward whatever exceeds a single digit's range to the next position. Multiplication decomposes further — every pairwise product of one digit from each number lands at a specific pair of result positions (determined by the two digits' place values), and summing all those contributions (resolving carries as they accumulate) produces the full product.

**Generic algorithm (add one to a digit array)**
1. Scan from the last digit backward.
2. If the current digit is less than 9, increment it and return immediately — no carry propagates further.
3. Otherwise, set it to `0` (it just wrapped from 9 to 10) and continue to the next digit left.
4. If every digit wrapped, prepend a new leading `1`.

**Generic algorithm (multiply two digit strings)**
1. A product of an `m`-digit and `n`-digit number has at most `m + n` digits — allocate a result array of that size, initialized to `0`.
2. For every digit pair `(i, j)` (one index from each number), their product contributes to result positions `i + j` (more significant) and `i + j + 1` (less significant).
3. Add each contribution into its position, immediately carrying any overflow (`>= 10`) into the next-more-significant position.
4. Convert the digit array to a string, stripping leading zeros (but keeping a single `"0"` if the whole result is zero).

**Python template**
```python
def plus_one(digits: list[int]) -> list[int]:
    for i in range(len(digits) - 1, -1, -1):
        if digits[i] < 9:
            digits[i] += 1
            return digits
        digits[i] = 0
    return [1] + digits

def multiply_strings(num1: str, num2: str) -> str:
    m, n = len(num1), len(num2)
    result = [0] * (m + n)

    for i in range(m - 1, -1, -1):
        for j in range(n - 1, -1, -1):
            total = int(num1[i]) * int(num2[j]) + result[i + j + 1]
            result[i + j + 1] = total % 10
            result[i + j] += total // 10

    return "".join(map(str, result)).lstrip("0") or "0"
```

**Time complexity** `O(n)` for addition-with-carry over `n` digits; `O(m * n)` for multiplying an `m`-digit and `n`-digit number.
**Space complexity** `O(1)` extra for in-place addition (occasionally `O(n)` if the array must grow by one digit); `O(m + n)` for the multiplication result.

**Common mistakes**
- Forgetting the case where a carry survives past the most significant digit (e.g. `[9, 9, 9]` becoming `[1, 0, 0, 0]`), which requires growing the array by one rather than just updating existing digits.
- In multiplication, mixing up which of the two result positions (`i + j` vs. `i + j + 1`) is the more significant one — getting this backward silently corrupts every digit of the result.
- Forgetting to strip leading zeros from the final result, or stripping so aggressively that a legitimate `"0"` result becomes an empty string.

**Variations**
- Adding two large numbers represented as strings/digit arrays (not just "add one") follows the identical two-pointer-plus-carry idea, walking both numbers from their ends inward simultaneously.
- Simulating subtraction with borrowing is the mirror-image technique — borrowing from the next digit instead of carrying into it.

**Related patterns**
- `17-bit-manipulation` §17.4 Bit-by-Bit Construction & Simulated Arithmetic, the base-2 analog of this exact "extract, combine, carry" idea.
- `02-two-pointers`, since digit-array addition of two numbers is a two-pointer walk inward from both arrays' ends.

---

<!-- nav:bottom -->
**◀ Previous:** [Math & Geometry — Basics](01-basics.md) · **Next ▶:** [Math & Geometry — Guided Solutions](03-guided-solutions.md)
