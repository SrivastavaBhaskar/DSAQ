[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [2D Dynamic Programming — Practice Solutions](../16-2d-dynamic-programming/05-practice-solutions.md) · **Next ▶:** [Bit Manipulation — Pattern](02-pattern.md)

# Basics — Bit Manipulation

## Where this fits

1. **`01-basics.md`** (this file) — the Python knowledge this topic needs.
2. **`02-pattern.md`** — the general technique.
3. **`03-guided-solutions.md`** — classic problems, explained.
4. **`04-practice.md`** — problems with no hints.
5. **`05-practice-solutions.md`** — the answer key.

## Before you start

> This topic is fairly self-contained — the main prerequisite is comfort with integers and loops from earlier topics. Everything about binary representation and bitwise operators is introduced here from scratch.

## Every integer is a sequence of bits

```python
print(bin(5))    # => '0b101'   (5 in binary is 101: 4 + 0 + 1)
print(bin(12))   # => '0b1100'  (12 in binary is 1100: 8 + 4 + 0 + 0)
```

The `0b` prefix just marks it as a binary literal when printed — the number itself is the same integer either way.

## The bitwise operators

```python
a, b = 12, 10   # 1100, 1010

print(a & b)    # AND: 1000  => 8   (1 only where both have a 1)
print(a | b)    # OR:  1110  => 14  (1 where either has a 1)
print(a ^ b)    # XOR: 0110  => 6   (1 where exactly one has a 1)
print(~a)       # NOT: flips every bit (and, in Python, also flips the sign)
print(a << 1)   # left shift: 11000 => 24  (multiply by 2)
print(a >> 1)   # right shift: 0110  => 6  (divide by 2, rounding down)
```

## XOR's special properties

XOR (`^`) is the workhorse of this topic because of three properties worth memorizing:

```python
print(5 ^ 0)    # => 5   (XOR with 0 changes nothing)
print(5 ^ 5)    # => 0   (XOR with itself cancels out)
print(5 ^ 3 ^ 5)  # => 3  (XOR is order-independent, so 5s cancel regardless of position)
```

These three facts are why XOR can find "the one element that appears once, everything else appears twice" — XOR every element together, and every paired value cancels itself out, leaving only the unpaired one.

## Checking, setting, and clearing a specific bit

```python
def get_bit(num: int, i: int) -> int:
    return (num >> i) & 1        # shift the target bit to position 0, mask everything else off

def set_bit(num: int, i: int) -> int:
    return num | (1 << i)         # OR with a 1 at position i, leaves other bits unchanged

def clear_bit(num: int, i: int) -> int:
    return num & ~(1 << i)        # AND with 0 at position i, leaves other bits unchanged

print(get_bit(0b1010, 1))   # => 1  (bit at position 1 is set)
print(set_bit(0b1010, 0))   # => 0b1011
print(clear_bit(0b1010, 1)) # => 0b1000
```

## Building a number one bit at a time

Beyond checking/setting a single bit, a whole result can be constructed from scratch by repeatedly shifting it left to make room and OR-ing in the next bit — the same "process one unit, shift, repeat" loop shows up constantly:

```python
def build_from_bits(bits: list[int]) -> int:
    result = 0
    for bit in bits:
        result = (result << 1) | bit    # make room, then drop the next bit into position 0
    return result

print(build_from_bits([1, 0, 1, 1]))   # => 0b1011 = 11
```

Each iteration, `result << 1` shifts everything already built one position to the left (opening up an empty slot at position 0), and `| bit` fills that slot. This is the mirror image of `get_bit`/`>> `: instead of *reading* a bit out of an existing number, this *writes* a bit into a number being built up.

## Python integers don't overflow — simulating fixed-width behavior with a mask

Unlike many other languages, Python integers have unlimited precision — there's no natural 32-bit wraparound, and negative numbers are conceptually represented with infinitely many leading `1` bits (two's complement extended forever), not a fixed 32 of them:

```python
print(-1 >> 1)          # => -1   (arithmetic shift keeps sign-extending forever)
print(bin(-1 & 0xF))    # => '0b1111'   (masking to 4 bits reveals the low bits, ignoring the rest)
```

When a problem specifically asks you to simulate fixed-width (e.g. 32-bit) integer behavior — as in "add two numbers without `+`" — masking with `0xFFFFFFFF` after each operation keeps the working value confined to 32 bits, mimicking the overflow/wraparound that would happen automatically in a fixed-width language. Converting the final masked (always non-negative) result back to a signed value, if it represents a negative number in 32-bit two's complement, needs one more explicit step: if the top bit (`0x80000000`) is set, the value should be interpreted as negative.

## Try it yourself

- Compute `bin(6)`, `bin(6 << 2)`, and `bin(6 >> 1)` by hand before checking with Python.
- Predict `7 ^ 7 ^ 3` before running it, using the "cancels itself out" property.
- Use `get_bit` to check whether the 3rd bit (position 3) of `0b101000` is set.
- Trace `build_from_bits([1, 1, 0, 1])` by hand, writing down `result` after each iteration.
- Predict `bin(-5 & 0xFF)` before running it — how does masking make a negative Python integer's low bits visible as if it were a fixed-width value?

## ✅ You're ready when you can…

- [ ] Read a small integer's binary representation and explain what each bit contributes.
- [ ] Use `&`, `|`, `^`, `~`, `<<`, `>>` and explain what each one does.
- [ ] State XOR's three key properties (identity, self-cancellation, order-independence) from memory.
- [ ] Check, set, and clear a specific bit using shift and mask operations.
- [ ] Build a number from a sequence of individual bits using shift-and-OR.
- [ ] Explain why Python needs an explicit mask to simulate fixed-width integer overflow, unlike languages with native fixed-width integers.

When those feel natural, move on to [`02-pattern.md`](02-pattern.md).

---

<!-- nav:bottom -->
**◀ Previous:** [2D Dynamic Programming — Practice Solutions](../16-2d-dynamic-programming/05-practice-solutions.md) · **Next ▶:** [Bit Manipulation — Pattern](02-pattern.md)
