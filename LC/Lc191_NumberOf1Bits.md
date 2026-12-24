# 191. Number of 1 Bits

**Difficulty:** Easy | **Topics:** Divide and Conquer, Bit Manipulation

**Link:** https://leetcode.com/problems/number-of-1-bits/

You sent the code without a problem number, so I identified it as LC 191 from the `hammingWeight` signature. Tell me if you meant a different one.

---

## Problem Description

Write a function that takes the binary representation of a **positive integer** and returns the number of **set bits** (bits equal to `1`) it has. This count is also called the **Hamming weight**.

**Example 1**
```
Input: n = 11
Output: 3
Explanation: 11 is 1011 in binary, which has three set bits.
```

**Example 2**
```
Input: n = 128
Output: 1
Explanation: 128 is 10000000 in binary, which has one set bit.
```

**Example 3**
```
Input: n = 2147483645
Output: 30
Explanation: 2147483645 is 1111111111111111111111111111101 in binary, which has thirty set bits.
```

**Constraints**
- `1 <= n <= 2^31 - 1`

**Follow-up:** If this function is called many times, how would you optimize it?

---

## Intuition and Key Insight

Two ways to count set bits:

- **Check every bit:** look at the lowest bit (`n & 1` or `n % 2`), then shift right. This takes one step per bit position, up to 31 steps.
- **Clear the lowest set bit (Brian Kernighan's trick):** `n & (n - 1)` removes the **rightmost 1** from `n`. Subtracting 1 flips the lowest set bit to 0 and turns every 0 below it into 1, so the AND wipes out exactly that bit and leaves the higher bits unchanged. Repeating until `n` is 0 takes one step per **set bit**, not per bit position.

Both of your solutions are correct. The first is Kernighan's trick, the second is the shift-and-check loop.

**Pattern to recognize:** "count or manipulate set bits" → `n & (n - 1)` to drop the lowest set bit, `n & -n` to isolate it.

---

## Approaches

### 1. Built-in

```python
class Solution:
    def hammingWeight(self, n: int) -> int:
        return n.bit_count()            # Python 3.10+
        # or: return bin(n).count("1")
```

- **Time:** O(1) for 32-bit inputs
- **Space:** O(1)
- **Verdict:** Fine in practice, but interviewers want the bit logic. Mention it as a shortcut.

### 2. Shift and Check Every Bit (Your Second Solution)

```python
class Solution:
    def hammingWeight(self, n: int) -> int:
        res = 0
        while n:
            res += n % 2                # lowest bit (same as n & 1)
            n = n >> 1                  # drop the lowest bit
        return res
```

- **Time:** O(log n), which is at most 31 iterations here, so O(1) for the fixed-width input
- **Space:** O(1)
- **Verdict:** Correct and simple. It always runs once per bit up to the highest set bit, regardless of how many bits are set. Your `Time: O(1)` note is right under the 32-bit constraint.

### 3. Brian Kernighan's Algorithm (Your First Solution, Optimal)

```python
class Solution:
    def hammingWeight(self, n: int) -> int:
        ans = 0
        while n != 0:
            ans += 1                    # one set bit found
            n = n & (n - 1)             # clear the lowest set bit
        return ans
```

- **Time:** O(k), where k is the number of set bits (at most 31)
- **Space:** O(1)
- **Verdict:** Optimal. It skips the zero bits entirely, so a number like 2^30 takes one iteration instead of 31.

### 4. Lookup Table (For the Follow-Up)

```python
class Solution:
    TABLE = [bin(i).count("1") for i in range(256)]     # built once

    def hammingWeight(self, n: int) -> int:
        return (self.TABLE[n & 0xFF] +
                self.TABLE[(n >> 8) & 0xFF] +
                self.TABLE[(n >> 16) & 0xFF] +
                self.TABLE[(n >> 24) & 0xFF])
```

- **Time:** O(1), four lookups
- **Space:** O(256) for the table
- **Verdict:** The answer to "called many times": precompute the count for every byte once, then split `n` into 4 bytes. A 16-bit table (65,536 entries) needs only 2 lookups.

### 5. Parallel Bit Counting (SWAR)

```python
class Solution:
    def hammingWeight(self, n: int) -> int:
        n = n - ((n >> 1) & 0x55555555)                         # counts in 2-bit groups
        n = (n & 0x33333333) + ((n >> 2) & 0x33333333)          # counts in 4-bit groups
        n = (n + (n >> 4)) & 0x0F0F0F0F                         # counts in 8-bit groups
        return ((n * 0x01010101) & 0xFFFFFFFF) >> 24            # sum the four bytes
```

- **Time:** O(1), a fixed number of operations
- **Space:** O(1)
- **Verdict:** The classic branch-free method, and what hardware `popcount` effectively does. Rarely required in interviews, but a good talking point.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| Built-in | O(1) | O(1) | Shortcut |
| Shift and check | O(bits) | O(1) | Always scans to the highest set bit |
| **Kernighan (yours)** | **O(set bits)** | **O(1)** | **Optimal simple loop** |
| Lookup table | O(1) | O(256) | Best for repeated calls |
| SWAR | O(1) | O(1) | Branch-free |

---

## Walkthrough (Kernighan)

`n = 11` (binary `1011`)

| Iteration | n (binary) | n - 1 (binary) | n & (n - 1) | ans |
|---|---|---|---|---|
| 1 | 1011 | 1010 | 1010 | 1 |
| 2 | 1010 | 1001 | 1000 | 2 |
| 3 | 1000 | 0111 | 0000 | 3 |

`n` is now 0, so return `3`.

---

## Why It Works

Let the lowest set bit of `n` be at position `p`. Then `n - 1` has bit `p` cleared and all bits below `p` set (those were 0 in `n`), with bits above `p` unchanged. ANDing the two gives `n` with only bit `p` removed. Each iteration therefore removes exactly one set bit, so the loop runs exactly (number of set bits) times.

---

## Edge Cases and Pitfalls

- **Power of two** (`128`): one set bit, so Kernighan runs once.
- **All ones** (`2^31 - 1`): 31 iterations, the worst case.
- **`n = 0`:** returns 0 (outside the constraints, but both loops handle it).
- **Negative numbers in Python:** `n & (n - 1)` on a negative integer never reaches 0, because Python integers have infinitely many sign bits, so the loop runs forever. The constraints guarantee positive input here. For 32-bit unsigned semantics, mask first with `n &= 0xFFFFFFFF`.
- **Same issue in the shift loop:** `n >> 1` on a negative number stays negative, so it never reaches 0.
- **`n % 2` vs `n & 1`:** identical for non-negative integers. `&` is the more conventional bit idiom.
- **Two classes in one paste:** your two solutions both define `class Solution`, so keep one per submission.
- **Style note:** your code is correct and the complexity notes are accurate. `ans` and `res` are both fine names.

---

## Interview Follow-Ups

- **"Called many times?"** A lookup table of byte (or 16-bit) counts, as in approach 4.
- **"Is it a power of two?"** `n > 0 and n & (n - 1) == 0` (LC 231).
- **"Count bits for every number from 0 to n?"** Counting Bits (LC 338): `bits[i] = bits[i >> 1] + (i & 1)`.
- **"Hamming distance between two numbers?"** Count the set bits of `a ^ b` (LC 461).
- **"Isolate the lowest set bit?"** `n & -n`.
- **"Reverse the bits?"** Reverse Bits (LC 190).
- **"Can you do better than O(bits)?"** Constant-time SWAR or a hardware `popcount` instruction.

---

## Related Problems

- **338. Counting Bits:** DP over the lowest bit
- **461. Hamming Distance:** popcount of an XOR
- **231. Power of Two:** `n & (n - 1) == 0`
- **190. Reverse Bits:** bit manipulation on 32 bits
- **136. Single Number:** XOR trick
- **268. Missing Number:** XOR of indices and values
- **371. Sum of Two Integers:** XOR and AND for addition
- **1356. Sort Integers by The Number of 1 Bits:** sort with popcount as the key

---
