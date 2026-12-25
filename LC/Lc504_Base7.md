# 504. Base 7

**Difficulty:** Easy | **Topics:** Math

**Link:** https://leetcode.com/problems/base-7/

You sent the code without a problem number, so I identified it as LC 504 from the `convertToBase7` signature. Tell me if you meant a different one.

---

## Problem Description

Given an integer `num`, return a **string of its base 7 representation**.

**Example 1**
```
Input: num = 100
Output: "202"
```

**Example 2**
```
Input: num = -7
Output: "-10"
```

**Constraints**
- `-10^7 <= num <= 10^7`

---

## Intuition and Key Insight

To convert to base `b`, repeatedly divide by `b` and collect the remainders. Each remainder is the next digit, starting from the **least significant** one, so the digits come out in reverse and must be flipped at the end.

For negative numbers, convert the absolute value and attach a `-` sign. Zero is a special case, because the loop body never runs for it.

Your solution does exactly this: it collects remainders, appends `'-'` at the end for negatives (so it lands at the front after the reverse), and reverses once.

**Pattern to recognize:** "convert an integer to another base" → divide and mod loop, digits collected in reverse. The same idea covers Convert to Base -2 (LC 1017), Excel Sheet Column Title (LC 168) and Add Binary (LC 67).

---

## Approaches

<img width="831" height="652" alt="image" src="https://github.com/user-attachments/assets/03fd842f-1db4-48a0-9e50-283fecd7d5ff" />

### 1. Iterative Divide and Mod (Your Solution, Optimal)

```python
class Solution:
    def convertToBase7(self, num: int) -> str:
        if num == 0:
            return '0'                          # the loop below would produce an empty string

        original_num = num
        num = abs(num)
        remainders = []

        while num > 0:
            remainder = num % 7                 # next digit, least significant first
            remainders.append(str(remainder))
            num //= 7

        if original_num < 0:
            remainders.append('-')              # becomes the leading sign after the reverse
        remainders.reverse()
        return ''.join(remainders)
```

- **Time:** O(log₇ |n|), one iteration per base-7 digit
- **Space:** O(log₇ |n|) for the digit list
- **Verdict:** Optimal and the expected interview answer. Appending digits to a list and reversing once avoids the quadratic cost of prepending to a string.

### 2. Recursion

```python
class Solution:
    def convertToBase7(self, num: int) -> str:
        if num < 0:
            return '-' + self.convertToBase7(-num)
        if num < 7:
            return str(num)
        return self.convertToBase7(num // 7) + str(num % 7)
```

- **Time:** O(log₇ |n|)
- **Space:** O(log₇ |n|) for the recursion stack, plus string concatenation at each level
- **Verdict:** Very compact, and the recursion naturally emits the most significant digit first, so there is no reverse. Depth is at most about 9 here, so no stack concern.

### 3. Sign Handled Separately, String Prepend

```python
class Solution:
    def convertToBase7(self, num: int) -> str:
        if num == 0:
            return "0"
        sign = "-" if num < 0 else ""
        num = abs(num)
        res = ""
        while num:
            res = str(num % 7) + res            # prepend, so no reverse needed
            num //= 7
        return sign + res
```

- **Time:** O(d²) in general because each prepend copies the string, where d is the digit count, but d is at most 9 here, so it is irrelevant in practice
- **Space:** O(d)
- **Verdict:** Shortest loop version. Fine for tiny digit counts, but prefer the list approach as a habit.

### 4. Generalized Base Conversion

```python
class Solution:
    def convertToBase7(self, num: int) -> str:
        return self.to_base(num, 7)

    def to_base(self, num: int, base: int) -> str:
        digits = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ"
        if num == 0:
            return "0"
        neg = num < 0
        num = abs(num)
        out = []
        while num:
            num, r = divmod(num, base)          # quotient and remainder in one call
            out.append(digits[r])
        if neg:
            out.append("-")
        return "".join(reversed(out))
```

- **Time:** O(log_base |n|)
- **Space:** O(log_base |n|)
- **Verdict:** Handles any base up to 36 with a digit alphabet. Useful as a talking point when an interviewer asks "what about base 16?"

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| **Divide/mod with list (yours)** | **O(log n)** | **O(log n)** | **Optimal, standard** |
| Recursion | O(log n) | O(log n) | Compact, MSD first |
| String prepend | O(log² n) | O(log n) | Fine for tiny inputs |
| General base | O(log n) | O(log n) | Reusable for any base |

---

## Walkthrough (Your Solution)

`num = 100`

| Iteration | num | num % 7 | remainders | num after `// 7` |
|---|---|---|---|---|
| 1 | 100 | 2 | ['2'] | 14 |
| 2 | 14 | 0 | ['2','0'] | 2 |
| 3 | 2 | 2 | ['2','0','2'] | 0 |

Reverse gives `['2','0','2']`, so the result is `"202"`. Check: 2x49 + 0x7 + 2 = 100.

Negative case, `num = -7`: `abs` gives 7, remainders `['0','1']`, append `'-'` giving `['0','1','-']`, reverse gives `['-','1','0']`, so `"-10"`.

---

## Why It Works

Writing `n = d_k·7^k + ... + d_1·7 + d_0`, the remainder `n % 7` is exactly `d_0`, and `n // 7` strips it off, leaving `d_k·7^(k-1) + ... + d_1`. Repeating peels off one digit per step from the right. Each digit is in `0..6` because it is a remainder mod 7, and the process ends when the quotient reaches 0.

**Why the sign trick works:** appending `'-'` last and then reversing puts it first, which saves a separate prefix step.

---

## Edge Cases and Pitfalls

- **Zero:** must be special-cased, since `while num > 0` never executes and you would return an empty string.
- **Negative numbers:** convert `abs(num)` and add the sign. Running `%` and `//` directly on negatives in Python gives floor semantics (`-7 // 7 = -1`), which does not produce a clean signed digit sequence.
- **Single digit** (`6`): returns `"6"`.
- **Exact power of 7** (`49`): gives `"100"`.
- **Forgetting the reverse:** the digits come out least significant first, so the output would be backwards (`"202"` happens to be a palindrome, so test with `8`, which is `"11"`, or `15`, which is `"21"`).
- **C++ and Java negatives:** `%` keeps the sign of the dividend there (`-7 % 7 = 0` but `-8 % 7 = -1`), so take the absolute value first.
- **Style note:** your code is correct. `remainders` stores strings, which is fine, and you could skip the `original_num` variable with `neg = num < 0`.

---

## Interview Follow-Ups

- **"Convert to any base?"** Replace 7 with `base`, using a digit alphabet for bases above 10 (approach 4).
- **"Convert back from base 7 to decimal?"** Horner's method: `res = res * 7 + digit` over the characters (or `int(s, 7)`).
- **"Negative bases?"** Base -2 (LC 1017) needs the remainder adjusted to stay non-negative.
- **"Built-in way?"** Python has `int(s, base)` for parsing but no direct formatter for base 7, so you write the loop (only 2, 8 and 16 have `bin`, `oct`, `hex`).
- **"Bijective numeration, like Excel columns?"** Excel Sheet Column Title (LC 168), where digits run from 1 and you subtract 1 before each divmod.
- **"Why not use recursion?"** It works fine, with depth at most about 9 here.
- **"Can you do better than O(log n)?"** No, the output itself has that many digits.

---

## Related Problems

- **168. Excel Sheet Column Title:** bijective base 26
- **171. Excel Sheet Column Number:** the reverse direction
- **1017. Convert to Base -2:** negative base
- **405. Convert a Number to Hexadecimal:** base 16 with two's complement for negatives
- **67. Add Binary:** carry arithmetic in base 2
- **415. Add Strings:** carry arithmetic in base 10
- **9. Palindrome Number:** extracting digits with `% 10` and `// 10`
- **7. Reverse Integer:** the same digit loop with overflow care

---
