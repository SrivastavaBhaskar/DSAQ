[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Foundations](../00-foundations.md) · **Next ▶:** [Arrays & Hashing — Pattern](02-pattern.md)

# Basics — Arrays & Hashing

Welcome! This is the very first topic folder, so we'll start from zero. If you've never written Python before, that's fine — every example here is small enough to read top to bottom.

## Where this fits

Every topic folder in this guide has the same five files, read in this order:

1. **`01-basics.md`** (this file) — the raw Python + data-structure knowledge you need before the pattern makes sense.
2. **`02-pattern.md`** — the general technique, with no specific problems.
3. **`03-guided-solutions.md`** — a handful of classic problems, explained.
4. **`04-practice.md`** — a problem list with no hints, for you to solve.
5. **`05-practice-solutions.md`** — the answer key, focused on *why* each solution works.

## Before you start

> This is the first topic, so nothing is assumed except that you have Python 3 available to try things in (a REPL, a `.py` file, or an online sandbox all work fine). If you haven't yet, skim [`00-foundations.md`](../00-foundations.md) — it explains what `O(n)` means, and you'll see that notation constantly from here on.

## Lists: Python's arrays

Python's built-in `list` is what most languages call an "array" — an ordered, resizable collection.

```python
nums = [4, 2, 7, 1]
print(nums[0])       # => 4      (indexing starts at 0)
print(len(nums))     # => 4
nums.append(9)
print(nums)           # => [4, 2, 7, 1, 9]
```

You can loop over a list directly, or loop over its indices when you need the position too:

```python
for num in nums:
    print(num)

for i in range(len(nums)):
    print(i, nums[i])
```

Slicing grabs a sub-range without a loop:

```python
print(nums[1:3])   # => [2, 7]   (index 1 up to, not including, 3)
print(nums[:2])    # => [4, 2]
print(nums[-1])    # => 9        (negative index counts from the end)
```

## List comprehensions: building a list in one line

A list comprehension is a compact way to write "build a new list by transforming/filtering another one" — you'll see this constantly instead of a manual `for` loop with `.append()`.

```python
nums = [4, 2, 7, 1]

doubled = [n * 2 for n in nums]
print(doubled)          # => [8, 4, 14, 2]

evens = [n for n in nums if n % 2 == 0]
print(evens)             # => [4, 2]
```

The general shape is `[expression for item in iterable if condition]` — the `if` part is optional. This is equivalent to, but shorter than:

```python
doubled = []
for n in nums:
    doubled.append(n * 2)
```

## Tuples and unpacking

A `tuple` is like a list, but **immutable** — once created, it can't be changed. You'll see tuples used constantly as dictionary keys (lists can't be dict keys, but tuples can) and as a lightweight way to bundle a few related values together.

```python
point = (3, 4)
x, y = point            # unpacking: assigns x=3, y=4 in one line
print(x, y)              # => 3 4

pairs = [(1, "a"), (2, "b")]
for num, letter in pairs:    # unpacking works in loops too
    print(num, letter)
```

Swapping two variables is a common use of unpacking that reads very naturally in Python:

```python
a, b = 1, 2
a, b = b, a
print(a, b)   # => 2 1
```

## `enumerate` and `zip`: looping with extra information

`enumerate` gives you both the index and the value while looping, without manually managing a counter:

```python
fruits = ["apple", "banana", "cherry"]
for i, fruit in enumerate(fruits):
    print(i, fruit)
# => 0 apple
# => 1 banana
# => 2 cherry
```

`zip` lets you loop over two (or more) lists in lockstep, pairing up corresponding elements:

```python
names = ["amy", "bo"]
scores = [90, 85]
for name, score in zip(names, scores):
    print(name, score)
# => amy 90
# => bo 85
```

## Sorting: `sort()` vs `sorted()`, and custom keys

`list.sort()` sorts a list **in place** (and returns `None`); `sorted()` returns a **new** sorted list, leaving the original untouched. Both accept a `key` function to sort by something other than the raw value.

```python
nums = [4, 2, 7, 1]
nums.sort()
print(nums)              # => [1, 2, 4, 7]   (nums itself changed)

words = ["banana", "fig", "apple"]
by_length = sorted(words, key=len)
print(by_length)         # => ['fig', 'apple', 'banana']

nums.sort(reverse=True)
print(nums)              # => [7, 4, 2, 1]
```

`key=len` means "sort using each element's length as the comparison value" — you'll use this `key=` pattern heavily once you start sorting by something derived from the data, not the data itself.

## Dictionaries: Python's hash maps

A `dict` stores **key → value** pairs and looks up a key in `O(1)` time on average, no matter how many entries it holds — that's the whole reason hashing matters for this topic.

```python
ages = {"amy": 30, "bo": 25}
print(ages["amy"])          # => 30
ages["cleo"] = 41           # add a new key
print("bo" in ages)         # => True   (checking membership)
print("zed" in ages)        # => False
```

A very common move is checking whether a key exists before using it, or using `.get()` with a default:

```python
count = ages.get("zed", 0)   # => 0, no KeyError
```

Keys must be **immutable** (strings, numbers, tuples) — this is the same rule that makes tuples usable as dict keys but lists unusable, since a `dict` needs a key that never changes after it's used to compute a lookup location.

## Why dict/set lookups are `O(1)`: a peek under the hood

It's worth understanding *why* a `dict` lookup doesn't need to scan anything, because that intuition is the entire reason this topic exists. A `dict` internally keeps a fixed-size array of "buckets." When you insert a key, Python runs it through a **hash function** (`hash("amy")` produces some large integer) and uses that number, modulo the array's size, to decide which bucket the key belongs in.

```python
print(hash("amy"))    # => some large integer (differs by Python run/version)
print(hash(42))        # => 42 for small ints, by design
```

Looking up a key later re-runs the exact same hash function, jumps straight to that bucket, and (almost always) finds the value sitting right there — no scanning required. This is why lookup time doesn't grow with the number of stored items: the hash function does the same fixed amount of work whether the dict has 10 entries or 10 million.

```
key "amy"  ──hash()──►  bucket index 7  ──►  dict's internal array[7]  ──►  30
```

Compare this to a `list`, where finding whether a value is present means checking element 0, then 1, then 2, and so on — the more elements there are, the longer that check can take. That's the entire difference between `O(n)` (list scan) and `O(1)` (hash lookup): one grows with input size, the other (almost always) doesn't.

## Sets: hash maps with no values

A `set` is like a `dict` that only stores keys — perfect for "have I seen this before?" questions, also in `O(1)` average lookup time.

```python
seen = set()
seen.add(4)
seen.add(2)
print(4 in seen)   # => True
print(9 in seen)   # => False

unique = set([1, 2, 2, 3, 3, 3])
print(unique)      # => {1, 2, 3}
```

## Nested structures: a dict of lists

A very common shape in this topic is a dictionary whose *values* are themselves lists — useful whenever a single key needs to collect multiple items (like "every index where this value appears," or "every word that's an anagram of this one").

```python
groups: dict[str, list[str]] = {}

words = ["eat", "tea", "tan", "ate", "nat", "bat"]
for word in words:
    key = "".join(sorted(word))       # anagrams share this same sorted-letters key
    if key not in groups:
        groups[key] = []
    groups[key].append(word)

print(groups)
# => {'aet': ['eat', 'tea', 'ate'], 'ant': ['tan', 'nat'], 'abt': ['bat']}
```

`collections.defaultdict` removes the "if key not in groups" boilerplate above, by automatically creating an empty value (here, an empty list) the first time a new key is touched:

```python
from collections import defaultdict

groups = defaultdict(list)
for word in words:
    key = "".join(sorted(word))
    groups[key].append(word)         # no existence check needed — defaultdict handles it
```

You'll see `defaultdict(list)` and `defaultdict(int)` used throughout this guide — both save exactly this kind of repetitive "check, then initialize" code.

## Building a frequency count by hand

A frequent building block in this topic is counting how many times each value appears. Here's how to do it with a plain `dict`:

```python
def count_frequencies(items: list[str]) -> dict[str, int]:
    freq = {}
    for item in items:
        freq[item] = freq.get(item, 0) + 1
    return freq

print(count_frequencies(["a", "b", "a", "c", "b", "a"]))
# => {'a': 3, 'b': 2, 'c': 1}
```

Python also has a shortcut for this exact job, `collections.Counter`, which you'll see used freely from `02-pattern.md` onward:

```python
from collections import Counter
print(Counter(["a", "b", "a", "c", "b", "a"]))
# => Counter({'a': 3, 'b': 2, 'c': 1})
```

## Try it yourself

- Write a loop that prints every element of `[10, 20, 30]` along with its index, using `enumerate` instead of `range(len(...))`.
- Build a `set` from `[1, 1, 2, 3, 3, 3]` and print its length — what does that length tell you?
- Write a function that takes a list of words and returns a `dict` mapping each word to how many letters it has.
- Look up a key that doesn't exist in a `dict` using `.get(key, "missing")` and confirm you don't get an error.
- Rewrite the frequency-count example using a list comprehension to first lowercase every word, then count.
- Use `zip` to pair up `["a", "b", "c"]` with `[1, 2, 3]` and build a `dict` from the pairs (hint: `dict(zip(...))` does this directly — try it, then also write the equivalent loop).
- Sort a list of `(name, age)` tuples by age using `sorted(..., key=lambda pair: pair[1])`.
- Build a `defaultdict(list)` that groups the numbers `[1, 2, 3, 4, 5, 6]` by whether they're even or odd.

## ✅ You're ready when you can…

- [ ] Create, index, slice, and loop over a Python `list`.
- [ ] Write a list comprehension with and without a filtering `if`.
- [ ] Unpack a tuple into named variables, including inside a `for` loop.
- [ ] Use `enumerate` to get index+value together, and `zip` to loop over two lists in lockstep.
- [ ] Sort a list with `sorted()`/`.sort()`, including with a custom `key=` function.
- [ ] Create a `dict`, add/read/check keys, and use `.get()` with a default.
- [ ] Explain, in your own words, why a `dict` lookup doesn't need to scan every entry (the hash-and-bucket idea).
- [ ] Create a `set` and use it to check membership or de-duplicate a list.
- [ ] Explain why a `dict`/`set` lookup is faster than scanning a `list` for the same check.
- [ ] Build a `dict` whose values are lists (a "dict of lists"), by hand and with `defaultdict(list)`.
- [ ] Build a frequency count of items in a list, by hand and with `Counter`.

When those all feel natural, move on to [`02-pattern.md`](02-pattern.md).

---

<!-- nav:bottom -->
**◀ Previous:** [Foundations](../00-foundations.md) · **Next ▶:** [Arrays & Hashing — Pattern](02-pattern.md)
