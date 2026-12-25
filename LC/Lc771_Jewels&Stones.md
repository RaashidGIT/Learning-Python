# 771. Jewels and Stones

**Difficulty:** Easy | **Topics:** Hash Table, String

**Link:** https://leetcode.com/problems/jewels-and-stones/

You sent the code without a problem number, so I identified it as LC 771 from the `numJewelsInStones` signature. Tell me if you meant a different one.

---

## Problem Description

You're given strings `jewels` representing the types of stones that are jewels, and `stones` representing the stones you have. Each character in `stones` is a type of stone you have. You want to know how many of the stones you have are also jewels.

Letters are case sensitive, so `"a"` is considered a different type of stone from `"A"`.

**Example 1**
```
Input: jewels = "aA", stones = "aAAbbbb"
Output: 3
```

**Example 2**
```
Input: jewels = "z", stones = "ZZ"
Output: 0
```

**Constraints**
- `1 <= jewels.length, stones.length <= 50`
- `jewels` and `stones` consist of only English letters.
- All the characters of `jewels` are **unique**.

---

## Intuition and Key Insight

For each stone, the only question is "is this character one of the jewel types?" That is a membership test. Testing membership in a string costs O(m) (it scans the characters), while testing membership in a **hash set** costs O(1) on average. So build a set of the jewel types once, then scan the stones.

Both of your solutions are correct. The second just swaps the slow membership test for a fast one.

**Pattern to recognize:** "count items that belong to a given collection" → put the collection in a hash set, then scan.

---

## Approaches

### 1. Brute Force: Membership in the String (Your First Solution)

```python
class Solution:
    def numJewelsInStones(self, jewels: str, stones: str) -> int:
        count = 0
        for stone in stones:
            if stone in jewels:         # linear scan of jewels
                count += 1
        return count
```

- **Time:** O(n x m), where n = len(stones) and m = len(jewels)
- **Space:** O(1)
- **Verdict:** Correct and perfectly fine at these sizes (at most 50 x 50). It is the baseline to mention.

### 2. Hash Set (Your Second Solution, Optimal)

```python
class Solution:
    def numJewelsInStones(self, jewels: str, stones: str) -> int:
        s = set(jewels)                 # O(m) to build
        count = 0
        for stone in stones:
            if stone in s:              # O(1) average lookup
                count += 1
        return count
```

- **Time:** O(n + m)
- **Space:** O(m) for the set (at most 52 distinct letters, so effectively O(1))
- **Verdict:** Optimal and the expected answer.

### 3. One-Liner

```python
class Solution:
    def numJewelsInStones(self, jewels: str, stones: str) -> int:
        s = set(jewels)
        return sum(stone in s for stone in stones)
```

- **Time:** O(n + m)
- **Space:** O(m)
- **Verdict:** `True` counts as 1 in `sum`, so this is the Pythonic form of approach 2.

### 4. Counter of Stones

```python
from collections import Counter

class Solution:
    def numJewelsInStones(self, jewels: str, stones: str) -> int:
        count = Counter(stones)
        return sum(count[j] for j in jewels)
```

- **Time:** O(n + m)
- **Space:** O(1) (at most 52 keys)
- **Verdict:** Flips the roles: count each stone type once, then sum the counts of the jewel types. Because jewels are unique, nothing is double counted. This is the better choice if you must answer many different `jewels` queries against the same `stones`.

### 5. Fixed-Size Array (ASCII)

```python
class Solution:
    def numJewelsInStones(self, jewels: str, stones: str) -> int:
        is_jewel = [False] * 128
        for j in jewels:
            is_jewel[ord(j)] = True
        return sum(is_jewel[ord(s)] for s in stones)
```

- **Time:** O(n + m)
- **Space:** O(1), a fixed 128 slots
- **Verdict:** Avoids hashing entirely. It is the form to use in C++ or Java, and it relies on the English-letters constraint.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| **String membership (yours)** | **O(n x m)** | **O(1)** | **Fine at n, m ≤ 50** |
| **Hash set (yours)** | **O(n + m)** | **O(m)** | **Optimal, standard** |
| Counter of stones | O(n + m) | O(1) | Good for repeated queries |
| Boolean array | O(n + m) | O(1) | No hashing |

---

## Walkthrough (Hash Set)

`jewels = "aA"`, `stones = "aAAbbbb"`, so `s = {'a', 'A'}`

| stone | In `s`? | count |
|---|---|---|
| a | Yes | 1 |
| A | Yes | 2 |
| A | Yes | 3 |
| b | No | 3 |
| b | No | 3 |
| b | No | 3 |
| b | No | 3 |

Result: `3`.

---

## Why It Works

Every stone is judged independently: it counts exactly when its character is a jewel type. The set holds every jewel type, so the membership test gives the right answer for each stone, and summing over all stones gives the total. The uniqueness guarantee on `jewels` matters only for the Counter version, where a repeated jewel letter would be counted twice.

---

## Edge Cases and Pitfalls

- **No jewels in stones** (`"z"`, `"ZZ"`): returns `0`.
- **Case sensitivity:** `'a'` and `'A'` are different, so do not lowercase anything.
- **All stones are jewels:** returns `len(stones)`.
- **Swapped arguments:** `jewels` comes first. Swapping them gives wrong answers on asymmetric inputs.
- **Duplicate jewels** (not allowed here): the set version still works, but the Counter version would double count.
- **Python substring trap:** `stone in jewels` is a substring test, which works for single characters but would behave differently for longer strings. Here each `stone` is one character, so it is fine.
- **Two classes in one paste:** both solutions define `class Solution`, so submit one at a time.
- **Style note:** your code is correct and the complexity comments are accurate. The variable `s` is vague, so `jewel_set` reads better, and there is trailing whitespace after the last `return count`.

---

## Interview Follow-Ups

- **"Many queries against the same jewels?"** Build the set once and reuse it.
- **"Many different jewel sets against the same stones?"** Build a `Counter` of the stones once, and each query is O(m) (approach 4).
- **"Why a set over a string?"** O(1) average membership instead of O(m).
- **"What if characters are Unicode?"** Use the set version. The fixed array assumes ASCII.
- **"What if jewels can repeat?"** Deduplicate with `set(jewels)` first.
- **"Can you do better than O(n + m)?"** No, you must read both inputs.

---

## Related Problems

- **1. Two Sum:** hash lookup for existence
- **217. Contains Duplicate:** hash set membership
- **242. Valid Anagram:** frequency counting
- **383. Ransom Note:** counts of available letters
- **387. First Unique Character in a String:** frequency counting
- **1941. Check if All Characters Have Equal Number of Occurrences:** counting
- **1160. Find Words That Can Be Formed by Characters:** counts per word
- **2185. Counting Words With a Given Prefix:** scanning with a test

---
