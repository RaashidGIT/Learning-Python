# 67. Add Binary

**Difficulty:** Easy | **Topics:** Math, String, Bit Manipulation, Simulation

**Link:** https://leetcode.com/problems/add-binary/

You sent the code without a problem number, so I identified it as LC 67 from the `addBinary` signature. Tell me if you meant a different one.

---

## Problem Description

Given two binary strings `a` and `b`, return their **sum as a binary string**.

**Example 1**
```
Input: a = "11", b = "1"
Output: "100"
```

**Example 2**
```
Input: a = "1010", b = "1011"
Output: "10101"
```

**Constraints**
- `1 <= a.length, b.length <= 10^4`
- `a` and `b` consist only of `'0'` or `'1'` characters.
- Each string does not contain leading zeros except for the zero itself.

---

## Intuition and Key Insight

Two ways to see it:

- **Grade-school addition:** add digit by digit from the right, carrying 1 whenever a column sums to 2 or more. This works on the strings directly, so it never depends on the numbers fitting in a machine word.
- **Bit manipulation:** addition splits into two parts. `a ^ b` is the sum **without** carries, and `(a & b) << 1` is the carries, shifted into the next column. Add those two together by repeating the same split until no carry remains.

Your first (commented-out) solution is the digit-by-digit simulation, and your second is the XOR/AND carry loop.

**Pattern to recognize:** "add numbers represented as strings or lists" → simulate with a carry (also Add Two Numbers, Plus One, Multiply Strings). "Add without `+`" → XOR for the sum and AND-shift for the carry.

---

## Approaches

### 1. Built-in Conversion

```python
class Solution:
    def addBinary(self, a: str, b: str) -> str:
        return bin(int(a, 2) + int(b, 2))[2:]
```

- **Time:** O(A + B) conversions, with big-integer addition
- **Space:** O(A + B)
- **Verdict:** One line. Fine in Python because integers are unbounded, but interviewers usually ban it since it skips the actual algorithm, and it does not translate to languages with fixed-width integers.

### 2. Digit-by-Digit Simulation (Your Commented Solution)

```python
class Solution:
    def addBinary(self, a: str, b: str) -> str:
        res = ""
        carry = 0

        a, b = a[::-1], b[::-1]                         # work from the least significant digit
        for i in range(max(len(a), len(b))):
            digitA = ord(a[i]) - ord("0") if i < len(a) else 0
            digitB = ord(b[i]) - ord("0") if i < len(b) else 0

            total = digitA + digitB + carry
            char = str(total % 2)                       # current output bit
            res = char + res                            # prepend
            carry = total // 2                          # carry into the next column

        if carry:
            res = "1" + res
        return res
```

- **Time:** O(n²) as written, where n = max(len(a), len(b)). `res = char + res` copies the whole string on every iteration.
- **Space:** O(n)
- **Verdict:** Correct, and the expected interview answer, but the prepend makes it quadratic. Fix it with approach 3.

### 3. Digit-by-Digit, Two Pointers, Append Then Reverse (Optimal)

```python
class Solution:
    def addBinary(self, a: str, b: str) -> str:
        i, j = len(a) - 1, len(b) - 1
        carry = 0
        out = []

        while i >= 0 or j >= 0 or carry:
            total = carry
            if i >= 0:
                total += ord(a[i]) - ord("0")
                i -= 1
            if j >= 0:
                total += ord(b[j]) - ord("0")
                j -= 1
            out.append(str(total % 2))
            carry = total // 2

        return "".join(reversed(out))
```

- **Time:** O(n), where n = max(len(a), len(b))
- **Space:** O(n) for the output
- **Verdict:** Optimal. It needs no string reversal up front, folds the final carry into the loop condition, and appends to a list (amortized O(1)) instead of prepending to a string.

### 4. XOR and Carry Loop (Your Second Solution)

```python
class Solution:
    def addBinary(self, a: str, b: str) -> str:
        a, b = int(a, 2), int(b, 2)

        while b:
            without_carry = a ^ b                       # sum ignoring carries
            carry = (a & b) << 1                        # carries, moved one column left
            a, b = without_carry, carry

        return bin(a)[2:]
```

- **Time:** O(n) iterations in the worst case (each iteration moves the carry at least one bit left), and each iteration costs O(n) on big integers, so O(n²) in the worst case on huge inputs. Your comment of O(A + B) is the optimistic view that treats the integer operations as O(1), which is true for fixed-width integers but not for Python's big integers.
- **Space:** O(n) in Python, since the integers themselves take O(n) bits. O(1) only if they fit in a machine word, so your `Space: O(1)` note is correct for the fixed-width view but not strictly for Python.
- **Verdict:** A neat bit trick and a good answer when the interviewer asks to add without `+`. The `int(a, 2)` conversion still limits it to what a big integer can hold, and in C++ or Java with 10^4-digit inputs it overflows, so there you must use the digit simulation.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| `bin(int + int)` | O(n) | O(n) | Shortcut, usually disallowed |
| Simulation with prepend (yours) | O(n²) | O(n) | Correct, but quadratic string building |
| **Two pointers + list (optimal)** | **O(n)** | **O(n)** | **Expected answer** |
| XOR / AND carry loop (yours) | O(n) to O(n²) | O(n) | Python-only for long inputs |

---

## Walkthrough (XOR / AND Loop)

`a = "11"` (3), `b = "1"` (1)

| Iteration | a (binary) | b (binary) | `a ^ b` | `(a & b) << 1` |
|---|---|---|---|---|
| 1 | 11 | 01 | 10 | 10 |
| 2 | 10 | 10 | 00 | 100 |
| 3 | 00 | 100 | 100 | 000 |
| end | 100 | 0 | | |

`b` is now 0, so return `bin(4)[2:] = "100"`.

---

## Walkthrough (Simulation)

`a = "1010"`, `b = "1011"`, processed from the right:

| Column | digitA | digitB | carry in | total | bit | carry out |
|---|---|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 1 | 0 | 2 | 0 | 1 |
| 2 | 0 | 0 | 1 | 1 | 1 | 0 |
| 3 | 1 | 1 | 0 | 2 | 0 | 1 |
| end | | | 1 | | 1 | |

Bits from least to most significant: `1, 0, 1, 0, 1`, so the result reads `10101`.

---

## Why It Works

**Simulation:** each column's total is at most 1 + 1 + 1 = 3, giving output bit `total % 2` and carry `total // 2`. The carry out of the last column becomes the leading `1`.

**XOR / AND:** for a single bit position, `a ^ b` is 1 when exactly one input is 1 (sum bit with no carry), and `a & b` is 1 when both are 1 (which produces a carry into the next position, hence the left shift). Adding `without_carry + carry` is the same problem again, but the carry bits move at least one position left each round, so after at most n rounds the carry is 0 and the answer is in `a`.

---

## Edge Cases and Pitfalls

- **Different lengths** (`"1"`, `"111"`): treat the missing digits of the shorter string as 0.
- **Final carry** (`"1"`, `"1"` giving `"10"`): the answer is one digit longer than the inputs. The simulation must handle the leftover carry.
- **Zero inputs** (`"0"`, `"0"`): the answer is `"0"`. The simulation produces `"0"`, and the XOR version returns `bin(0)[2:] = "0"`.
- **`bin()` prefix:** `bin(5)` is `"0b101"`, so slice off the first two characters.
- **Prepending to a string in a loop:** creates a new string each time, so it is O(n²). Use a list and reverse once.
- **Reading the digits in the wrong direction:** the strings are written most significant digit first, so the loop must start from the end (or reverse them first).
- **Fixed-width overflow in other languages:** converting 10^4-digit strings to `int` or `long` fails in C++ and Java, so use the digit simulation there (or `BigInteger` in Java).
- **Style note:** your code is correct. The two solutions share one method, so comment one out or split them before submitting, as you did. `list[int]`-style hints are not involved here.

---

## Interview Follow-Ups

- **"Add without using `+`?"** The XOR / AND carry loop.
- **"Why is simulation preferred over `int(a, 2)`?"** It works for arbitrary lengths and in fixed-width languages.
- **"Add more than two binary strings?"** Keep a running result and add one at a time, or use a column count with a carry that can exceed 1.
- **"Add numbers in another base?"** Replace 2 with the base in `% base` and `// base` (the same loop as Add Strings, LC 415).
- **"Linked-list digits?"** Add Two Numbers (LC 2).
- **"Subtract or multiply binary strings?"** Subtraction uses borrows. Multiplication uses shift-and-add (or the Multiply Strings approach, LC 43).
- **"Can you do better than O(n)?"** No, every digit has to be read.

---

## Related Problems

- **2. Add Two Numbers:** the same carry logic on linked lists
- **415. Add Strings:** decimal version
- **66. Plus One:** carry across an array of digits
- **43. Multiply Strings:** schoolbook multiplication
- **371. Sum of Two Integers:** the XOR / AND trick for the `+` operator
- **989. Add to Array-Form of Integer:** carry with mixed representations
- **445. Add Two Numbers II:** linked lists, most significant digit first
- **29. Divide Two Integers:** bit manipulation arithmetic
- **136. Single Number:** another XOR problem

---
