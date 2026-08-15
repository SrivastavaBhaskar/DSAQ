[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Bit Manipulation — Practice Solutions](../17-bit-manipulation/05-practice-solutions.md) · **Next ▶:** [Math & Geometry — Pattern](02-pattern.md)

# Basics — Math & Geometry

## Where this fits

1. **`01-basics.md`** (this file) — the Python knowledge this topic needs.
2. **`02-pattern.md`** — the general technique.
3. **`03-guided-solutions.md`** — classic problems, explained.
4. **`04-practice.md`** — problems with no hints.
5. **`05-practice-solutions.md`** — the answer key.

## Before you start

> This is the final topic, and it's mostly a grab-bag of self-contained math tools layered on the 2D-grid handling from [`13-graphs`](../13-graphs/01-basics.md). No single new data structure to learn — just a handful of independent numeric techniques.

## Simulating matrix rotation by hand

Rotating a 2D grid 90 degrees is a common building block. The key insight: rotating 90° clockwise can be done by transposing the matrix (swap `matrix[r][c]` with `matrix[c][r]`), then reversing each row.

```python
def rotate_90_clockwise(matrix: list[list[int]]) -> None:
    n = len(matrix)

    # transpose: swap across the diagonal
    for r in range(n):
        for c in range(r + 1, n):
            matrix[r][c], matrix[c][r] = matrix[c][r], matrix[r][c]

    # reverse each row
    for row in matrix:
        row.reverse()

matrix = [[1, 2], [3, 4]]
rotate_90_clockwise(matrix)
print(matrix)   # => [[3, 1], [4, 2]]
```

## Modular arithmetic basics

`%` (modulo) gives the remainder of division, and is the foundation of "wrap around" logic and divisibility checks:

```python
print(17 % 5)    # => 2   (17 = 3*5 + 2)
print(10 % 3)    # => 1
print(6 % 3)     # => 0   (evenly divides)
```

## GCD: the largest number that divides two others evenly

```python
def gcd(a: int, b: int) -> int:
    while b:
        a, b = b, a % b
    return a

print(gcd(12, 18))   # => 6
```

This is the Euclidean algorithm — repeatedly replace the larger number with the remainder of dividing it by the smaller, until one becomes zero.

## Fast exponentiation: computing `x^n` without n multiplications

A naive loop multiplying `x` by itself `n` times is `O(n)`. Halving the exponent at each step gets it down to `O(log n)`:

```python
def power(x: float, n: int) -> float:
    if n == 0:
        return 1
    half = power(x, n // 2)
    if n % 2 == 0:
        return half * half
    return half * half * x

print(power(2, 10))   # => 1024
```

The insight: `x^10 = (x^5)^2`, and `x^5 = (x^2)^2 * x` — each recursive call halves the exponent, so only `O(log n)` multiplications are needed instead of `n`.

## Converting between a number and its digit array

Problems that simulate arithmetic by hand (adding 1 to a huge number, multiplying two numbers represented as strings) need to move freely between an integer and a list of its individual digits:

```python
n = 4321
digits = [int(d) for d in str(n)]     # int -> list of digits
print(digits)   # => [4, 3, 2, 1]

rebuilt = 0
for d in digits:
    rebuilt = rebuilt * 10 + d        # list of digits -> int, most significant first
print(rebuilt)   # => 4321
```

`rebuilt * 10 + d` is the same "shift and insert" idea as `01-basics.md`'s `build_from_bits` in `17-bit-manipulation`, just in base 10 instead of base 2 — each step makes room for one more digit by multiplying by the base, then drops the next digit into the newly-opened lowest position.

## Building a result in reverse, then reversing once

Digit-by-digit arithmetic naturally processes numbers from their *least* significant digit (the end of the array/string) toward the most significant — but the final answer needs to read most-significant-first. Appending to a list while scanning from the end, then reversing once at the very end, is far cheaper than repeatedly inserting at the front:

```python
digits = [9, 9, 9]
result = []
carry = 1
for d in reversed(digits):
    total = d + carry
    result.append(total % 10)
    carry = total // 10
if carry:
    result.append(carry)

result.reverse()      # one O(n) reversal, instead of n separate O(n) inserts at index 0
print(result)   # => [1, 0, 0, 0]
```

`list.insert(0, value)` is `O(n)` *per call* because every existing element has to shift over to make room — doing that once per digit turns an `O(n)`-total problem into `O(n²)`. Appending during the scan (`O(1)` per call) and reversing once at the end (`O(n)` total) keeps the whole operation linear.

## Try it yourself

- Rotate `[[1, 2, 3], [4, 5, 6], [7, 8, 9]]` 90° clockwise by hand, then check with `rotate_90_clockwise`.
- Compute `gcd(48, 18)` by hand, tracing each step of the Euclidean algorithm.
- Trace `power(3, 4)` by hand — how many multiplications does it actually perform?
- Convert `9876` to a digit list and back, confirming you get `9876` again.
- Explain why appending during a reversed scan and reversing once at the end is faster than calling `list.insert(0, value)` inside the loop.

## ✅ You're ready when you can…

- [ ] Rotate a 2D matrix 90 degrees using transpose + reverse.
- [ ] Use `%` for modular arithmetic and explain what it computes.
- [ ] Compute the GCD of two numbers using the Euclidean algorithm.
- [ ] Explain why halving the exponent makes fast exponentiation `O(log n)` instead of `O(n)`.
- [ ] Convert between an integer and a list of its digits, in both directions.
- [ ] Explain why building a digit result in reverse (append, then reverse once) beats repeated front-insertion.

When those feel natural, move on to [`02-pattern.md`](02-pattern.md).

---

<!-- nav:bottom -->
**◀ Previous:** [Bit Manipulation — Practice Solutions](../17-bit-manipulation/05-practice-solutions.md) · **Next ▶:** [Math & Geometry — Pattern](02-pattern.md)
