# Python List Practice Assignment: 20 Beginner-Friendly Problems

**Goal:** Practise Python lists and improve problem-solving skills step by step.

## How to approach every question

1. Read the question slowly. Identify what information is given and what result is required.
2. Understand the examples. Try to calculate the expected output yourself.
3. First, solve the problem using a **brute force approach**.
4. Use simple `for` loops or nested loops whenever they help you check the required values.
5. Dry-run your code with the given examples.
6. Do not try to find a shorter or faster solution before your first solution works. Thinking about another approach is optional.

## What is a brute force approach?

A **brute force approach** means solving a problem in the most direct and simple way by checking the possible options one by one.

For example, if you need to find two numbers whose sum is `10`, you can:
- Pick the first number.
- Compare it with the numbers that come after it.
- Check whether their sum is `10`.
- Repeat this process until you find the required pair.

This may not always be the fastest way, but it helps you understand the problem and build your logic.

**Remember:** Your first goal is to understand the question and write a correct solution using simple loops and conditions. Do not worry about making the code faster or shorter. First make it work; other approaches can be learned later.

## How to use this document

1. Read the problem statement carefully.
2. Understand what each input value represents.
3. Study the examples and explain why each output is correct.
4. First try the simplest direct solution (brute force). Use nested loops when needed.
5. Test your logic with the given examples and one extra example.

------------------------------------------------------------------------

# Level 1: Basic List Understanding

## Q1. Richest Customer Wealth

**Concepts:** Nested lists, indexing, `sum()`, nested loops

### Problem statement
A bank has several customers. The list `accounts` stores the money in their bank accounts.

- Each inner list contains the account balances of one customer.
- For example, `[1, 2, 3]` means that one customer has 1, 2, and 3 units of money in three accounts.

Calculate the total money for each customer. Print the largest total.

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

## Q2. Count Matching Pairs

**Concepts:** List iteration, nested loops, comparison, counting

### Problem statement
You are given a list of numbers called `nums`.

Find all pairs of positions where the numbers are equal. Use two loops:
- Pick one position.
- Compare its number with the numbers at all the positions after it.
- If both numbers are equal, increase the pair count by 1.

Print the total number of such pairs.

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
You are given a list of numbers called `nums`.

Check whether the list contains any repeated number.

Take each number one by one and compare it with the numbers that come after it. If you find the same number again, print `True`. If you finish checking the list and do not find any repeated number, print `False`.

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

Find the largest number of words in these sentences.

Take each sentence one by one:
1. Use `split()` to separate its words.
2. Use `len()` to count the words.
3. Compare this count with the largest count found so far.

Print the largest word count.

### Example 1

**Input:**

``` python
sentences = [
    "alice and bob love practice",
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

## Q5. Find the Largest Sum of Neighbouring Numbers

**Concepts:** Iteration, running sum, comparing totals

**Difficulty note:** This is more challenging than the previous
questions. First understand what a continuous part of a list means.

### Problem statement
You are given a list of numbers called `nums`.

Find the largest sum you can get by adding one or more numbers that are next to each other in the list.

Try every possible continuous part of the list:
1. Choose a starting position.
2. Start adding numbers from that position, one by one.
3. After each addition, compare the current sum with the largest sum found so far.
4. Repeat this for every starting position.

Print the largest sum. You must choose at least one number.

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

## Q6. Create a New List Using Index Values

**Concepts:** Indexing, list creation, `append()`

### Problem statement
You are given a list of numbers called `nums`.

Create a new list called `ans`.

For every position `i` in `nums`:
1. Read the number at `nums[i]`.
2. Use that number as an index and read the value at that index.
3. Add that value to `ans`.

After checking every position, print `ans`.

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
You are given a list of numbers called `nums`.

Create a new list that contains all the values of `nums` two times.

For example, if `nums` is `[1, 2, 3]`, your new list should be `[1, 2, 3, 1, 2, 3]`.

Print the new list.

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
You are given a list of numbers called `nums`.

Create a new list that stores the running total.

Start with a total of `0`. Read the numbers from left to right. Add each number to the total and add the updated total to your new list.

Print the new list after checking all the numbers.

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
You are given a list of numbers called `nums`.

Create a new list in this order:
1. First, add all the numbers that are not zero.
2. After that, add one zero for every zero you found in the original list.

Print the new list.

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
You are given a list of numbers called `nums` and another number called `val`.

Create a new list. Check every number in `nums` one by one:
- If the number is not equal to `val`, add it to the new list.
- If the number is equal to `val`, do not add it.

Print the new list.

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
You are given a list called `nums` and a number `n`.

The first `n` values form the first group. The next `n` values form the second group.

Create a new list by taking:
- The first value from the first group.
- The first value from the second group.
- The second value from the first group.
- The second value from the second group.

Continue in the same way until all values have been added. Print the new list.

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
Each child has some candies. You are given a list called `candies` and a number called `extraCandies`.

First, find the largest number of candies any child currently has.

Now check each child one by one:
1. Add `extraCandies` to that child's candies.
2. Compare the new total with the largest current number of candies.
3. Add `True` to the result if the new total is equal to or greater than the largest number. Otherwise, add `False`.

Print the result list.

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

## Q13. Count Smaller Numbers

**Concepts:** Nested loops, comparison, counting

### Problem statement
You are given a list of numbers called `nums`.

For every number in the list, count how many numbers in the whole list are smaller than it.

Use two loops:
1. Pick one number from the list.
2. Compare it with every number in the list.
3. Increase its count whenever you find a smaller number.
4. Add that count to a new result list.

Repeat this for every number and print the result list.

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
You are given a list of positive numbers called `nums`.

Count how many numbers have an even number of digits.

Check each number one by one:
1. Convert the number into a string using `str()`.
2. Use `len()` to count its digits.
3. If the digit count is even, increase your answer by 1.

Print the final count.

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
You are given a list called `digits`. It contains the digits of a number from left to right.

Add `1` to the number and print the answer as a list of digits.

For example, if `digits = [1, 2, 3]`, the number is `123`. After adding `1`, the answer is `[1, 2, 4]`.

Also check what happens when the last digit is `9`, such as `[1, 2, 9]` or `[9, 9, 9]`.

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
You are given a list of numbers called `nums`. The numbers are already arranged in increasing order. Some numbers may appear more than once.

Create a new list in which every number appears only one time.

Check the numbers from left to right. Add a number to the new list only when it is different from the last number you added.

Print the new list.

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
You are given two already sorted lists, `nums1` and `nums2`.

The first `m` values of `nums1` are the actual numbers. Ignore any extra values after those first `m` positions. The list `nums2` contains `n` numbers.

Create a new list:
1. Take the first `m` values from `nums1`.
2. Add all values from `nums2`.
3. Arrange all the collected numbers in increasing order.

Print the new list.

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

## Q18. Make Pairs and Get the Largest Total

**Concepts:** Sorting, pairs, `min()`, sum

### Problem statement
You are given a list containing an even number of values.

Make pairs using all the numbers. For each pair, choose the smaller number. Add the chosen numbers to get a total.

Try different ways of making the pairs. Calculate the total for each arrangement and find the largest total.

Print the largest total.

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
You are given a list of numbers called `nums` and a number called `target`.

Find two different positions whose values add up to `target`.

Use two loops:
1. Choose a number from the list using the first loop.
2. Compare it with the numbers after it using the second loop.
3. If their sum is equal to `target`, print the two positions.

You must use two different positions. The question has exactly one correct pair.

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

## Q20. Find the Balance Position

**Concepts:** List indexing, left sum, right sum, running total

### Problem statement
You are given a list of numbers called `nums`.

Find a position where the sum of the numbers on its left is equal to the sum of the numbers on its right. Do not include the number at that position in either sum.

Check every position one by one:
1. Add all numbers before that position.
2. Add all numbers after that position.
3. If both sums are equal, print that position and stop checking.

If you check every position and do not find one where the sums are equal, print `-1`.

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

**For this assignment, a correct and understandable solution is more important than a short or highly optimised solution.**

The main goal is to understand how lists, indexes, loops, conditions, and nested lists work together.


------------------------------------------------------------------------

**End of Practice Set**
