# Python Practice: `lambda`, `sorted()`, `map()`, `filter()` and `join()`

**Level:** Beginner\
**Total Questions:** 15

## Instructions

-   Read each question carefully.
-   Try to solve each question using the concepts mentioned in the
    question.
-   Use a normal function first wherever you feel more comfortable, then
    try converting it into a `lambda` expression.
-   For `map()` and `filter()`, remember that they return iterators.
    Convert them into a list when you need to display the resulting
    list, or use `"".join()` when the result contains strings.
-   Do not modify the original data unless the question asks you to do
    so.

------------------------------------------------------------------------

## Section A: Lambda Functions

### Q1. Greeting Message

Create a lambda function named `greet` that takes no arguments and
returns the message `"Welcome to Python"`.

**Test case:**

``` python
print(greet())
```

**Expected output:**

``` text
Welcome to Python
```

### Q2. Square of a Number

Create a lambda function named `square` that accepts one number and
returns its square.

**Test cases:**

``` python
print(square(5))
print(square(8))
print(square(0))
```

**Expected output:**

``` text
25
64
0
```

### Q3. Find the Smaller Number

Create a lambda function named `smallest` that accepts two numbers and
returns the smaller number using a conditional expression.

**Test cases:**

``` python
print(smallest(10, 4))
print(smallest(3, 9))
print(smallest(7, 7))
```

**Expected output:**

``` text
4
3
7
```

------------------------------------------------------------------------

## Section B: Sorting with `sorted()`

### Q4. Sort Numbers in Ascending Order

Given the following numbers, use `sorted()` to arrange them in ascending
order.

``` python
numbers = [8, 3, 6, 1, 9, 2]
```

**Test case:**

``` python
print(sorted(numbers))
```

**Expected output:**

``` text
[1, 2, 3, 6, 8, 9]
```

### Q5. Sort Characters of a String

Given a string, use `sorted()` to arrange its characters in alphabetical
order.

``` python
word = "banana"
```

**Test case:**

``` python
print(sorted(word))
```

**Expected output:**

``` text
['a', 'a', 'a', 'b', 'n', 'n']
```

### Q6. Sort Numbers by Their Last Digit

Given the following numbers, sort them according to their last digit in
ascending order. Use `sorted()` with the `key` parameter.

``` python
numbers = [42, 15, 31, 28, 53, 14]
```

**Test case:**

``` python
result = sorted(numbers, key=lambda num: num % 10)
print(result)
```

**Expected output:**

``` text
[31, 42, 53, 14, 15, 28]
```

### Q7. Sort Words by Their Length

Given the following words, sort them from shortest to longest using
`sorted()` and a `lambda` function.

``` python
words = ["elephant", "cat", "tiger", "ox", "lion"]
```

**Test case:**

``` python
result = sorted(words, key=lambda word: len(word))
print(result)
```

**Expected output:**

``` text
['ox', 'cat', 'lion', 'tiger', 'elephant']
```

------------------------------------------------------------------------

## Section C: `map()` and `join()`

### Q8. Convert a String into Uppercase

Use `map()` and a `lambda` function to convert every character of the
given string into uppercase. Use `"".join()` to display the final
string.

``` python
word = "hello"
```

**Test case:**

``` python
result = map(lambda ch: ch.upper(), word)
print("".join(result))
```

**Expected output:**

``` text
HELLO
```

### Q9. Add 10 to Every Number

Use `map()` and a `lambda` function to add 10 to every number in the
given data.

``` python
numbers = [5, 12, 20, 7]
```

**Test case:**

``` python
result = list(map(lambda num: num + 10, numbers))
print(result)
```

**Expected output:**

``` text
[15, 22, 30, 17]
```

### Q10. Convert Numbers into Strings and Join Them

Use `map()` to convert every number into a string. Then use `"-".join()`
to combine all the values into one string.

``` python
numbers = [10, 20, 30, 40]
```

**Test case:**

``` python
result = map(lambda num: str(num), numbers)
print("-".join(result))
```

**Expected output:**

``` text
10-20-30-40
```

### Q11. Join Characters with a Separator

Given a string, use `join()` to place an underscore (`_`) between every
character.

``` python
word = "CODE"
```

**Test case:**

``` python
print("_".join(word))
```

**Expected output:**

``` text
C_O_D_E
```

------------------------------------------------------------------------

## Section D: `filter()` with `lambda`

### Q12. Filter Vowels from a String

Use `filter()` and a `lambda` function to extract only the vowels from
the given string. Use `"".join()` to display the result.

``` python
word = "education"
```

**Test case:**

``` python
result = filter(lambda ch: ch in "aeiou", word)
print("".join(result))
```

**Expected output:**

``` text
euaio
```

### Q13. Filter Even Numbers

Use `filter()` and a `lambda` function to extract only the even numbers.

``` python
numbers = [11, 20, 15, 8, 7, 14, 9, 6]
```

**Test case:**

``` python
result = list(filter(lambda num: num % 2 == 0, numbers))
print(result)
```

**Expected output:**

``` text
[20, 8, 14, 6]
```

### Q14. Filter Words Starting with a Vowel

Use `filter()` and a `lambda` function to select only the words that
start with a vowel.

``` python
words = ["apple", "banana", "orange", "grapes", "umbrella", "kiwi"]
```

**Test case:**

``` python
result = list(filter(lambda word: word[0] in "aeiou", words))
print(result)
```

**Expected output:**

``` text
['apple', 'orange', 'umbrella']
```

------------------------------------------------------------------------

## Section E: Combining `filter()`, `map()` and `join()`

### Q15. Filter and Join Numbers

Given a collection of numbers:

1.  Use `filter()` to select numbers greater than 10.
2.  Use `map()` to convert the selected numbers into strings.
3.  Use `"".join()` to combine them into a single string, placing a
    comma between each number.

``` python
numbers = [5, 12, 8, 25, 10, 31, 7, 16]
```

**Test case:**

``` python
filtered = filter(lambda num: num > 10, numbers)
converted = map(lambda num: str(num), filtered)
print(",".join(converted))
```

**Expected output:**

``` text
12,25,31,16
```

------------------------------------------------------------------------

## Quick Revision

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

**Important:** `map()` and `filter()` return iterators. Once an iterator
is fully consumed, it cannot be reused to get the same values again. If
you need to use the values multiple times, convert the iterator into a
list first.
