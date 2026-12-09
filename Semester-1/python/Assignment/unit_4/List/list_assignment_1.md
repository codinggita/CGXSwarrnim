# Python Assignment: Lists


## Section A: List Basics and Indexing

### Q1. Create and Display a List

Create a list named `student_details` containing the following values:

``` python
student_details = ["Aarav", 18, "B.Tech", 1]
```

Display: 1. The complete list. 2. The data type of the list. 3. The
number of elements in the list using `len()`.

**Expected Output**

``` text
Student details: ['Aarav', 18, 'B.Tech', 1]
Data type: <class 'list'>
Number of elements: 4
```

### Q2. Access Elements Using Positive and Negative Indexing

Given:

``` python
languages = ["Python", "Java", "C", "C++", "JavaScript", "PHP"]
```

Display: 1. First element. 2. Third element. 3. Last element. 4.
Second-last element. 5. Element at index `-4`.

**Expected Output**

``` text
First element: Python
Third element: C
Last element: PHP
Second-last element: JavaScript
Element at index -4: C
```

### Q3. Modify List Elements

Given:

``` python
cities = ["Delhi", "Mumbai", "Pune", "Jaipur", "Surat", "Kolkata"]
```

Perform the following: 1. Replace the second element with `"Ahmedabad"`.
2. Replace the last element with `"Chennai"`. 3. Display the updated
list.

Also observe the difference between modifying a list element and
attempting to modify a string character:

``` python
text = "Python"
```

Do not include the string modification statement in the final running
program; first try it separately and observe the error.

**Expected Output**

``` text
Updated cities: ['Delhi', 'Ahmedabad', 'Pune', 'Jaipur', 'Surat', 'Chennai']
Original string: Python
```

### Q4. List Slicing Practice

Given:

``` python
numbers = [10, 20, 30, 40, 50, 60, 70, 80]
```

Display: 1. First four elements. 2. Elements from index 2 to index 5. 3.
Last three elements. 4. Alternate elements starting from index 0. 5. The
list in reverse order.

**Expected Output**

``` text
First four: [10, 20, 30, 40]
Index 2 to 5: [30, 40, 50, 60]
Last three: [60, 70, 80]
Alternate elements: [10, 30, 50, 70]
Reverse: [80, 70, 60, 50, 40, 30, 20, 10]
```

------------------------------------------------------------------------

## Section B: Loops and List Processing

### Q5. Display Each Element with Its Index

Given:

``` python
numbers = [8, 12, 16, 20, 24]
```

Display every element along with its index using: 1. A `for` loop with
`range()`. 2. A `while` loop.

**Expected Output**

``` text
Using for loop:
Index 0: 8
Index 1: 12
Index 2: 16
Index 3: 20
Index 4: 24

Using while loop:
Index 0: 8
Index 1: 12
Index 2: 16
Index 3: 20
Index 4: 24
```

### Q6. Calculate Sum and Average

Given:

``` python
marks = [78, 85, 92, 66, 89]
```

Using a loop, calculate and display: - Sum of all marks. - Average
marks.

Do not use `sum()`.

**Expected Output**

``` text
Total marks: 410
Average marks: 82.0
```

### Q7. Create a Reverse Number String

Given:

``` python
digits = [1, 2, 3, 4, 5, 6]
```

Create a string by joining the digits in reverse order.

**Conditions:** - Use a loop. - Do not convert the complete list into a
string. - Convert each individual digit using `str()`.

**Expected Output**

``` text
Reverse number: 654321
```

### Q8. Display Even Elements in Reverse Order

Given:

``` python
numbers = [1, 2, 3, 4, 5, 6, 7, 8]
```

Display only the even numbers in reverse order.

**Conditions:** - Do not modify the original list. - Use a loop and
condition. - Store the result in a string variable.

**Expected Output**

``` text
Even numbers in reverse order: 8642
```

**Additional practice:** Try the same logic with:

``` python
numbers = [10, 15, 21, 24, 30]
```

Expected output:

``` text
Even numbers in reverse order: 302410
```

### Q9. Count Positive, Negative, and Zero Values

Given:

``` python
numbers = [10, -4, 0, 8, -2, 0, 5]
```

Count how many values are: - Positive - Negative - Zero

**Expected Output**

``` text
Positive numbers: 3
Negative numbers: 2
Zeros: 2
```

**Additional practice:**

``` python
numbers = [-1, -2, -3, -4, -5]
```

Expected output:

``` text
Positive numbers: 0
Negative numbers: 5
Zeros: 0
```

------------------------------------------------------------------------

## Section C: Previous Concepts + Lists

### Q10. Separate Even and Odd Values into Two Lists

Given:

``` python
numbers = [3, 8, 1, 6, 9, 4]
```

Create two new lists: - One list containing all even numbers. - Another
list containing all odd numbers.

Preserve the original order.

**Important:** Do not use `append()`. For now, use list concatenation
(`+`) to add one element to a new list.

**Expected Output**

``` text
Even list: [8, 6, 4]
Odd list: [3, 1, 9]
```

### Q11. Find the Largest and Smallest Elements

Given:

``` python
numbers = [14, 5, 29, -3, 18, 10]
```

Find the largest and smallest values using a loop.

**Conditions:** - Do not use `max()` or `min()`. - Do not sort the
list. - Handle negative values correctly.

**Expected Output**

``` text
Largest: 29
Smallest: -3
```

### Q12. Check Whether a List Is a Palindrome

A list is a palindrome if it reads the same from left to right and right
to left.

Given:

``` python
first = [1, 2, 3, 2, 1]
second = [1, 2, 2, 3]
```

Check both lists using slicing or indexing.

**Expected Output**

``` text
First list is a palindrome: True
Second list is a palindrome: False
```

### Q13. Compare Two Lists

Given:

``` python
first = [10, 20, 30, 40]
second = [10, 20, 30, 40]
third = [10, 20, 40, 30]
```

Compare the lists using the equality operator (`==`).

Remember: Two lists are equal when they contain the same elements in the
same order.

**Expected Output**

``` text
first == second: True
first == third: False
second == third: False
```

### Q14. Understand Equality and Identity

Create the following variables:

``` python
first = []
second = []
third = first
```

Display the results of these comparisons:

``` python
first == second
first is second
first == third
first is third
```

Also explain the difference between `==` and `is` in your own words.

**Expected Output**

``` text
first == second: True
first is second: False
first == third: True
first is third: True
```

**Important:** - `==` checks whether values are equal. - `is` checks
whether two variables refer to the same object.

### Q15. Create a List Without Duplicate Values

Given:

``` python
numbers = [2, 4, 2, 5, 4, 6, 5, 7]
```

Create a new list containing each value only once. Preserve the first
occurrence order.

**Conditions:** - Do not use `set()`. - Do not use `append()` or other
list methods. - Use loops, conditions, `in`, and list concatenation
(`+`).

**Expected Output**

``` text
Original list: [2, 4, 2, 5, 4, 6, 5, 7]
List without duplicates: [2, 4, 5, 6, 7]
```

**Additional practice:**

``` python
numbers = [3, 3, 3, 3, 3]
```

Expected output:

``` text
List without duplicates: [3]
```
