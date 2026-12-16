# 977. Squares of a Sorted Array

**Difficulty:** Easy | **Topics:** Array, Two Pointers, Sorting

**Link:** https://leetcode.com/problems/squares-of-a-sorted-array/

You sent the code without a problem number, so I identified it as LC 977 from the `sortedSquares` signature. Tell me if you meant a different one.

---

## Problem Description

Given an integer array `nums` sorted in **non-decreasing order**, return an array of **the squares of each number**, also sorted in non-decreasing order.

**Example 1**
```
Input: nums = [-4,-1,0,3,10]
Output: [0,1,9,16,100]
Explanation: After squaring, the array becomes [16,1,0,9,100].
After sorting, it becomes [0,1,9,16,100].
```

**Example 2**
```
Input: nums = [-7,-3,2,3,11]
Output: [4,9,9,49,121]
```

**Constraints**
- `1 <= nums.length <= 10^4`
- `-10^4 <= nums[i] <= 10^4`
- `nums` is sorted in **non-decreasing** order.

**Follow-up:** Squaring each element and sorting the new array is very trivial (O(n log n)). Could you find an O(n) solution using a different approach?

---

## Intuition and Key Insight

The input is sorted, but squaring breaks the order because large negatives become large positives. Still, the **largest square is always at one of the two ends** of the array, since the biggest absolute value is either the most negative or the most positive number.

So use two pointers at the ends. Compare `abs(nums[left])` and `abs(nums[right])`, take the larger one's square, and move that pointer inward. Repeating this produces squares in **descending** order.

Your solution collects them in descending order and then calls `result.reverse()` to flip them to ascending. The more common trick is to fill the output array from the back so no reversal is needed (approach 3).

**Pattern to recognize:** "sorted array whose transformation breaks order, but the extremes are at the ends" → two pointers from both ends.

---

## Approaches

### 1. Square and Sort

```python
class Solution:
    def sortedSquares(self, nums: List[int]) -> List[int]:
        return sorted(x * x for x in nums)
```

- **Time:** O(n log n)
- **Space:** O(n) for the output
- **Verdict:** One line and fine in practice, but it ignores the sorted input, so it does not meet the follow-up.

### 2. Two Pointers, Append Then Reverse (Your Solution)

```python
class Solution:
    def sortedSquares(self, nums: list[int]) -> list[int]:
        left = 0
        right = len(nums) - 1
        result = []

        while left <= right:
            if abs(nums[left]) > abs(nums[right]):
                result.append(nums[left] ** 2)      # left end is the larger magnitude
                left += 1
            else:
                result.append(nums[right] ** 2)     # right end is the larger (or tied)
                right -= 1

        result.reverse()                            # collected largest first, so flip
        return result
```

- **Time:** O(n), one pass plus an O(n) reverse
- **Space:** O(n) for the output, O(1) extra
- **Verdict:** Optimal and correct. Your comment saying O(1) space is right if the output array is not counted.

### 3. Two Pointers, Fill From the Back (No Reverse)

```python
class Solution:
    def sortedSquares(self, nums: List[int]) -> List[int]:
        n = len(nums)
        res = [0] * n
        left, right = 0, n - 1

        for pos in range(n - 1, -1, -1):            # fill from the last slot down
            if abs(nums[left]) > abs(nums[right]):
                res[pos] = nums[left] ** 2
                left += 1
            else:
                res[pos] = nums[right] ** 2
                right -= 1
        return res
```

- **Time:** O(n)
- **Space:** O(n) for the output, O(1) extra
- **Verdict:** Same complexity with no reversal step. This is the version most editorials show.

### 4. Find the Split Point, Then Merge

```python
class Solution:
    def sortedSquares(self, nums: List[int]) -> List[int]:
        n = len(nums)
        r = 0
        while r < n and nums[r] < 0:                # first non-negative index
            r += 1
        l = r - 1                                   # last negative index

        res = []
        while l >= 0 and r < n:
            if nums[l] * nums[l] < nums[r] * nums[r]:
                res.append(nums[l] * nums[l])
                l -= 1
            else:
                res.append(nums[r] * nums[r])
                r += 1
        while l >= 0:
            res.append(nums[l] * nums[l])
            l -= 1
        while r < n:
            res.append(nums[r] * nums[r])
            r += 1
        return res
```

- **Time:** O(n)
- **Space:** O(n) for the output
- **Verdict:** Views the array as two sorted runs (negatives squared descending, non-negatives squared ascending) and merges them, as in merge sort. More code, but it shows the structure clearly.

---

## Complexity Summary

| Approach | Time | Space (extra) | Notes |
|---|---|---|---|
| Square and sort | O(n log n) | O(n) | Misses the follow-up |
| **Two pointers + reverse (yours)** | **O(n)** | **O(1)** | **Optimal** |
| **Two pointers, fill from back** | **O(n)** | **O(1)** | **Optimal, no reverse** |
| Split point + merge | O(n) | O(1) | Merge view |

*The output array of size n is not counted as extra space.*

---

## Walkthrough (Your Solution)

`nums = [-4, -1, 0, 3, 10]`

| left | right | abs(left) vs abs(right) | Taken | result |
|---|---|---|---|---|
| 0 | 4 | 4 > 10? No | 10² = 100, `right = 3` | [100] |
| 0 | 3 | 4 > 3? Yes | (-4)² = 16, `left = 1` | [100, 16] |
| 1 | 3 | 1 > 3? No | 3² = 9, `right = 2` | [100, 16, 9] |
| 1 | 2 | 1 > 0? Yes | (-1)² = 1, `left = 2` | [100, 16, 9, 1] |
| 2 | 2 | 0 > 0? No | 0² = 0, `right = 1` | [100, 16, 9, 1, 0] |

Loop ends (`left > right`). After `reverse()`: `[0, 1, 9, 16, 100]`.

---

## Why It Works

The array is sorted, so the element with the largest absolute value must be at index `left` or `right`. Whichever it is, its square is the largest remaining square. Taking it and shrinking the window leaves a smaller subproblem with the same property, so the squares come out in strictly non-increasing order. Reversing (or filling from the back) gives the required ascending order.

**Why `left <= right`:** when the pointers meet, one element is still unprocessed, so the loop must run once more for it.

**Ties:** when the absolute values are equal, either end gives the same square, so taking the right one is fine.

---

## Edge Cases and Pitfalls

- **All non-negative** (`[0, 2, 3]`): the right pointer is always taken, giving `[9, 4, 0]` before the reverse.
- **All negative** (`[-5, -3, -1]`): the left pointer is always taken.
- **Single element** (`[-2]`): one iteration, result `[4]`.
- **Duplicates and zeros:** handled naturally by the tie case.
- **Using `<` instead of `<=` in the loop:** drops the last element.
- **Comparing values instead of absolute values:** `nums[left] > nums[right]` is wrong, since `-4 > 3` is false even though 4 is larger in magnitude.
- **Forgetting the reverse:** the output would be in descending order.
- **Style note:** your code is correct. `list[int]` needs Python 3.9+ (LeetCode's template uses `List[int]`), and comparing `abs` values is fine; you could also compare `nums[left] ** 2` with `nums[right] ** 2` directly to avoid computing the squares twice.

---

## Interview Follow-Ups

- **"Can you avoid the reverse?"** Fill the output from the back (approach 3).
- **"What if the input is not sorted?"** Square and sort in O(n log n), or counting sort if the value range is small.
- **"What if the array is sorted by absolute value already?"** Then just square each element in order.
- **"Can you do it in place?"** Not easily, since the output order differs from the input order.
- **"Sorted cubes instead?"** Cubing preserves order, so just cube each element.
- **"Sorted by another function such as `|x - c|`?"** Same two-pointer idea, or a split point at `c` and a merge.
- **"Can you do better than O(n)?"** No, every element must be read.

---

## Related Problems

- **88. Merge Sorted Array:** filling from the back
- **167. Two Sum II (Input Array Is Sorted):** two pointers from the ends
- **360. Sort Transformed Array:** the same idea for a quadratic function
- **15. 3Sum:** sort plus two pointers
- **11. Container With Most Water:** two pointers from the ends
- **283. Move Zeroes:** two pointers on an array
- **26. Remove Duplicates from Sorted Array:** read and write pointers
- **975. Odd Even Jump:** not related to the pattern, but a common mistaken match from the title; skip

---
