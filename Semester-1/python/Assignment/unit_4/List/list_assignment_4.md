# Python List Practice: 20 Beginner-Friendly LeetCode Problems

**Goal:** Build strong list/array concepts through small problems.

These exercises are based on Easy-level LeetCode problems. In Python,
LeetCode often uses the word **array** where Python learners commonly
say **list**. This document focuses on understanding the question,
input, output, and basic logic---not on LeetCode submission format or
optimisation.

## How to use this document

1.  Read the problem statement carefully.
2.  Understand what each input value represents.
3.  Study the examples and explain why each output is correct.
4.  First try a normal `for` loop. Use nested loops when needed.
5.  Test your logic with the given examples and one extra example.

**Note:** Inputs are shown as Python variables for easy understanding.
You do not need to write `input()` code or a LeetCode `class Solution`
yet. Focus on the logic.

------------------------------------------------------------------------

# Level 1: Basic List Understanding

## Q1. Richest Customer Wealth

**Concepts:** Nested lists, indexing, `sum()`, nested loops

### Problem statement

A bank has several customers. You are given a nested list called
`accounts`.

-   Each inner list represents one customer.
-   Each number inside an inner list represents the money in one of that
    customer's bank accounts.

Find the **maximum total money** owned by any one customer.

### Example 1

**Input:**

``` python
accounts = [[1, 2, 3], [3, 2, 1]]
```

**Output:**

``` text
6
```

**Explanation:** Customer 1 has `1 + 2 + 3 = 6`. Customer 2 has
`3 + 2 + 1 = 6`. The maximum wealth is `6`.

### Example 2

**Input:**

``` python
accounts = [[1, 5], [7, 3], [3, 5]]
```

**Output:**

``` text
10
```

**Explanation:** The customer totals are `6`, `10`, and `8`. The maximum
is `10`.

### Example 3

**Input:**

``` python
accounts = [[2, 8, 1], [4, 3, 5], [9, 1, 1]]
```

**Output:**

``` text
12
```

**Explanation:** The customer totals are `11`, `12`, and `11`. The
maximum is `12`.

------------------------------------------------------------------------

## Q2. Number of Good Pairs

**Concepts:** List iteration, nested loops, comparison, counting

### Problem statement

You are given a list of integers called `nums`.

A pair of indexes `(i, j)` is a **good pair** when:

-   `nums[i] == nums[j]`
-   `i < j`

Count the total number of good pairs. Each pair is counted once.

### Example 1

**Input:**

``` python
nums = [1, 2, 3, 1, 1, 3]
```

**Output:**

``` text
4
```

**Explanation:** The good index pairs are `(0, 3)`, `(0, 4)`, `(3, 4)`,
and `(2, 5)`. Total = `4`.

### Example 2

**Input:**

``` python
nums = [1, 1, 1, 1]
```

**Output:**

``` text
6
```

**Explanation:** Every pair of different indexes contains the same
value. There are six good pairs.

### Example 3

**Input:**

``` python
nums = [1, 2, 3, 4]
```

**Output:**

``` text
0
```

**Explanation:** No value is repeated, so there are no good pairs.

------------------------------------------------------------------------

## Q3. Contains Duplicate

**Concepts:** Iteration, comparison, membership (`in`), duplicate values

### Problem statement

You are given a list of integers called `nums`.

Check whether at least one value appears more than once.

-   Return `True` if any value is repeated.
-   Return `False` if every value appears only once.

### Example 1

**Input:**

``` python
nums = [1, 2, 3, 1]
```

**Output:**

``` text
True
```

**Explanation:** The value `1` appears more than once.

### Example 2

**Input:**

``` python
nums = [1, 2, 3, 4]
```

**Output:**

``` text
False
```

**Explanation:** Every value is unique.

### Example 3

**Input:**

``` python
nums = [5, 5, 5, 5]
```

**Output:**

``` text
True
```

**Explanation:** The value `5` is repeated.

------------------------------------------------------------------------

## Q4. Maximum Number of Words Found in Sentences

**Concepts:** List of strings, `split()`, `len()`, maximum value

### Problem statement

You are given a list of sentences called `sentences`.

Find the sentence that contains the greatest number of words and return
that word count. Words are separated by spaces.

### Example 1

**Input:**

``` python
sentences = [
    "alice and bob love leetcode",
    "i think so too",
    "this is great thanks very much"
]
```

**Output:**

``` text
6
```

**Explanation:** The sentences contain 5, 4, and 6 words. The maximum
word count is `6`.

### Example 2

**Input:**

``` python
sentences = ["please wait", "continue to fight", "continue to win"]
```

**Output:**

``` text
3
```

**Explanation:** The second and third sentences both contain 3 words.

### Example 3

**Input:**

``` python
sentences = ["Python is easy", "I am learning Python list", "Practice every day"]
```

**Output:**

``` text
5
```

**Explanation:** The second sentence contains 5 words.

------------------------------------------------------------------------

## Q5. Maximum Subarray

**Concepts:** Iteration, running sum, comparing totals

**Difficulty note:** This is more challenging than the previous
questions. First understand what a continuous part of a list means.

### Problem statement

You are given a list of integers called `nums`.

Find the **continuous, non-empty part** of the list that has the largest
sum. Return that sum.

A continuous part means you must choose elements next to each other. You
cannot skip an element in the middle.

### Example 1

**Input:**

``` python
nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
```

**Output:**

``` text
6
```

**Explanation:** The continuous part `[4, -1, 2, 1]` has sum
`4 + (-1) + 2 + 1 = 6`.

### Example 2

**Input:**

``` python
nums = [1]
```

**Output:**

``` text
1
```

**Explanation:** There is only one element, so the maximum sum is `1`.

### Example 3

**Input:**

``` python
nums = [5, 4, -1, 7, 8]
```

**Output:**

``` text
23
```

**Explanation:** The complete list has a sum of `23`, which is the
maximum.

------------------------------------------------------------------------

# Level 2: Indexing and Basic List Operations

## Q6. Build Array from Permutation

**Concepts:** Indexing, list creation, `append()`

### Problem statement

You are given a list of integers called `nums`.

Create a new list named `ans` using this rule:

`ans[i] = nums[nums[i]]`

In simple words: 1. Take the value at index `i`. 2. Use that value as
another index in `nums`. 3. Store the value found at that second index
in the new list.

### Example 1

**Input:**

``` python
nums = [0, 2, 1, 5, 3, 4]
```

**Output:**

``` python
[0, 1, 2, 4, 5, 3]
```

**Explanation:** At index `0`, read `nums[0]`, which is `0`, and then
read `nums[0]` again. At index `1`, read `nums[1] = 2`, then read
`nums[2] = 1`. Continue the same process for all indexes.

### Example 2

**Input:**

``` python
nums = [5, 0, 1, 2, 3, 4]
```

**Output:**

``` python
[4, 5, 0, 1, 2, 3]
```

**Explanation:** For every index, use the value stored there as the next
index.

------------------------------------------------------------------------

## Q7. Concatenation of Array

**Concepts:** List concatenation (`+`), repetition (`*`), creating a new
list

### Problem statement

You are given a list of integers called `nums`.

Create a new list by joining the original list with itself.

For example, if the original list is `[1, 2, 3]`, the new list should be
`[1, 2, 3, 1, 2, 3]`.

### Example 1

**Input:**

``` python
nums = [1, 2, 1]
```

**Output:**

``` python
[1, 2, 1, 1, 2, 1]
```

### Example 2

**Input:**

``` python
nums = [1, 3, 2, 1]
```

**Output:**

``` python
[1, 3, 2, 1, 1, 3, 2, 1]
```

### Example 3

**Input:**

``` python
nums = [5]
```

**Output:**

``` python
[5, 5]
```

------------------------------------------------------------------------

## Q8. Running Sum of 1D Array

**Concepts:** Iteration, cumulative sum, `append()`

### Problem statement

You are given a list of integers called `nums`.

Create a new list in which each position contains the sum of all values
from the beginning of the original list up to that position.

-   First result = first value.
-   Second result = first value + second value.
-   Third result = first value + second value + third value.

### Example 1

**Input:**

``` python
nums = [1, 2, 3, 4]
```

**Output:**

``` python
[1, 3, 6, 10]
```

**Explanation:** The running totals are `1`, `1 + 2 = 3`,
`1 + 2 + 3 = 6`, and `1 + 2 + 3 + 4 = 10`.

### Example 2

**Input:**

``` python
nums = [1, 1, 1, 1, 1]
```

**Output:**

``` python
[1, 2, 3, 4, 5]
```

### Example 3

**Input:**

``` python
nums = [3, 1, 2, 10, 1]
```

**Output:**

``` python
[3, 4, 6, 16, 17]
```

------------------------------------------------------------------------

## Q9. Move Zeroes

**Concepts:** Iteration, comparison, updating list elements, preserving
order

### Problem statement

You are given a list of integers called `nums`.

Move all zero values to the end of the list.

Rules: - Keep all non-zero values in their original relative order. - Do
not change the total number of elements. - All zero values must appear
at the end.

### Example 1

**Input:**

``` python
nums = [0, 1, 0, 3, 12]
```

**Output:**

``` python
[1, 3, 12, 0, 0]
```

**Explanation:** The non-zero values remain in the order `1, 3, 12`.
Both zeros move to the end.

### Example 2

**Input:**

``` python
nums = [0]
```

**Output:**

``` python
[0]
```

### Example 3

**Input:**

``` python
nums = [1, 2, 3]
```

**Output:**

``` python
[1, 2, 3]
```

**Explanation:** There are no zeros, so the list remains unchanged.

------------------------------------------------------------------------

## Q10. Remove Element

**Concepts:** Iteration, comparison, filtering, list creation

### Problem statement

You are given a list of integers called `nums` and another integer
called `val`.

Remove every occurrence of `val` from the list.

For this beginner exercise, create and return a **new list** containing
only the values that are not equal to `val`.

**LeetCode note:** The original LeetCode problem asks you to modify the
given list in place and return the number of remaining elements. We are
using a new-list version first to focus on the filtering concept.

### Example 1

**Input:**

``` python
nums = [3, 2, 2, 3]
val = 3
```

**Output:**

``` python
[2, 2]
```

### Example 2

**Input:**

``` python
nums = [0, 1, 2, 2, 3, 0, 4, 2]
val = 2
```

**Output:**

``` python
[0, 1, 3, 0, 4]
```

### Example 3

**Input:**

``` python
nums = [1, 2, 3]
val = 5
```

**Output:**

``` python
[1, 2, 3]
```

**Explanation:** The value `5` does not exist, so every element remains
in the result.

------------------------------------------------------------------------

# Level 3: More List Logic and Comparison

## Q11. Shuffle the Array

**Concepts:** Indexing, splitting positions, creating a new list

### Problem statement

You are given a list named `nums` containing `2 * n` elements.

The first `n` elements belong to one group, and the next `n` elements
belong to another group.

Create a new list by taking one element from the first group, then one
from the second group, repeatedly.

Required order: `[x1, y1, x2, y2, ..., xn, yn]`.

### Example 1

**Input:**

``` python
nums = [2, 5, 1, 3, 4, 7]
n = 3
```

**Output:**

``` python
[2, 3, 5, 4, 1, 7]
```

**Explanation:** The first group is `[2, 5, 1]` and the second group is
`[3, 4, 7]`. Pick one value from each group alternately.

### Example 2

**Input:**

``` python
nums = [1, 2, 3, 4, 4, 3, 2, 1]
n = 4
```

**Output:**

``` python
[1, 4, 2, 3, 3, 2, 4, 1]
```

### Example 3

**Input:**

``` python
nums = [1, 1, 2, 2]
n = 2
```

**Output:**

``` python
[1, 2, 1, 2]
```

------------------------------------------------------------------------

## Q12. Kids With the Greatest Number of Candies

**Concepts:** `max()`, comparison, Boolean values, creating a new list

### Problem statement

Each child has some candies. You are given a list called `candies` and
an integer called `extraCandies`.

You can give all the extra candies to one child at a time.

For every child, check whether that child would have the greatest number
of candies after receiving all the extra candies.

Create a new list containing `True` or `False` for each child.

-   `True` means the child can have the greatest number of candies.
-   `False` means the child cannot reach the current maximum.
-   A child can tie with another child and still count as having the
    greatest number.

### Example 1

**Input:**

``` python
candies = [2, 3, 5, 1, 3]
extraCandies = 3
```

**Output:**

``` python
[True, True, True, False, True]
```

**Explanation:** The current maximum is `5`. After adding 3 candies, the
totals become `5`, `6`, `8`, `4`, and `6`. Only the fourth child cannot
reach the maximum.

### Example 2

**Input:**

``` python
candies = [4, 2, 1, 1, 2]
extraCandies = 1
```

**Output:**

``` python
[True, False, False, False, False]
```

### Example 3

**Input:**

``` python
candies = [12, 1, 12]
extraCandies = 10
```

**Output:**

``` python
[True, False, True]
```

------------------------------------------------------------------------

## Q13. How Many Numbers Are Smaller Than the Current Number?

**Concepts:** Nested loops, comparison, counting

### Problem statement

You are given a list of integers called `nums`.

For every element, count how many elements in the list are strictly
smaller than it.

Create a new list containing these counts in the same order as the
original list.

**Strictly smaller** means equal values must not be counted.

### Example 1

**Input:**

``` python
nums = [8, 1, 2, 2, 3]
```

**Output:**

``` python
[4, 0, 1, 1, 3]
```

**Explanation:** - For `8`, four values are smaller: `1, 2, 2, 3`. - For
`1`, no value is smaller. - For each `2`, only `1` is smaller. - For
`3`, three values are smaller: `1, 2, 2`.

### Example 2

**Input:**

``` python
nums = [6, 5, 4, 8]
```

**Output:**

``` python
[2, 1, 0, 3]
```

### Example 3

**Input:**

``` python
nums = [7, 7, 7, 7]
```

**Output:**

``` python
[0, 0, 0, 0]
```

**Explanation:** No value is strictly smaller than another value.

------------------------------------------------------------------------

## Q14. Find Numbers with Even Number of Digits

**Concepts:** List iteration, digit counting, conditions, `len()`

### Problem statement

You are given a list of positive integers called `nums`.

Count how many numbers contain an even number of digits.

For example: - `12` has 2 digits → even. - `345` has 3 digits → odd. -
`1234` has 4 digits → even.

Return the total count of numbers that have an even number of digits.

### Example 1

**Input:**

``` python
nums = [12, 345, 2, 6, 7896]
```

**Output:**

``` text
2
```

**Explanation:** `12` has 2 digits and `7896` has 4 digits. There are
two numbers with an even number of digits.

### Example 2

**Input:**

``` python
nums = [555, 901, 482, 1771]
```

**Output:**

``` text
1
```

**Explanation:** Only `1771` has an even number of digits.

### Example 3

**Input:**

``` python
nums = [10, 100, 1000, 10000]
```

**Output:**

``` text
2
```

**Explanation:** `10` has 2 digits and `1000` has 4 digits.

------------------------------------------------------------------------

## Q15. Plus One

**Concepts:** List indexing, digit operations, carry, updating elements

### Problem statement

You are given a list of digits representing a non-negative integer. Each
list element contains one digit, arranged from left to right.

Add `1` to the number and return the resulting digits as a list.

For this exercise, do not convert the entire list into an integer. Think
about how addition works from the last digit, including carry.

### Example 1

**Input:**

``` python
digits = [1, 2, 3]
```

**Output:**

``` python
[1, 2, 4]
```

**Explanation:** The number is `123`. After adding 1, it becomes `124`.

### Example 2

**Input:**

``` python
digits = [4, 3, 2, 1]
```

**Output:**

``` python
[4, 3, 2, 2]
```

**Explanation:** `4321 + 1 = 4322`.

### Example 3

**Input:**

``` python
digits = [9, 9, 9]
```

**Output:**

``` python
[1, 0, 0, 0]
```

**Explanation:** `999 + 1 = 1000`. A new digit is needed at the
beginning.

------------------------------------------------------------------------

# Level 4: Slightly More Challenging

## Q16. Remove Duplicates from Sorted Array

**Concepts:** Sorted lists, comparing neighbouring values, indexing,
removing duplicates

### Problem statement

You are given a list of integers sorted in non-decreasing order.

Remove duplicate values so that each value appears only once.

For this beginner exercise, create a **new list** containing the unique
values in their original sorted order.

**LeetCode note:** The original problem asks you to modify the given
list in place and return the number of unique values. We are using a
new-list version first to make the concept easier.

### Example 1

**Input:**

``` python
nums = [1, 1, 2]
```

**Output:**

``` python
[1, 2]
```

### Example 2

**Input:**

``` python
nums = [0, 0, 1, 1, 1, 2, 2, 3, 3, 4]
```

**Output:**

``` python
[0, 1, 2, 3, 4]
```

### Example 3

**Input:**

``` python
nums = [1, 2, 3, 4]
```

**Output:**

``` python
[1, 2, 3, 4]
```

**Explanation:** There are no duplicate values, so the result is
unchanged.

------------------------------------------------------------------------

## Q17. Merge Sorted Array

**Concepts:** Combining lists, indexing, sorting, list modification

### Problem statement

You are given two lists, `nums1` and `nums2`, which are already sorted
in non-decreasing order.

You are also given: - `m`: number of valid elements in `nums1`. - `n`:
number of elements in `nums2`.

In the original LeetCode problem, `nums1` has enough extra spaces at the
end to hold all elements from `nums2`. These extra spaces contain zeros
and are not part of the valid data.

For this beginner exercise, create a new list by combining the valid
elements from both lists and keeping the result sorted.

### Example 1

**Input:**

``` python
nums1 = [1, 2, 3, 0, 0, 0]
m = 3
nums2 = [2, 5, 6]
n = 3
```

**Output:**

``` python
[1, 2, 2, 3, 5, 6]
```

**Explanation:** The valid values in `nums1` are `[1, 2, 3]`. Combine
them with `[2, 5, 6]` and keep the result sorted.

### Example 2

**Input:**

``` python
nums1 = [1]
m = 1
nums2 = []
n = 0
```

**Output:**

``` python
[1]
```

### Example 3

**Input:**

``` python
nums1 = [0]
m = 0
nums2 = [1]
n = 1
```

**Output:**

``` python
[1]
```

------------------------------------------------------------------------

## Q18. Array Partition

**Concepts:** Sorting, pairs, `min()`, sum

### Problem statement

You are given a list containing `2n` integers.

Divide the numbers into pairs. Every number must be used exactly once.

For every pair, take the smaller value. Add all these smaller values
together.

Your task is to make the total as large as possible.

### Example 1

**Input:**

``` python
nums = [1, 4, 3, 2]
```

**Output:**

``` text
4
```

**Explanation:** One best pairing is `(1, 2)` and `(3, 4)`. The smaller
values are `1` and `3`. Their sum is `4`.

### Example 2

**Input:**

``` python
nums = [6, 2, 6, 5, 1, 2]
```

**Output:**

``` text
9
```

**Explanation:** After sorting: `[1, 2, 2, 5, 6, 6]`. Pair adjacent
values: `(1, 2)`, `(2, 5)`, `(6, 6)`. Add the smaller values:
`1 + 2 + 6 = 9`.

### Example 3

**Input:**

``` python
nums = [1, 1]
```

**Output:**

``` text
1
```

------------------------------------------------------------------------

## Q19. Two Sum

**Concepts:** List indexing, nested loops, comparison, finding pairs

### Problem statement

You are given a list of integers called `nums` and an integer called
`target`.

Find two different positions in the list whose values add up to the
target. Return the **indexes** of those two values.

Rules: - You cannot use the same position twice. - There is exactly one
valid answer. - You may return the two indexes in any order.

### Example 1

**Input:**

``` python
nums = [2, 7, 11, 15]
target = 9
```

**Output:**

``` python
[0, 1]
```

**Explanation:** `nums[0] + nums[1] = 2 + 7 = 9`.

### Example 2

**Input:**

``` python
nums = [3, 2, 4]
target = 6
```

**Output:**

``` python
[1, 2]
```

**Explanation:** `nums[1] + nums[2] = 2 + 4 = 6`.

### Example 3

**Input:**

``` python
nums = [3, 3]
target = 6
```

**Output:**

``` python
[0, 1]
```

**Explanation:** The values at indexes `0` and `1` add up to `6`. The
values are equal, but the indexes are different.

------------------------------------------------------------------------

## Q20. Find Pivot Index

**Concepts:** List indexing, left sum, right sum, running total

### Problem statement

You are given a list of integers called `nums`.

Find the **pivot index**.

An index is a pivot index when: - The sum of all elements strictly to
its left is equal to the sum of all elements strictly to its right. -
The value at the pivot index is not included in either sum.

If more than one pivot index exists, return the leftmost one. If no
pivot index exists, return `-1`.

### Example 1

**Input:**

``` python
nums = [1, 7, 3, 6, 5, 6]
```

**Output:**

``` text
3
```

**Explanation:** At index `3`, the value is `6`. The left sum is
`1 + 7 + 3 = 11`. The right sum is `5 + 6 = 11`. Both sums are equal, so
the pivot index is `3`.

### Example 2

**Input:**

``` python
nums = [1, 2, 3]
```

**Output:**

``` text
-1
```

**Explanation:** No index has equal left and right sums.

### Example 3

**Input:**

``` python
nums = [2, 1, -1]
```

**Output:**

``` text
0
```

**Explanation:** At index `0`, the left sum is `0` because there are no
elements on the left. The right sum is `1 + (-1) = 0`. Therefore, index
`0` is the pivot index.

------------------------------------------------------------------------

# Suggested Classroom Practice Plan

Use this order to help students build confidence gradually.

  Practice session   Problems        Main focus
  ------------------ --------------- ---------------------------------------
  Session 1          Q1, Q3, Q4      Nested lists, duplicates, strings
  Session 2          Q2, Q6, Q7      Nested loops, indexing, concatenation
  Session 3          Q8, Q9, Q10     Running total, updating and filtering
  Session 4          Q11, Q12, Q13   Index positions, conditions, counting
  Session 5          Q14, Q15        Digit counting, carry, index updates
  Session 6          Q16, Q17, Q18   Duplicates, merging, sorting
  Session 7          Q19, Q20        Pair finding, left and right sums

## Student Checklist

Before submitting a solution, check the following:

-   [ ] Did I understand what each input value represents?
-   [ ] Did I identify exactly what the output should contain?
-   [ ] Did I check the examples manually?
-   [ ] Did I handle repeated values where needed?
-   [ ] Did I consider an empty list if the problem allows it?
-   [ ] Did I check the first and last indexes?
-   [ ] Did I test my code with more than one example?

## Teacher's Note

For concept building, do not ask students to optimise every solution
immediately.

A useful learning sequence is:

1.  First, solve using a normal `for` loop.
2.  Use nested loops when needed.
3.  Use a new empty list and `append()` when building a result.
4.  Practise indexing and slicing separately.
5.  Discuss a better approach only after students understand the basic
    logic.

**The main goal is not to solve 20 questions quickly. The goal is to
understand how lists, indexes, loops, conditions, and nested lists work
together.**

------------------------------------------------------------------------

**End of Practice Set**
