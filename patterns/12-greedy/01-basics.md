[← Patterns Index](../patterns.md) · [Repo Home](../../readme.md)

<!-- nav:top -->
**◀ Previous:** [Intervals — Practice Solutions](../11-intervals/05-practice-solutions.md) · **Next ▶:** [Greedy — Pattern](02-pattern.md)

# Basics — Greedy

## Where this fits

1. **`01-basics.md`** (this file) — the Python knowledge this topic needs.
2. **`02-pattern.md`** — the general technique.
3. **`03-guided-solutions.md`** — classic problems, explained.
4. **`04-practice.md`** — problems with no hints.
5. **`05-practice-solutions.md`** — the answer key.

## Before you start

> No new Python mechanics here — this topic is more about a way of thinking than new syntax. You'll reuse plain loops and comparisons from every earlier topic. What's new is the *justification* behind why a simple, locally-best choice at each step produces a globally optimal answer.

## A greedy choice: locally best, right now

A greedy algorithm makes the choice that looks best *at this exact moment*, without reconsidering it later, and never looking further ahead than the current step.

```python
def max_single_pass(nums: list[int]) -> int:
    best = nums[0]
    for num in nums[1:]:
        best = max(best, num)     # the "greedy" choice: keep whichever is bigger, right now
    return best
```

This is trivially correct for "find the maximum," but greedy gets interesting once the locally-best choice affects *future* choices, and it's not obvious the local choice won't paint you into a corner.

## The risk: greedy isn't always correct

Not every problem can be solved greedily. Consider making change for 6 cents with coins `[1, 3, 4]`: greedily always taking the largest coin that fits gives `4 + 1 + 1` (3 coins), but the optimal answer is `3 + 3` (2 coins). Greedy failed here because the largest-coin choice wasn't actually optimal once you look ahead.

This is why every problem in this topic comes with a justification for *why* the greedy choice works — you're expected to be able to explain that reasoning, not just recognize "this looks greedy."

## A running "best so far" is the most common shape

```python
def max_subarray_sum(nums: list[int]) -> int:
    best = nums[0]
    current = nums[0]
    for num in nums[1:]:
        current = max(num, current + num)   # extend, or restart here — pick the greedier option
        best = max(best, current)
    return best

print(max_subarray_sum([-2, 1, -3, 4, -1, 2, 1, -5, 4]))  # => 6
```

At each step, the "greedy" decision is: is it better to extend the current running subarray, or abandon it and start fresh at this element? Choosing whichever is bigger, right now, turns out to be provably optimal here (you'll see the full justification in `02-pattern.md`'s Kadane's Algorithm section).

## Reachability: a running "farthest so far" only ever grows

A different flavor of greedy shows up in problems about whether some goal is *reachable* at all — instead of a running sum, you track the farthest point reachable so far, and it never needs to decrease:

```python
def farthest_reachable(jumps: list[int]) -> int:
    farthest = 0
    for i, jump in enumerate(jumps):
        if i > farthest:
            break              # this index was never reachable in the first place
        farthest = max(farthest, i + jump)
    return farthest

print(farthest_reachable([2, 3, 1, 1, 4]))   # => 4 (the last index)
```

The greedy choice here is subtle: you never need to decide *which* jump to take — only maintain the single fact "the farthest index reachable using any combination of jumps seen so far." Because `farthest` only ever grows (or stays the same), checking `i > farthest` at each step is enough to know the instant reachability breaks down, without simulating any specific path.

## Tracking a range instead of a single value

Some greedy problems can't commit to one exact running value, because a wildcard or ambiguous choice keeps multiple outcomes simultaneously possible — the fix is tracking a `lo`/`hi` range of everything currently achievable, instead of one number:

```python
def stays_non_negative_range(deltas: list[int]) -> bool:
    lo = hi = 0
    for delta in deltas:
        if delta == 0:            # ambiguous: could count as -1 or +1
            lo -= 1
            hi += 1
        else:
            lo += delta
            hi += delta
        if hi < 0:
            return False           # even the best-case interpretation has gone negative
        lo = max(lo, 0)             # the worst case can't go below what's actually achievable
    return True
```

`hi` tracks the most optimistic running total achievable so far (every ambiguous choice resolved in your favor), and `lo` tracks the least optimistic. If `hi` itself goes negative, *no* interpretation can save it — fail immediately. If `lo` goes negative, that's fine as long as `hi` hasn't, since some other interpretation of the ambiguous choices keeps things non-negative — which is exactly why `lo` gets clamped at `0` rather than trusted at face value.

## Try it yourself

- Trace `max_subarray_sum([1, -2, 3, 4, -1])` by hand, writing down `current` and `best` at each step.
- Think of a real-life scenario where "always take the best option available right now" fails to give the best overall outcome (the coin-change example above is one; try to think of another).
- Modify `max_single_pass` to also track the *index* of the maximum, not just its value.
- Trace `farthest_reachable([1, 0, 1, 0])` by hand — at which index does `i > farthest` first become true, and why?
- Trace `stays_non_negative_range([1, 0, 0, -3])` by hand, writing down `lo` and `hi` at each step.

## ✅ You're ready when you can…

- [ ] Explain what makes a choice "greedy" in your own words.
- [ ] Give an example where a greedy approach fails to find the optimal answer.
- [ ] Trace a running "best so far" loop and predict its output.
- [ ] Explain why greedy problems require a justification, not just an algorithm.
- [ ] Explain why a "farthest reachable so far" value never needs to decrease once updated.
- [ ] Explain why a `lo`/`hi` range (not a single running value) is sometimes necessary, and why `lo` gets clamped at 0 while `hi` triggers an immediate failure.

When those feel natural, move on to [`02-pattern.md`](02-pattern.md).

---

<!-- nav:bottom -->
**◀ Previous:** [Intervals — Practice Solutions](../11-intervals/05-practice-solutions.md) · **Next ▶:** [Greedy — Pattern](02-pattern.md)
