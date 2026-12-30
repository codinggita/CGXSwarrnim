# Python: `enumerate()` and `zip()`

## 1. `enumerate()`

The `enumerate()` function is used to access both the **index** and the
**value** of an iterable (such as a list, tuple, or string) while using
a loop.

### Syntax

``` python
enumerate(iterable, start=0)
```

-   `iterable`: The sequence to iterate over.
-   `start`: The index at which counting begins. Its default value is
    `0`.

### Example 1: Using `enumerate()` with a list

``` python
students = ["Rahul", "Priya", "Amit"]

for index, name in enumerate(students):
    print(index, name)
```

**Output:**

``` text
0 Rahul
1 Priya
2 Amit
```

`enumerate()` produces an index-value pair in each iteration. The
variables `index` and `name` unpack that pair.

### Example 2: Changing the starting index

``` python
students = ["Rahul", "Priya", "Amit"]

for roll_no, name in enumerate(students, start=1):
    print(roll_no, name)
```

**Output:**

``` text
1 Rahul
2 Priya
3 Amit
```

### Example 3: Using `enumerate()` with a string

``` python
word = "CODE"

for index, character in enumerate(word):
    print(index, character)
```

**Output:**

``` text
0 C
1 O
2 D
3 E
```

### Important points

-   The default starting index is `0`.
-   Use `start` to choose a different starting index.
-   It returns an enumerate iterator, not a list.
-   It does not modify the original iterable.

------------------------------------------------------------------------

## 2. `zip()`

The `zip()` function combines elements from two or more iterables based
on their positions. It produces tuples containing the corresponding
elements.

### Syntax

``` python
zip(iterable1, iterable2, ...)
```

### Example 1: Combining two lists

``` python
names = ["Rahul", "Priya", "Amit"]
marks = [85, 90, 78]

result = zip(names, marks)

print(list(result))
```

**Output:**

``` text
[('Rahul', 85), ('Priya', 90), ('Amit', 78)]
```

The first elements are combined, then the second elements, and so on.

### Example 2: Using `zip()` in a loop

``` python
names = ["Rahul", "Priya", "Amit"]
marks = [85, 90, 78]

for name, mark in zip(names, marks):
    print(name, mark)
```

**Output:**

``` text
Rahul 85
Priya 90
Amit 78
```

Here, `name` and `mark` unpack each tuple produced by `zip()`.

### Example 3: Combining three lists

``` python
names = ["Rahul", "Priya", "Amit"]
ages = [20, 21, 19]
marks = [85, 90, 78]

for name, age, mark in zip(names, ages, marks):
    print(name, age, mark)
```

**Output:**

``` text
Rahul 20 85
Priya 21 90
Amit 19 78
```

### Example 4: Iterables with different lengths

By default, `zip()` stops when the shortest iterable is exhausted.

``` python
names = ["Rahul", "Priya", "Amit"]
marks = [85, 90]

print(list(zip(names, marks)))
```

**Output:**

``` text
[('Rahul', 85), ('Priya', 90)]
```

The extra element `"Amit"` is not included because there is no matching
mark.

### Important points

-   `zip()` can combine two or more iterables.
-   It returns a zip iterator.
-   Each generated item is a tuple.
-   By default, it stops at the shortest iterable.
-   It does not modify the original iterables.

------------------------------------------------------------------------

## 3. Difference Between `enumerate()` and `zip()`

  -----------------------------------------------------------------------
  `enumerate()`                       `zip()`
  ----------------------------------- -----------------------------------
  Provides the index and value of an  Combines values from multiple
  iterable.                           iterables.

  Usually takes one iterable.         Takes two or more iterables.

  Example: `enumerate(names)`         Example: `zip(names, marks)`

  Produces index-value pairs.         Produces corresponding element
                                      tuples.
  -----------------------------------------------------------------------

## 4. Quick Revision

``` python
# enumerate(): index + value
names = ["Aman", "Riya"]

for index, name in enumerate(names):
    print(index, name)


# zip(): combine corresponding values
names = ["Aman", "Riya"]
marks = [80, 90]

for name, mark in zip(names, marks):
    print(name, mark)
```

**Remember:** - Use `enumerate()` when you need both the index and the
value. - Use `zip()` when you need to process corresponding elements
from multiple iterables.
