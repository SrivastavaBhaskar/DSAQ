[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Arrays & Hashing — Basics](01-basics.md) · **Next ▶:** [Arrays & Hashing — Guided Solutions](03-guided-solutions.md)

## 1. Arrays & Hashing

The core idea behind most of the sub-patterns here is the same trade: spend a little extra memory on a `dict` or `set` so that a lookup, which would take `O(n)` time by scanning a list, takes `O(1)` time instead. The last sub-pattern, Cyclic Sort, pushes that idea one step further — when the input's values are tightly bounded, the array itself can double as the hash map, getting the same `O(1)`-lookup benefit with `O(1)` extra space instead of `O(n)`. Once these trades feel automatic, a huge fraction of "easy" and "medium" array problems become mechanical.

---

### 1.1 Hash Map Lookups

**Recognition clues**
- You need to find "the other value that completes a pair" (e.g. a target sum).
- You're checking "have I seen this key before, and if so, what was associated with it?"
- The brute-force solution is a nested loop comparing every pair of elements.

**Intuition**
A hash map lets you trade a second loop for a single lookup. Instead of asking "does some other element satisfy my condition?" by scanning the whole array again, you record what you've seen as you go, so the answer to "have I seen X?" is instant.

**Generic algorithm**
1. Create an empty hash map.
2. Iterate through the array once.
3. For each element, compute the "complement" or "key" you'd need to have already seen.
4. If that key is in the map, you've found your answer — return it.
5. Otherwise, store the current element (and its index/value) in the map and continue.

**Python template**
```python
def hash_map_lookup(nums: list[int], target: int) -> list[int]:
    seen = {}  # value -> index
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []
```

**Worked example**
Trace `hash_map_lookup([2, 7, 11, 15], 9)` step by step:

| `i` | `num` | `complement = 9 - num` | is complement in `seen`? | action |
|---|---|---|---|---|
| 0 | 2 | 7 | no (`seen` is empty) | store `seen[2] = 0` |
| 1 | 7 | 2 | **yes** (`seen[2] = 0`) | return `[0, 1]` |

Notice the loop never needs to look *ahead* — by the time index `1` asks "have I seen 2 before?", index `0` has already answered that question by populating `seen`. This is the entire trick: turn a question about the future ("will some later element complete my pair?") into a question about the past ("did some earlier element already show up?"), which a hash map answers in `O(1)`.

**Time complexity** `O(n)` — one pass, `O(1)` average lookup per element.
**Space complexity** `O(n)` — the hash map can hold up to `n` entries.

**Common mistakes**
- Checking `if num in seen` against yourself before you've stored anything else — make sure you look for the *complement*, not the number itself.
- Storing the current element in the map *before* checking for its complement, which can incorrectly match an element with itself.

**Variations**
- Map a value to a list of indices when duplicates matter.
- Map a value to a count instead of an index (see 1.4 Frequency Counting).

**Related patterns**
- [1.2 Hash Set (Membership & Dedup)](#12-hash-set-membership--dedup)
- [1.4 Frequency Counting](#14-frequency-counting)
- [1.5 Cyclic Sort (Index as a Hash Key)](#15-cyclic-sort-index-as-a-hash-key), an alternative when the values are known to be a bounded range like `1..n`

---

### 1.2 Hash Set (Membership & Dedup)

**Recognition clues**
- The question only cares whether a value exists, not what's associated with it.
- You need to remove duplicates or check "is this array made only of unique values?"
- You need to check membership of many values against a fixed collection repeatedly.

**Intuition**
When you don't need a value attached to each key, a `set` is a leaner tool than a `dict` for the same `O(1)` membership check. Building a set from a collection is also the fastest way to de-duplicate it.

**Generic algorithm**
1. Convert the input (or the relevant portion of it) into a `set`.
2. Compare the set's size to the original list's length, or query membership of specific values.
3. Return based on that comparison/query.

**Python template**
```python
def has_duplicates(nums: list[int]) -> bool:
    seen = set()
    for num in nums:
        if num in seen:
            return True
        seen.add(num)
    return False
```

**Worked example**
Trace `has_duplicates([1, 2, 3, 2])`:

| `num` | is `num` in `seen`? | action | `seen` afterward |
|---|---|---|---|
| 1 | no | add it | `{1}` |
| 2 | no | add it | `{1, 2}` |
| 3 | no | add it | `{1, 2, 3}` |
| 2 | **yes** | return `True` immediately | — |

Compare this to the brute-force nested loop, which for this same input would compare `nums[0]` against `nums[1], nums[2], nums[3]`, then `nums[1]` against `nums[2], nums[3]`, and so on — up to 6 comparisons for 4 elements. The set-based version does at most 4 checks total, one per element, and often finishes early (as it did here, stopping at the 4th element instead of scanning further).

**Time complexity** `O(n)`.
**Space complexity** `O(n)` in the worst case (no duplicates, every element gets stored).

**Common mistakes**
- Using `list` membership (`num in some_list`) instead of `set` membership — this silently degrades your algorithm to `O(n²)`.
- Forgetting that converting to a `set` loses ordering, which matters if the problem asks for something order-sensitive.

**Variations**
- Two sets can be intersected (`set_a & set_b`) or unioned (`set_a | set_b`) to compare collections directly.
- A `set` of "visited" states shows up constantly outside this topic too (graphs, backtracking).

**Related patterns**
- [1.1 Hash Map Lookups](#11-hash-map-lookups)
- [1.5 Cyclic Sort (Index as a Hash Key)](#15-cyclic-sort-index-as-a-hash-key), an `O(1)`-space alternative when values are a bounded range

---

### 1.3 Prefix Sum

**Recognition clues**
- The problem repeatedly asks for the sum (or product) of a sub-range of the array.
- You see phrases like "range sum query" or "product of all elements except self."
- Recomputing a sub-range sum from scratch every time would be `O(n)` per query, and there are many queries.

**Intuition**
Precompute cumulative sums once, so any range sum becomes a subtraction of two precomputed values instead of a fresh loop. The one-time `O(n)` setup cost is paid back the moment you have more than one range query.

**Generic algorithm**
1. Build a `prefix` array where `prefix[i]` = sum of `nums[0..i-1]` (so `prefix[0] = 0`).
2. For a query asking for the sum of `nums[left..right]` inclusive, compute `prefix[right + 1] - prefix[left]`.
3. For "except self" style problems, build prefix products from the left and suffix products from the right, then multiply them position by position.

**Python template**
```python
def build_prefix_sums(nums: list[int]) -> list[int]:
    prefix = [0] * (len(nums) + 1)
    for i, num in enumerate(nums):
        prefix[i + 1] = prefix[i] + num
    return prefix

def range_sum(prefix: list[int], left: int, right: int) -> int:
    return prefix[right + 1] - prefix[left]
```

**Worked example**
For `nums = [2, 4, 1, 3]`, the prefix array is built as:

| `i` | `nums[i]` | `prefix[i+1] = prefix[i] + nums[i]` |
|---|---|---|
| — | — | `prefix[0] = 0` |
| 0 | 2 | `prefix[1] = 0 + 2 = 2` |
| 1 | 4 | `prefix[2] = 2 + 4 = 6` |
| 2 | 1 | `prefix[3] = 6 + 1 = 7` |
| 3 | 3 | `prefix[4] = 7 + 3 = 10` |

So `prefix = [0, 2, 6, 7, 10]`. To find the sum of `nums[1..3]` (i.e. `4 + 1 + 3 = 8`), compute `range_sum(prefix, 1, 3) = prefix[4] - prefix[1] = 10 - 2 = 8` — matching the direct sum, but computed with one subtraction instead of a fresh loop.

**Time complexity** `O(n)` to build, `O(1)` per query afterward.
**Space complexity** `O(n)` for the prefix array.

**Common mistakes**
- Off-by-one errors on whether `prefix[i]` includes or excludes `nums[i]` — pick one convention (exclusive, as above) and stay consistent.
- Forgetting the array needs to be size `n + 1` to represent "sum of zero elements" cleanly.

**Variations**
- Prefix XOR instead of prefix sum for "range XOR" problems.
- Left-to-right prefix product combined with right-to-left suffix product (used in Product of Array Except Self).

**Related patterns**
- [1.4 Frequency Counting](#14-frequency-counting)
- `11-intervals` for range problems that use sorting instead of prefix sums.

---

### 1.4 Frequency Counting

**Recognition clues**
- The problem talks about "how many times does X appear," "the most/least frequent," or "top K frequent."
- Two collections are compared for having the "same elements the same number of times" (e.g. anagrams).

**Intuition**
A hash map from value → count turns "how often" questions into a single pass plus `O(1)` lookups, instead of scanning for each value individually. Once you have counts, ranking or grouping by frequency is a second, independent step.

**Generic algorithm**
1. Build a frequency map with one pass over the input (`Counter` does this in one call).
2. If you need the top/bottom K by frequency, sort the map's items by count, or use a heap for large inputs (see `09-heap-priority-queue`).
3. If comparing two collections, compare their frequency maps for equality.

**Python template**
```python
from collections import Counter

def most_frequent(items: list[str], k: int) -> list[str]:
    freq = Counter(items)
    return [item for item, _ in freq.most_common(k)]
```

**Worked example**
For `items = ["a", "b", "a", "c", "b", "a"]`, `Counter(items)` produces `{'a': 3, 'b': 2, 'c': 1}` in one pass. Asking for `most_frequent(items, 2)` then just reads the two highest counts off that map: `['a', 'b']`. The expensive part (counting) happens once; ranking is a cheap second step layered on top of already-computed data, rather than re-scanning `items` for every candidate answer.

**Time complexity** `O(n)` to build the counts; `O(n log n)` if you sort by frequency, or `O(n log k)` with a size-`k` heap.
**Space complexity** `O(n)` for the frequency map.

**Common mistakes**
- Comparing two `Counter`/`dict` objects with `==` works fine in Python, but forgetting that two lists with the same elements in different orders are *not* equal without converting to a frequency map first.
- Sorting the entire map by frequency when only the top K is needed — wastes time on large inputs (a heap is better; see `09-heap-priority-queue`).

**Variations**
- Grouping instead of counting: map a computed key (like a sorted string) to a list of original items (used in Group Anagrams).
- Bucket sort by frequency for `O(n)` "top K frequent" when K is close to n.

**Related patterns**
- [1.1 Hash Map Lookups](#11-hash-map-lookups)
- `09-heap-priority-queue` §9.1 Top-K Elements, for large-scale frequency ranking.

---

### 1.5 Cyclic Sort (Index as a Hash Key)

**Recognition clues**
- The array contains `n` (or close to `n`) numbers drawn from a known, bounded range — very often exactly `1..n` or `0..n-1`.
- The problem asks you to find a missing number, a duplicate number, or "the first missing positive," and specifically calls out an `O(1)`-extra-space expectation.
- A hash-set solution (§1.2) would work, but the problem explicitly disallows the `O(n)` extra space that requires.

**Intuition**
When every value is guaranteed to belong to a known, bounded range, the array's own indices can serve as a "hash map" for free — value `v` naturally "belongs" at index `v` (or `v - 1`), so you can place each number where it belongs by repeatedly swapping it into position. Once every number that *can* be correctly placed *is* correctly placed, a single final pass reveals any index whose value doesn't match — that mismatch is exactly the missing or duplicate number the problem is asking for.

**Generic algorithm**
1. Walk through the array with an index `i`, starting at 0.
2. While `nums[i]` belongs at a different index (i.e. `nums[i]` is in range and not already correctly placed), swap `nums[i]` with the element currently sitting at its correct position.
3. Only advance `i` once the element currently at position `i` is either correctly placed or out of range (can never be placed).
4. After one such pass, scan the array again: any index `i` where `nums[i] != i + 1` (using the 1-indexed convention) reveals a missing or duplicate value.

**Python template**
```python
def cyclic_sort(nums: list[int]) -> None:
    i = 0
    while i < len(nums):
        correct_index = nums[i] - 1     # where nums[i] "belongs", for a 1..n range
        if 0 <= correct_index < len(nums) and nums[i] != nums[correct_index]:
            nums[i], nums[correct_index] = nums[correct_index], nums[i]   # swap into place
        else:
            i += 1                       # already placed, or permanently out of range
```

**Worked example**
Trace `cyclic_sort([3, 1, 2])` (values `1..3`, belonging at indices `0..2`):

| step | `nums` | `i` | what happens |
|---|---|---|---|
| start | `[3, 1, 2]` | 0 | `nums[0] = 3` belongs at index 2, which holds `2` (not `3`) → swap |
| after swap | `[2, 1, 3]` | 0 | `nums[0] = 2` belongs at index 1, which holds `1` (not `2`) → swap |
| after swap | `[1, 2, 3]` | 0 | `nums[0] = 1` belongs at index 0 and is already there → advance |
| | `[1, 2, 3]` | 1 | `nums[1] = 2` already correctly placed → advance |
| | `[1, 2, 3]` | 2 | `nums[2] = 3` already correctly placed → advance, loop ends |

Every value ends up at index `value - 1`. If a value were missing (say, the input were `[3, 1, 3]` instead), the final pass would find `nums[1] != 2`, immediately revealing `2` as the missing number — no hash set ever needed.

**Time complexity** `O(n)` — although the `while` loop looks like it could repeat per index, each swap places at least one more element into its final correct position permanently, so the total number of swaps across the whole run is bounded by `n`.
**Space complexity** `O(1)` — the array is rearranged in place, with no auxiliary hash set or map.

**Common mistakes**
- Advancing `i` unconditionally on every iteration (like a normal `for` loop), instead of only advancing once the current position holds a correctly-placed or out-of-range value — this misses swaps and leaves the array only partially sorted.
- Getting the off-by-one wrong between a `1..n` range (correct index is `value - 1`) and a `0..n-1` range (correct index is `value`) — always re-derive this from the problem's actual value range rather than assuming.
- Reaching for cyclic sort when the value range *isn't* tightly bounded to roughly `n` — outside that specific setup, a hash set (§1.2) is simpler and just as correct.

**Variations**
- Finding all duplicates: after the placement pass, every index where `nums[i] != i + 1` holds a value that's a duplicate of whatever *is* correctly sitting at index `value - 1`.
- Finding the first missing positive: run the same placement pass (ignoring values outside `1..n`, since they can never be part of the answer), then the first index that doesn't match its expected value gives the answer directly.

**Related patterns**
- [1.1 Hash Map Lookups](#11-hash-map-lookups) and [1.2 Hash Set (Membership & Dedup)](#12-hash-set-membership--dedup), the `O(n)`-space techniques this pattern replaces when the value range allows it.

---

<!-- nav:bottom -->
**◀ Previous:** [Arrays & Hashing — Basics](01-basics.md) · **Next ▶:** [Arrays & Hashing — Guided Solutions](03-guided-solutions.md)
