# Assignment: Python `enumerate()` and `zip()`

**Total Questions:** 10\
**Instructions:** - Write a Python program for each question. - Use
`enumerate()` and `zip()` wherever specified. - Follow the given input
and output formats. - Your program should work for all the test cases,
not only the sample test case. - Do not hardcode the sample values.

------------------------------------------------------------------------

## Question 1: Display List Items with Their Index

Given a list of names, write a Python program using `enumerate()` to
display each name along with its index. The index should start from `0`.

**Input:**

``` text
Enter number of names: 4
Enter name 1: Rahul
Enter name 2: Priya
Enter name 3: Amit
Enter name 4: Neha
```

**Expected Output:**

``` text
Index 0: Rahul
Index 1: Priya
Index 2: Amit
Index 3: Neha
```

**Test Case 2:**

Input:

``` text
Enter number of names: 3
Enter name 1: Karan
Enter name 2: Meera
Enter name 3: Dev
```

Output:

``` text
Index 0: Karan
Index 1: Meera
Index 2: Dev
```

------------------------------------------------------------------------

## Question 2: Display Student Roll Numbers

A list contains student names. Write a Python program using
`enumerate()` to display each student's roll number and name. The roll
number must start from `1`.

**Input:**

``` text
Enter number of students: 3
Enter student name 1: Riya
Enter student name 2: Arjun
Enter student name 3: Kabir
```

**Expected Output:**

``` text
Roll No. 1: Riya
Roll No. 2: Arjun
Roll No. 3: Kabir
```

**Test Case 2:**

Input:

``` text
Enter number of students: 2
Enter student name 1: Anaya
Enter student name 2: Ishaan
```

Output:

``` text
Roll No. 1: Anaya
Roll No. 2: Ishaan
```

------------------------------------------------------------------------

## Question 3: Display Characters with Their Positions

Write a Python program that accepts a word and uses `enumerate()` to
display each character along with its position. The position should
start from `1`.

**Input:**

``` text
Enter a word: PYTHON
```

**Expected Output:**

``` text
Position 1: P
Position 2: Y
Position 3: T
Position 4: H
Position 5: O
Position 6: N
```

**Test Case 2:**

Input:

``` text
Enter a word: CODE
```

Output:

``` text
Position 1: C
Position 2: O
Position 3: D
Position 4: E
```

------------------------------------------------------------------------

## Question 4: Find the Sum of Corresponding Elements

Given two lists of equal length, write a Python program using `zip()` to
add the elements at the same positions and display the results.

**Input:**

``` text
Enter number of elements: 4
Enter elements of first list: 10 20 30 40
Enter elements of second list: 1 2 3 4
```

**Expected Output:**

``` text
Sum of corresponding elements:
11
22
33
44
```

**Test Case 2:**

Input:

``` text
Enter number of elements: 3
Enter elements of first list: 5 15 25
Enter elements of second list: 2 3 4
```

Output:

``` text
Sum of corresponding elements:
7
18
29
```

------------------------------------------------------------------------

## Question 5: Display Student Names and Marks

Two lists contain student names and their marks in the same order. Write
a Python program using `zip()` to display each student's name and marks.

**Input:**

``` text
Enter number of students: 3
Enter student names: Rahul Priya Amit
Enter marks: 85 92 76
```

**Expected Output:**

``` text
Rahul scored 85 marks
Priya scored 92 marks
Amit scored 76 marks
```

**Test Case 2:**

Input:

``` text
Enter number of students: 2
Enter student names: Neha Karan
Enter marks: 88 79
```

Output:

``` text
Neha scored 88 marks
Karan scored 79 marks
```

------------------------------------------------------------------------

## Question 6: Calculate Total Price of Items

Two lists contain item names and their prices. Write a Python program
using `zip()` to display each item with its price and calculate the
total price of all items.

**Input:**

``` text
Enter number of items: 3
Enter item names: Pen Notebook Pencil
Enter item prices: 10 50 5
```

**Expected Output:**

``` text
Item: Pen, Price: 10
Item: Notebook, Price: 50
Item: Pencil, Price: 5
Total Price: 65
```

**Test Case 2:**

Input:

``` text
Enter number of items: 4
Enter item names: Bag Bottle Eraser Scale
Enter item prices: 500 100 5 20
```

Output:

``` text
Item: Bag, Price: 500
Item: Bottle, Price: 100
Item: Eraser, Price: 5
Item: Scale, Price: 20
Total Price: 625
```

------------------------------------------------------------------------

## Question 7: Find the Difference Between Corresponding Elements

Given two lists of equal length, write a Python program using `zip()` to
calculate and display the difference between each pair of corresponding
elements. Subtract the second list's element from the first list's
element.

**Input:**

``` text
Enter number of elements: 3
Enter first list elements: 20 50 80
Enter second list elements: 5 15 30
```

**Expected Output:**

``` text
15
35
50
```

**Test Case 2:**

Input:

``` text
Enter number of elements: 4
Enter first list elements: 100 75 60 40
Enter second list elements: 20 25 10 15
```

Output:

``` text
80
50
50
25
```

------------------------------------------------------------------------

## Question 8: Display Subject-Wise Marks

A student has marks in different subjects. You are given two lists: one
containing subject names and another containing marks in the same order.

Write a Python program using `enumerate()` and `zip()` to display the
serial number, subject name, and marks of each subject. The serial
number should start from `1`.

**Input:**

``` text
Enter number of subjects: 3
Enter subject names: Python Maths English
Enter marks: 90 85 78
```

**Expected Output:**

``` text
1. Python - 90
2. Maths - 85
3. English - 78
```

**Test Case 2:**

Input:

``` text
Enter number of subjects: 4
Enter subject names: C++ Physics Chemistry Biology
Enter marks: 88 76 91 84
```

Output:

``` text
1. C++ - 88
2. Physics - 76
3. Chemistry - 91
4. Biology - 84
```

------------------------------------------------------------------------

## Question 9: Compare Two Lists

Given two lists of equal length, write a Python program using `zip()` to
compare their corresponding elements. Display whether the elements at
each position are equal or different.

**Input:**

``` text
Enter number of elements: 4
Enter first list elements: 10 20 30 40
Enter second list elements: 10 25 30 45
```

**Expected Output:**

``` text
Position 1: Equal
Position 2: Different
Position 3: Equal
Position 4: Different
```

**Test Case 2:**

Input:

``` text
Enter number of elements: 3
Enter first list elements: 5 8 12
Enter second list elements: 5 8 12
```

Output:

``` text
Position 1: Equal
Position 2: Equal
Position 3: Equal
```

------------------------------------------------------------------------

## Question 10: Create a Student Result Report

You are given three lists containing student names, marks in Python, and
marks in Mathematics. Write a Python program using `enumerate()` and
`zip()` to display each student's serial number, name, both subject
marks, and total marks.

**Input:**

``` text
Enter number of students: 3
Enter student names: Rahul Priya Amit
Enter Python marks: 85 90 75
Enter Maths marks: 80 88 82
```

**Expected Output:**

``` text
Student 1: Rahul
Python Marks: 85
Maths Marks: 80
Total Marks: 165

Student 2: Priya
Python Marks: 90
Maths Marks: 88
Total Marks: 178

Student 3: Amit
Python Marks: 75
Maths Marks: 82
Total Marks: 157
```

**Test Case 2:**

Input:

``` text
Enter number of students: 2
Enter student names: Neha Karan
Enter Python marks: 92 78
Enter Maths marks: 89 85
```

Output:

``` text
Student 1: Neha
Python Marks: 92
Maths Marks: 89
Total Marks: 181

Student 2: Karan
Python Marks: 78
Maths Marks: 85
Total Marks: 163
```

------------------------------------------------------------------------

**End of Assignment**
