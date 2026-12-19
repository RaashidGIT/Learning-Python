# 136. Single Number

**Difficulty:** Easy | **Topics:** Array, Bit Manipulation

**Link:** https://leetcode.com/problems/single-number/

You sent the code without a problem number, so I identified it as LC 136 from the `singleNumber` signature. Tell me if you meant a different one.

---

## Problem Description

Given a **non-empty** array of integers `nums`, every element appears **twice** except for one. Find that single one.

You must implement a solution with **linear runtime complexity** and use only **constant extra space**.

**Example 1**
```
Input: nums = [2,2,1]
Output: 1
```

**Example 2**
```
Input: nums = [4,1,2,1,2]
Output: 4
```

**Example 3**
```
Input: nums = [1]
Output: 1
```

**Constraints**
- `1 <= nums.length <= 3 * 10^4`
- `-3 * 10^4 <= nums[i] <= 3 * 10^4`
- Each element appears twice except for one element which appears only once.

---

## Intuition and Key Insight

XOR has three properties that solve this directly:

- `x ^ x = 0` (a number cancels itself)
- `x ^ 0 = x` (zero is the identity)
- XOR is **commutative and associative**, so order does not matter

XOR every number together. Each pair cancels to 0, and only the unpaired number survives. Your solution does exactly this with a running XOR in `res`.

**Pattern to recognize:** "everything pairs up except one" → XOR. It is also the building block for the "two missing/single numbers" variants.

---

## Approaches

### 1. Hash Set (Toggle)

```python
class Solution:
    def singleNumber(self, nums: List[int]) -> int:
        seen = set()
        for n in nums:
            if n in seen:
                seen.remove(n)          # second occurrence: pair found, discard
            else:
                seen.add(n)
        return seen.pop()               # the lone survivor
```

- **Time:** O(n)
- **Space:** O(n)
- **Verdict:** Linear time but breaks the constant-space requirement. A good first idea to mention, then optimize.

### 2. Sorting

```python
class Solution:
    def singleNumber(self, nums: List[int]) -> int:
        nums.sort()
        for i in range(0, len(nums) - 1, 2):
            if nums[i] != nums[i + 1]:
                return nums[i]          # pairing broke here
        return nums[-1]                 # single number was the last element
```

- **Time:** O(n log n)
- **Space:** O(1) extra (ignoring sort internals)
- **Verdict:** Constant space but not linear time, and it mutates the input.

### 3. Math (Set Sum)

```python
class Solution:
    def singleNumber(self, nums: List[int]) -> int:
        return 2 * sum(set(nums)) - sum(nums)
```

- **Time:** O(n)
- **Space:** O(n) for the set
- **Verdict:** Cute: twice the sum of the distinct values minus the full sum leaves the single number. It uses extra space, so it does not meet the constraint.

### 4. XOR Accumulation (Your Solution, Optimal)

```python
class Solution:
    def singleNumber(self, nums: list[int]) -> int:
        res = 0

        for n in nums:
            res = n ^ res               # pairs cancel, the single number remains

        return res
```

- **Time:** O(n)
- **Space:** O(1)
- **Verdict:** Optimal and the expected answer. It can be written as `return reduce(xor, nums)` using `functools.reduce` and `operator.xor`.

---

## Complexity Summary

| Approach | Time | Space | Notes |
|---|---|---|---|
| Hash set | O(n) | O(n) | Breaks the space limit |
| Sorting | O(n log n) | O(1) | Breaks the time limit |
| Set-sum math | O(n) | O(n) | Breaks the space limit |
| **XOR (yours)** | **O(n)** | **O(1)** | **Optimal** |

---

## Walkthrough (Your Solution)

`nums = [4, 1, 2, 1, 2]`

| n | Binary of n | res before | res after (binary) | res after |
|---|---|---|---|---|
| 4 | 100 | 0 | 100 | 4 |
| 1 | 001 | 4 | 101 | 5 |
| 2 | 010 | 5 | 111 | 7 |
| 1 | 001 | 7 | 110 | 6 |
| 2 | 010 | 6 | 100 | 4 |

Result: `4`.

---

## Why It Works

Because XOR is commutative and associative, the total is the same as regrouping the numbers so equal ones sit together:

```
4 ^ 1 ^ 2 ^ 1 ^ 2  =  4 ^ (1 ^ 1) ^ (2 ^ 2)  =  4 ^ 0 ^ 0  =  4
```

At the bit level, each bit position counts how many numbers have that bit set. Paired numbers contribute an even count, which XORs to 0, so only the single number's bits remain.

---

## Edge Cases and Pitfalls

- **Single element** (`[1]`): `0 ^ 1 = 1`.
- **Negative numbers:** XOR works on their two's complement bits, and Python's unbounded integers handle it correctly (`[-1, -1, -2]` gives `-2`).
- **Single number is 0** (`[0, 1, 1]`): result is `0`. Starting `res = 0` is safe because 0 is the identity.
- **Single number at any position:** order is irrelevant.
- **Initializing `res` to something other than 0:** pollutes the answer. Use 0 (the XOR identity), not 1.
- **Using `+` instead of `^`:** gives the sum, not the unpaired value.
- **Input guarantee:** the method relies on every other value appearing **exactly twice**. If duplicates can appear three times, XOR fails (see follow-ups).
- **Style note:** your code is correct. `n ^ res` is the same as `res ^= n`, and `n` is usually reserved for the length, so `num` is a clearer loop name.

---

## Interview Follow-Ups

- **"Every element appears three times except one?"** Single Number II (LC 137): count each bit position modulo 3, or use the two-variable state machine (`ones`, `twos`).
- **"Two numbers appear once, the rest twice?"** Single Number III (LC 260): XOR everything to get `a ^ b`, take any set bit of it to split the array into two groups, and XOR each group.
- **"Find the missing number in 0..n?"** Missing Number (LC 268): XOR the indices and the values together.
- **"Why does this need no extra space?"** One integer accumulator holds the whole state.
- **"Does it work if the pairs are not adjacent?"** Yes, XOR ignores order.
- **"Can you do better than O(n)?"** No, every element must be read.
- **"What if the array is sorted?"** Binary search on pair alignment gives O(log n) (LC 540).

---

## Related Problems

- **137. Single Number II:** triples, bit counting
- **260. Single Number III:** two singles, split by a set bit
- **268. Missing Number:** XOR of indices and values
- **287. Find the Duplicate Number:** cycle detection or binary search
- **540. Single Element in a Sorted Array:** binary search
- **389. Find the Difference:** XOR of two strings
- **191. Number of 1 Bits:** bit counting
- **338. Counting Bits:** DP over bits
- **371. Sum of Two Integers:** XOR and AND for addition

---
