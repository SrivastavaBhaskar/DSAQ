[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Arrays & Hashing — Pattern](02-pattern.md) · **Next ▶:** [Arrays & Hashing — Practice](04-practice.md)

## 1. Arrays & Hashing

These seven problems are meant to be *studied*, not struggled over cold. Read each one's official or a well-known solution first, then come back to these notes to make sure you absorbed the right lesson from it — the goal is to recognize the shape of the idea next time you see it, not to memorize this exact problem. Each entry ends with a short **Sketch** — enough code to see the shape of the idea, not a full annotated walkthrough (that's what `05-practice-solutions.md` is for).

---

### Contains Duplicate (LC 217)

- **Why this problem matters:** it's the simplest possible showcase of the hash-set trade — most people's first instinct is a nested loop, and this problem is where you retrain that instinct.
- **Which new idea it introduces:** turning an `O(n²)` "compare every pair" scan into an `O(n)` single pass with a `set`.
- **What to focus on while reading the solution:** notice that the set is checked *and* updated inside the same loop iteration — that ordering is what makes one pass enough.
- **Key takeaway:** whenever you catch yourself writing "for each element, check every other element," ask whether a `set` collapses that second loop into a lookup.
- **Common mistakes:** using `in` on a `list` instead of a `set`, which looks identical in code but is `O(n)` per check instead of `O(1)`.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def contains_duplicate(nums: list[int]) -> bool:
    seen = set()
    for num in nums:
        if num in seen:
            return True
        seen.add(num)
    return False
```

---

### Two Sum (LC 1)

- **Why this problem matters:** it's the canonical hash-map problem — almost every interview guide starts here, because the "store what you've seen, look for its complement" shape recurs constantly.
- **Which new idea it introduces:** using a `dict` to remember *both* a value and metadata about it (its index), not just whether it was seen.
- **What to focus on while reading the solution:** the complement check happens before the current number is stored, so a number never pairs with itself unless it legitimately appears twice.
- **Key takeaway:** "find two things that combine to a target" almost always reduces to "for each thing, has its counterpart already appeared?"
- **Common mistakes:** computing `target - nums[i]` but then searching the whole array again with a loop instead of a `dict` lookup, which defeats the point.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
def two_sum(nums: list[int], target: int) -> list[int]:
    seen = {}   # value -> index
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []
```

---

### Group Anagrams (LC 49)

- **Why this problem matters:** it introduces grouping by a *derived* key, which is a step up from grouping by the raw value itself.
- **Which new idea it introduces:** using a `dict` where the key is computed from each item (a sorted tuple of letters, or a letter-count signature) rather than the item verbatim.
- **What to focus on while reading the solution:** two different-looking strings can map to the exact same key — that's the whole mechanism. Compare the sorted-string approach against the 26-length count-tuple approach and notice the complexity difference.
- **Key takeaway:** when "these two things are equivalent under some transformation" is the rule, hash the transformed form, not the original.
- **Common mistakes:** sorting each string costs `O(k log k)` for a string of length `k` — for very long strings, a fixed-size count signature (`O(k)`) is asymptotically better, even though sorting is simpler to write.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
from collections import defaultdict

def group_anagrams(strs: list[str]) -> list[list[str]]:
    groups = defaultdict(list)
    for s in strs:
        key = "".join(sorted(s))     # anagrams share this key
        groups[key].append(s)
    return list(groups.values())
```

---

### Top K Frequent Elements (LC 347)

- **Why this problem matters:** it's the bridge between this topic and `09-heap-priority-queue` — it can be solved with sorting, a heap, or bucket sort, and comparing those approaches teaches you when each tool earns its keep.
- **Which new idea it introduces:** once you have a frequency map, "top K" is a *separate* ranking problem layered on top of it.
- **What to focus on while reading the solution:** the bucket-sort approach (index = frequency, value = list of items with that frequency) achieves `O(n)` — notice how it avoids comparison-based sorting entirely by exploiting that frequency can't exceed `n`.
- **Key takeaway:** don't reach for a full sort just because you need "the top K" — a heap of size K or a frequency bucket array is often better, and the right choice is a complexity conversation.
- **Common mistakes:** sorting the entire frequency map (`O(n log n)`) when the problem constraints hint that `O(n)` bucket sort is expected.
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
from collections import Counter

def top_k_frequent(nums: list[int], k: int) -> list[int]:
    counts = Counter(nums)
    buckets = [[] for _ in range(len(nums) + 1)]   # index = frequency
    for num, freq in counts.items():
        buckets[freq].append(num)

    result = []
    for freq in range(len(buckets) - 1, 0, -1):
        for num in buckets[freq]:
            result.append(num)
            if len(result) == k:
                return result
    return result
```

---

### Product of Array Except Self (LC 238)

- **Why this problem matters:** it's the cleanest introduction to combining a left-to-right pass with a right-to-left pass, a two-direction trick that reappears throughout the guide.
- **Which new idea it introduces:** building the answer from two independent prefix-style passes (prefix product from the left, suffix product from the right) instead of one.
- **What to focus on while reading the solution:** the constraint "no division allowed" is what forces the two-pass structure — division would let you compute `total / nums[i]`, which is simpler but disallowed for reasons worth understanding (zeros, and the point of the exercise).
- **Key takeaway:** when a result at position `i` depends on "everything except position `i`," consider splitting it into "everything before `i`" and "everything after `i`," computed separately.
- **Common mistakes:** allocating two full extra arrays for prefix and suffix products when the output array itself can be reused to hold one of them, missing the `O(1)` extra-space version.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def product_except_self(nums: list[int]) -> list[int]:
    n = len(nums)
    result = [1] * n

    prefix = 1
    for i in range(n):
        result[i] = prefix
        prefix *= nums[i]

    suffix = 1
    for i in range(n - 1, -1, -1):
        result[i] *= suffix
        suffix *= nums[i]

    return result
```

---

### Encode and Decode Strings (LC 271)

- **Why this problem matters:** it's a design problem, not a "find the answer" problem — it asks you to build a lossless, reversible mapping between a `list[str]` and a single `str`, which is a different skill from the lookup/counting problems earlier in this file.
- **Which new idea it introduces:** using a length-prefix scheme (`"<length>#<string>"`, repeated) so decoding never has to guess where one string ends and the next begins — even if the strings themselves contain the delimiter character.
- **What to focus on while reading the solution:** notice why a naive delimiter (like joining with a comma) breaks the moment a string in the list can itself contain a comma — the length-prefix trick sidesteps that entirely by making the delimiter's *position* determined by a number, not by scanning for a character.
- **Key takeaway:** when you need to serialize a variable number of variable-length items into one string, self-describing length prefixes are more robust than choosing "a character that surely won't appear in the data" — a choice that quietly becomes wrong under adversarial input.
- **Common mistakes:** using a fixed single-character delimiter without escaping it, which silently breaks on inputs containing that exact character.
- **Recommended review schedule:** Day 1, Day 3, Day 7.
- **Sketch:**
```python
def encode(strs: list[str]) -> str:
    return "".join(f"{len(s)}#{s}" for s in strs)

def decode(s: str) -> list[str]:
    result = []
    i = 0
    while i < len(s):
        j = s.index("#", i)          # find the delimiter after the length prefix
        length = int(s[i:j])
        start = j + 1
        result.append(s[start:start + length])
        i = start + length
    return result
```

---

### Subarray Sum Equals K (LC 560)

- **Why this problem matters:** it's the problem that makes the connection between §1.1 Hash Map Lookups and §1.3 Prefix Sum unavoidable — it needs both ideas combined, not just one.
- **Which new idea it introduces:** instead of building a full prefix-sum *array* and querying it with two indices, this problem maintains a running prefix sum as a single number, and uses a hash map to count *how many earlier prefix sums* would combine with the current one to form the target — turning "count sub-arrays summing to k" into a Two-Sum-shaped question asked once per element.
- **What to focus on while reading the solution:** the key algebraic step is recognizing that a sub-array `nums[i+1..j]` sums to `k` exactly when `prefix[j] - prefix[i] == k`, i.e. `prefix[i] == prefix[j] - k` — so at each position, you're asking the hash map "how many earlier prefix sums equal `current prefix sum - k`?", which is the exact same "look up the complement" shape as Two Sum.
- **Key takeaway:** prefix sums don't have to be materialized as an array before use — maintaining a running total plus a hash map of "how many times has each prefix sum occurred so far" is a more powerful combination that unlocks counting-style questions a plain prefix array can't answer efficiently on its own.
- **Common mistakes:** forgetting to seed the hash map with `{0: 1}` before the loop starts, to account for a sub-array that sums to `k` starting from index 0 (whose "prefix before it" is the empty prefix, sum 0).
- **Recommended review schedule:** Day 1, Day 3, Day 7, Day 21.
- **Sketch:**
```python
from collections import defaultdict

def subarray_sum(nums: list[int], k: int) -> int:
    prefix_counts = defaultdict(int)
    prefix_counts[0] = 1        # empty prefix, sum 0, seen once
    running_sum = 0
    count = 0

    for num in nums:
        running_sum += num
        count += prefix_counts[running_sum - k]   # how many earlier prefixes complete a sum of k?
        prefix_counts[running_sum] += 1

    return count
```

---

<!-- nav:bottom -->
**◀ Previous:** [Arrays & Hashing — Pattern](02-pattern.md) · **Next ▶:** [Arrays & Hashing — Practice](04-practice.md)
