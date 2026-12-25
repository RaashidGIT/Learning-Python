# 383. Ransom Note

**Difficulty:** Easy | **Topics:** Hash Table, String, Counting

**Link:** https://leetcode.com/problems/ransom-note/

You sent the code without a problem number, so I identified it as LC 383 from the `canConstruct` signature. Tell me if you meant a different one.

---

## Problem Description

Given two strings `ransomNote` and `magazine`, return `true` if `ransomNote` can be constructed by using the letters from `magazine`, and `false` otherwise.

Each letter in `magazine` can only be used **once** in `ransomNote`.

**Example 1**
```
Input: ransomNote = "a", magazine = "b"
Output: false
```

**Example 2**
```
Input: ransomNote = "aa", magazine = "ab"
Output: false
```

**Example 3**
```
Input: ransomNote = "aa", magazine = "aab"
Output: true
```

**Constraints**
- `1 <= ransomNote.length, magazine.length <= 10^5`
- `ransomNote` and `magazine` consist of lowercase English letters.

## Intuition and Key Insight

The note can be built exactly when, for **every letter**, the magazine has at least as many copies as the note needs. So:

1. Count the letters available in the magazine.
2. Walk through the note and spend one copy per letter. If a letter is missing or used up, fail.

**Pattern to recognize:** "can A be built from the resources in B, each used once" → frequency counting and subtraction.

---

## Approaches

### 1. Brute Force: Remove Letters One at a Time

```python
class Solution:
    def canConstruct(self, ransomNote: str, magazine: str) -> bool:
        mag = list(magazine)
        for c in ransomNote:
            if c in mag:
                mag.remove(c)           # O(m) search and shift
            else:
                return False
        return True
```

- **Time:** O(n x m)
- **Space:** O(m)
- **Verdict:** Correct, but with both strings up to 10^5 it is about 10^10 operations, so it times out.

### 2. Counter Dictionary, Then Spend (Your First Solution, Fixed)

```python
class Solution:
    def canConstruct(self, ransomNote: str, magazine: str) -> bool:
        counter = {}
        for c in magazine:
            if c in counter:
                counter[c] += 1
            else:
                counter[c] = 1

        for c in ransomNote:                    # dedented: runs after counting is finished
            if c not in counter:
                return False
            elif counter[c] == 1:
                del counter[c]                  # last copy used up
            else:
                counter[c] -= 1

        return True
```

- **Time:** O(m + n)
- **Space:** O(1), at most 26 keys
- **Verdict:** Optimal. Deleting keys when they hit zero is what makes the `c not in counter` check mean "missing or exhausted".

### 3. `defaultdict` (Your Second Solution)

```python
from collections import defaultdict

class Solution:
    def canConstruct(self, ransomNote: str, magazine: str) -> bool:
        counter = defaultdict(int)
        for c in magazine:
            counter[c] += 1                     # missing keys start at 0

        for c in ransomNote:
            counter[c] -= 1
            if counter[c] < 0:                  # needed more than the magazine has
                return False
        return True
```

- **Time:** O(m + n)
- **Space:** O(1)
- **Verdict:** Shorter, because you can just decrement and check for a negative count, so no deletion logic is needed.

### 4. `Counter` Subtraction (Your Third Solution)

```python
from collections import Counter

class Solution:
    def canConstruct(self, ransomNote: str, magazine: str) -> bool:
        counter = Counter(magazine)
        return not (Counter(ransomNote) - counter)
```

- **Time:** O(m + n)
- **Space:** O(1)
- **Verdict:** `Counter(ransomNote) - counter` keeps only letters the note needs **more** of than the magazine has. If the result is empty, the note can be built. An alternative is `Counter(ransomNote) <= Counter(magazine)` on Python 3.10+.

### 5. Fixed-Size Array

```python
class Solution:
    def canConstruct(self, ransomNote: str, magazine: str) -> bool:
        if len(ransomNote) > len(magazine):
            return False                        # quick reject
        count = [0] * 26
        for c in magazine:
            count[ord(c) - ord("a")] += 1
        for c in ransomNote:
            i = ord(c) - ord("a")
            count[i] -= 1
            if count[i] < 0:
                return False
        return True
```

- **Time:** O(m + n)
- **Space:** O(1), 26 slots
- **Verdict:** Fastest in practice and the natural form in C++ or Java. The length check at the top rejects impossible cases instantly.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| Remove from list | O(n x m) | O(m) | TLE |
| **Dict, delete at zero (yours)** | **O(m + n)** | **O(1)** | **Optimal** |
| `defaultdict` decrement | O(m + n) | O(1) | Shorter |
| `Counter` subtraction | O(m + n) | O(1) | Shortest |
| Array of 26 | O(m + n) | O(1) | Fastest in practice |

---

## Walkthrough

`ransomNote = "aa"`, `magazine = "aab"`

**Count the magazine:** `{a: 2, b: 1}`

| Note letter | In counter? | Action | counter after |
|---|---|---|---|
| a | Yes (2) | decrement | {a: 1, b: 1} |
| a | Yes (1) | last copy, delete | {b: 1} |

Note finished, so return `True`.

Failing case, `ransomNote = "aa"`, `magazine = "ab"`: counter is `{a: 1, b: 1}`. The first `a` deletes the key, and the second `a` finds it missing, so return `False`.

---

## Why It Works

The counter holds how many copies of each letter remain available. Each note letter consumes one copy. The build succeeds exactly when no letter is ever requested while its remaining count is zero, which is the condition "for every letter, magazine count >= note count". Counting first and spending second is what guarantees the check sees the **full** magazine.

---

## Edge Cases and Pitfalls

- **Note longer than the magazine:** always `False`, so a length check can exit early.
- **Letter missing entirely** (`"a"`, `"b"`): `False`.
- **Enough letters overall but not of the right type:** the counts must match per letter, not just in total.
- **Repeated letters:** this is why you need counts rather than a set (`"aa"` against `"ab"` fails).
- **Counting inside the wrong loop:** the nesting bug in your first block. Counting must finish before spending begins.
- **Using a set:** only records presence, so `"aa"` vs `"ab"` would wrongly return `True`.
- **Counter subtraction drops non-positive counts:** that is what makes the empty-result test work.
- **Style note:** the `if c in counter ... else` pattern can be shortened to `counter[c] = counter.get(c, 0) + 1`, or `Counter`.

---

## Interview Follow-Ups

- **"Why not sort both strings?"** Sorting works for anagram checks but not directly here, and it is O(n log n). Counting is linear.
- **"What if characters are Unicode?"** Use a dictionary or `Counter`, since the 26-slot array assumes lowercase English.
- **"What if the same magazine serves many notes?"** Count the magazine once and reuse a copy of that counter for each note.
- **"What if letters can be reused?"** Then only a set check is needed.
- **"What about case insensitivity?"** Normalize with `.lower()` first.
- **"Can you do better than O(m + n)?"** No, you must read both strings.

---

## Related Problems

- **242. Valid Anagram:** equal counts in both directions
- **49. Group Anagrams:** counts as a key
- **771. Jewels and Stones:** membership counting
- **387. First Unique Character in a String:** frequency counting
- **1160. Find Words That Can Be Formed by Characters:** the same check per word
- **409. Longest Palindrome:** pairing letters by count
- **438. Find All Anagrams in a String:** sliding window counts
- **567. Permutation in String:** sliding window counts

---
