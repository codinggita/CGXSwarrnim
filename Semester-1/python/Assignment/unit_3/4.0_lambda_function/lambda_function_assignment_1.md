# Python Practice: Lambda Functions, `map()`, `filter()`, `sorted()` and `join()`

**Level:** Beginner\
**Total Questions:** 20

## Instructions

-   Solve each question using the concepts requested.
-   Use a `lambda` function wherever specified.

# Section A: Lambda Functions

## Q1. Greeting Message

Create a lambda function named `greet` that takes no arguments and
returns `"Welcome to Python"`.

**Expected output:**

```text
Welcome to Python
```
## Q2. Square of a Number

Create a lambda function named `square` that accepts one number and
returns its square.

**Expected output:**

```text
25
64
0
```
## Q3. Find the Smaller Number

Create a lambda function named `smallest` that accepts two numbers and
returns the smaller number. Use a conditional expression.

# Section B: Sorting with `sorted()`

**Expected output:**

```text
4
3
7
```
## Q4. Sort Numbers in Ascending Order

Use `sorted()` to arrange these numbers in ascending order.

``` python
numbers = [8, 3, 6, 1, 9, 2]
```

**Expected output:**

```text
[1, 2, 3, 6, 8, 9]
```
## Q5. Sort Characters of a String

Use `sorted()` to arrange the characters of the string in alphabetical
order.

``` python
word = "banana"
```

**Expected output:**

```text
['a', 'a', 'a', 'b', 'n', 'n']
```
## Q6. Sort Numbers by Their Last Digit

Sort the numbers according to their last digit in ascending order. Use
`sorted()` with `key` and a lambda function.

``` python
numbers = [42, 15, 31, 28, 53, 14]
```

**Expected output:**

```text
[31, 42, 53, 14, 15, 28]
```
## Q7. Sort Words by Their Length

Sort words from shortest to longest. If two words have the same length,
preserve their original relative order.

``` python
words = ["elephant", "cat", "tiger", "ox", "lion"]
```

# Section C: `map()` and `join()`

**Expected output:**

```text
['ox', 'cat', 'lion', 'tiger', 'elephant']
```
## Q8. Convert a String into Uppercase

Use `map()` and a lambda function to convert every character to
uppercase. Use `"".join()` to combine the characters.

``` python
word = "hello"
```

**Expected output:**

```text
HELLO
```
## Q9. Add 10 to Every Number

Use `map()` and a lambda function to add 10 to every number.

``` python
numbers = [5, 12, 20, 7]
```

**Expected output:**

```text
[15, 22, 30, 17]
```
## Q10. Convert Numbers into Strings and Join Them

Use `map()` to convert every number into a string. Then use `"-".join()`
to combine the values.

``` python
numbers = [10, 20, 30, 40]
```

**Expected output:**

```text
10-20-30-40
```
## Q11. Join Characters with a Separator

Use `join()` to place an underscore (`_`) between every character.

``` python
word = "CODE"
```

**Expected output:**

```text
C_O_D_E
```
## Q12. Convert Every Word into Uppercase

Use `map()` and a lambda function to convert every word into uppercase.

``` python
words = ["apple", "banana", "mango"]
```

**Expected output:**

```text
['APPLE', 'BANANA', 'MANGO']
```
## Q13. Find the Length of Every Word

Use `map()` and a lambda function to create a list containing the length
of each word.

``` python
words = ["cat", "elephant", "dog", "tiger"]
```

# Section D: `filter()` with `lambda`

**Expected output:**

```text
[3, 8, 3, 5]
```
## Q14. Filter Vowels from a String

Use `filter()` and a lambda function to extract only the vowels. Use
`"".join()` to display the result.

``` python
word = "education"
```

**Expected output:**

```text
euaio
```
## Q15. Filter Even Numbers

Use `filter()` and a lambda function to extract only even numbers.

``` python
numbers = [11, 20, 15, 8, 7, 14, 9, 6]
```

**Expected output:**

```text
[20, 8, 14, 6]
```
## Q16. Filter Words Starting with a Vowel

Use `filter()` and a lambda function to select words that start with a
vowel.

``` python
words = ["apple", "banana", "orange", "grapes", "umbrella", "kiwi"]
```

**Expected output:**

```text
['apple', 'orange', 'umbrella']
```
## Q17. Filter Numbers Greater Than 50

Use `filter()` and a lambda function to select numbers greater than 50.

``` python
numbers = [12, 75, 50, 91, 34, 60, 49]
```

**Expected output:**

```text
[75, 91, 60]
```
## Q18. Filter Words with More Than Four Characters

Use `filter()` and a lambda function to select words whose length is
greater than 4.

``` python
words = ["pen", "apple", "book", "orange", "sun", "grapes"]
```

# Section E: Combining `filter()`, `map()` and `join()`

**Expected output:**

```text
['apple', 'orange', 'grapes']
```
## Q19. Filter and Join Numbers

1.  Use `filter()` to select numbers greater than 10.
2.  Use `map()` to convert the selected numbers into strings.
3.  Use `",".join()` to combine them.

``` python
numbers = [5, 12, 8, 25, 10, 31, 7, 16]
```

**Expected output:**

```text
12,25,31,16
```
## Q20. Convert Only Even Numbers into Strings

1.  Use `filter()` to select even numbers.
2.  Use `map()` to convert those numbers into strings.
3.  Use `"-".join()` to combine them.

``` python
numbers = [3, 8, 11, 14, 5, 20, 7, 22]
```

# Quick Revision

  Function / Method   Purpose
  ------------------- ----------------------------------------------
  `lambda`            Creates a small anonymous function
  `sorted()`          Returns a new sorted list
  `key`               Specifies the value used for sorting
  `map()`             Applies a function to every item
  `filter()`          Selects items that satisfy a condition
  `join()`            Combines strings using a separator
  `str()`             Converts a value into a string
  `len()`             Returns the length of a string or collection

## Important Notes

-   `map()` returns a map iterator; `filter()` returns a filter
    iterator.
-   Iterators are consumed as their values are read. Once fully
    consumed, they cannot provide those same values again.
-   Use `list()` to collect iterator results into a list.
-   `join()` combines strings. It cannot directly join integers; convert
    integers to strings first.
-   `sorted()` returns a new sorted list and does not change the
    original collection.
-   `lambda` is useful for short functions passed to `map()`,
    `filter()`, or `sorted()`.

**Expected output:**

```text
8-14-20-22
```
