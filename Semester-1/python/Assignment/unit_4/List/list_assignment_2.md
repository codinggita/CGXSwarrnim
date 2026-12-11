# Python Lists Assignment -- 50 Questions

**Level:** Beginner to Medium\
**Total Questions:** 50\
**Section A:** 25 Output Guessing Questions\
**Section B:** 25 Statement-Based Programming Questions


# Section A -- Output Guessing (25 Questions)

**Task:** Predict the exact output of each program. Do not execute the
code before attempting it.

## Topic 1: Membership Operator (`in`)

### Q1. Membership in a String

``` python
text = "python"

print("p" in text)
print("P" in text)
print("tho" in text)
print("java" in text)
```

**Your predicted output:**

``` text
Write your answer here.
```

### Q2. Membership in a List

``` python
numbers = [10, 20, 30, 40, 50]

print(10 in numbers)
print(25 in numbers)
print(50 in numbers)
print(10 not in numbers)
```

**Your predicted output:**

``` text
Write your answer here.
```

## Topic 2: Concatenation (`+`)

### Q3. String Concatenation

``` python
a = "Good"
b = "Morning"

print(a + b)
print(a + " " + b)
```

**Your predicted output:**

``` text
Write your answer here.
```

### Q4. List Concatenation

``` python
first = [1, 2]
second = [3, 4]

result = first + second

print(result)
print(first)
print(second)
```

**Your predicted output:**

``` text
Write your answer here.
```

## Topic 3: `append()` Method

### Q5. Append Elements One by One

``` python
numbers = []

numbers.append(10)
numbers.append(20)
numbers.append(30)

print(numbers)
print(len(numbers))
```

**Your predicted output:**

``` text
Write your answer here.
```

### Q6. Append Different Data Types

``` python
details = []

details.append("Aarav")
details.append(18)
details.append(True)
details.append(75.5)

print(details)
print(type(details[1]))
print(type(details[2]))
```

**Your predicted output:**

``` text
Write your answer here.
```

## Topic 4: Assignment and Reference Behaviour

### Q7. Assigning One Integer Variable to Another

``` python
a = 10
b = a

b += 1

print(a)
print(b)
```

**Your predicted output:**

``` text
Write your answer here.
```

### Q8. Two Variables Referencing the Same List

``` python
first = [1, 2, 3]
second = first

second += [4]

print(first)
print(second)
print(first is second)
```

**Your predicted output:**

``` text
Write your answer here.
```

### Q9. Changing a Shared List Using `append()`

``` python
first = [5, 10, 15]
second = first

second.append(20)

print(first)
print(second)
print(id(first) == id(second))
```

**Your predicted output:**

``` text
Write your answer here.
```

### Q10. Creating a Shallow Copy Using `copy()`

``` python
first = [1, 2, 3]
second = first.copy()

second.append(4)

print(first)
print(second)
print(first is second)
print(first == second)
```

**Your predicted output:**

``` text
Write your answer here.
```

### Q11. Copying a List and Comparing Object IDs

``` python
first = ["red", "green", "blue"]
second = first.copy()

print(first == second)
print(first is second)
print(id(first) == id(second))
```

**Your predicted output:**

``` text
Write your answer here.
```

## Topic 5: `insert()` Method

### Q12. Insert at Different Positions

``` python
numbers = [10, 30, 40]

numbers.insert(1, 20)
numbers.insert(0, 5)

print(numbers)
```

**Your predicted output:**

``` text
Write your answer here.
```

### Q13. Insert Using an Index Beyond the List Length

``` python
numbers = [0, 1]

numbers.insert(5, 2)

print(numbers)
print(numbers[2])
```

**Your predicted output:**

``` text
Write your answer here.
```

## Topic 6: `extend()` Method

### Q14. Extend a List with Another List

``` python
first = [1, 2]
second = [3, 4]

first.extend(second)

print(first)
print(second)
```

**Your predicted output:**

``` text
Write your answer here.
```

### Q15. Extend with a Nested List

``` python
numbers = []

numbers.extend([1, 2])
numbers.extend([[3, 4]])

print(numbers)
print(len(numbers))
print(numbers[2])
```

**Your predicted output:**

``` text
Write your answer here.
```

## Topic 7: `pop()` and `remove()` Methods

### Q16. `pop()` Without an Index

``` python
numbers = [10, 20, 30, 40]

removed = numbers.pop()

print(numbers)
print(removed)
```

**Your predicted output:**

``` text
Write your answer here.
```

### Q17. `pop()` with an Index

``` python
numbers = [10, 20, 30, 40, 50]

removed = numbers.pop(1)

print(numbers)
print(removed)
```

**Your predicted output:**

``` text
Write your answer here.
```

### Q18. `remove()` Deletes the First Matching Value

``` python
numbers = [1, 2, 2, 3, 2, 4]

numbers.remove(2)

print(numbers)
print(numbers.count(2))
```

**Your predicted output:**

``` text
Write your answer here.
```

## Topic 8: `del` and `clear()`

### Q19. Delete an Element Using `del`

``` python
numbers = [10, 20, 30, 40, 50]

del numbers[1]

print(numbers)
```

**Your predicted output:**

``` text
Write your answer here.
```

### Q20. Delete a Slice Using `del`

``` python
numbers = [10, 20, 30, 40, 50, 60]

del numbers[1:4]

print(numbers)
```

**Your predicted output:**

``` text
Write your answer here.
```

### Q21. Clear All Elements

``` python
numbers = [1, 2, 3, 4]

numbers.clear()

print(numbers)
print(len(numbers))
```

**Your predicted output:**

``` text
Write your answer here.
```

## Topic 9: `index()` and `count()` Methods

### Q22. Find an Element's Index

``` python
numbers = [10, 20, 30, 20, 40]

print(numbers.index(20))
print(numbers.index(40))
```

**Your predicted output:**

``` text
Write your answer here.
```

### Q23. Count Repeated Elements

``` python
numbers = [1, 2, 3, 3, 3, 4, 4, 5]

print(numbers.count(3))
print(numbers.count(4))
print(numbers.count(7))
```

**Your predicted output:**

``` text
Write your answer here.
```

## Topic 10: `sort()` and `reverse()` Methods

### Q24. Sort Numbers and Strings

``` python
numbers = [20, 10, 5, 10, 13, 34]

numbers.sort()

print(numbers)

words = ["ball", "apple", "cat"]
words.sort()

print(words)
```

**Your predicted output:**

``` text
Write your answer here.
```

### Q25. Difference Between `sort()` and `reverse()`

``` python
first = [5, 2, 8, 1]

first.sort()
print(first)

first.reverse()
print(first)

second = [5, 2, 8, 1]
second.reverse()
print(second)
```

**Your predicted output:**

``` text
Write your answer here.
```

------------------------------------------------------------------------

# Section B -- Statement-Based Programming (25 Questions)

**Task:** Understand the requirements, write a complete Python program,
and verify it using the sample test cases.

## Topic 1: Membership Operator (`in`)

### Q26. Search for a Character in a String

Take a string and a single character from the user. Check whether the
character is present in the string using the `in` operator.

**Sample Test Case 1**

**Input**

``` text
Enter a word: programming
Enter a character: g
```

**Expected Output**

``` text
g is present in programming.
```

**Sample Test Case 2**

**Input**

``` text
Enter a word: python
Enter a character: z
```

**Expected Output**

``` text
z is not present in python.
```

### Q27. Check Whether a Number Exists in a List

Use the given list:

``` python
numbers = [12, 25, 38, 45, 50, 63]
```

Take a number from the user and check whether it exists in the list
using `in`.

**Sample Test Case 1**

**Input**

``` text
Enter a number: 38
```

**Expected Output**

``` text
38 is present in the list.
```

**Sample Test Case 2**

**Input**

``` text
Enter a number: 100
```

**Expected Output**

``` text
100 is not present in the list.
```

## Topic 2: Concatenation (`+`)

### Q28. Join Two Strings

Take the first name and last name from the user. Join them with a space
using the `+` operator.

**Sample Test Case**

**Input**

``` text
Enter first name: Rahul
Enter last name: Sharma
```

**Expected Output**

``` text
Full name: Rahul Sharma
```

### Q29. Combine Two Lists

Given:

``` python
first = [10, 20, 30]
second = [40, 50, 60]
```

Create a third list by combining both lists using `+`. Display all three
lists.

**Expected Output**

``` text
First list: [10, 20, 30]
Second list: [40, 50, 60]
Combined list: [10, 20, 30, 40, 50, 60]
```

## Topic 3: `append()` Method and User Input

### Q30. Create a List of Numbers

Ask the user how many numbers they want to enter. Take that many integer
inputs and store them in an initially empty list using `append()`.

Display the final list and its length.

**Sample Test Case 1**

**Input**

``` text
How many numbers do you want to enter? 4
Enter 1-number: 10
Enter 2-number: 20
Enter 3-number: 30
Enter 4-number: 40
```

**Expected Output**

``` text
Final list: [10, 20, 30, 40]
Total elements: 4
```

**Sample Test Case 2**

**Input**

``` text
How many numbers do you want to enter? 3
Enter 1-number: -5
Enter 2-number: 0
Enter 3-number: 15
```

**Expected Output**

``` text
Final list: [-5, 0, 15]
Total elements: 3
```

### Q31. Create a List of Student Names

Ask the user how many student names they want to enter. Store each name
in a list using `append()`. Display the final list.

**Sample Test Case**

**Input**

``` text
How many students? 3
Enter student 1 name: Asha
Enter student 2 name: Rohan
Enter student 3 name: Meera
```

**Expected Output**

``` text
Student names: ['Asha', 'Rohan', 'Meera']
```

### Q32. Create a List of Even Numbers

Take `n` numbers from the user and store all entered numbers in a list.
Then create another list containing only the even numbers using
`append()` and a condition.

**Sample Test Case**

**Input**

``` text
How many numbers? 6
Enter number 1: 3
Enter number 2: 8
Enter number 3: 11
Enter number 4: 14
Enter number 5: 20
Enter number 6: 7
```

**Expected Output**

``` text
Original list: [3, 8, 11, 14, 20, 7]
Even numbers: [8, 14, 20]
```

## Topic 4: Reference Behaviour and Shallow Copy

### Q33. Observe Changes Through Two References

Given:

``` python
first = [10, 20, 30]
second = first
```

Append `40` to `second`. Display both lists and check whether they refer
to the same object using `is`.

**Expected Output**

``` text
First list: [10, 20, 30, 40]
Second list: [10, 20, 30, 40]
Same object: True
```

### Q34. Create an Independent Copy

Given:

``` python
original = [2, 4, 6, 8]
```

Create a copy using `copy()`. Append `10` to the copied list. Display
both lists and compare their IDs.

**Expected Output**

``` text
Original list: [2, 4, 6, 8]
Copied list: [2, 4, 6, 8, 10]
Same object: False
```

### Q35. Observe Shallow Copy with a Nested List

Given:

``` python
original = [[1, 2], [3, 4]]
copied = original.copy()
```

Perform these operations: 1. Add `5` to the first inner list through
`copied`. 2. Replace the second inner list in `copied` with `[7, 8]`. 3.
Display both lists.

**Expected Output**

``` text
Original: [[1, 2, 5], [3, 4]]
Copied: [[1, 2, 5], [7, 8]]
```

**Hint:** A shallow copy creates a new outer list, but the inner lists
are still shared references.

## Topic 5: `insert()` Method

### Q36. Insert an Element at a Given Position

Given:

``` python
numbers = [10, 20, 40, 50]
```

Take a number and an index from the user. Insert the number at the given
position using `insert()`.

**Sample Test Case**

**Input**

``` text
Enter a number: 30
Enter an index: 2
```

**Expected Output**

``` text
Updated list: [10, 20, 30, 40, 50]
```

### Q37. Insert an Element at the Beginning

Given:

``` python
names = ["Riya", "Aman", "Karan"]
```

Take a new name from the user and insert it at the beginning of the
list.

**Sample Test Case**

**Input**

``` text
Enter a name: Neha
```

**Expected Output**

``` text
Updated names: ['Neha', 'Riya', 'Aman', 'Karan']
```

## Topic 6: `extend()` Method

### Q38. Extend One List with Another

Given:

``` python
morning_batch = ["Aarav", "Riya", "Kabir"]
evening_batch = ["Meera", "Dev"]
```

Extend `morning_batch` with `evening_batch`. Display both lists.

**Expected Output**

``` text
Morning batch: ['Aarav', 'Riya', 'Kabir', 'Meera', 'Dev']
Evening batch: ['Meera', 'Dev']
```

### Q39. Extend a List with Multiple Values

Start with an empty list. Extend it first with `[10, 20]` and then with
`[30, 40, 50]`. Display the final list and its length.

**Expected Output**

``` text
Final list: [10, 20, 30, 40, 50]
Length: 5
```

## Topic 7: `pop()` and `remove()` Methods

### Q40. Remove the Last Element Using `pop()`

Given:

``` python
numbers = [10, 20, 30, 40, 50]
```

Remove the last element using `pop()`. Display the updated list and the
removed value.

**Expected Output**

``` text
Updated list: [10, 20, 30, 40]
Removed value: 50
```

### Q41. Remove an Element at a Given Index

Given:

``` python
numbers = [5, 10, 15, 20, 25, 30]
```

Take an index from the user. Remove the element at that index using
`pop()`. Display the removed element and updated list.

**Sample Test Case**

**Input**

``` text
Enter index to remove: 2
```

**Expected Output**

``` text
Removed value: 15
Updated list: [5, 10, 20, 25, 30]
```

### Q42. Remove a Particular Value

Given:

``` python
numbers = [10, 20, 30, 20, 40, 20]
```

Take a number from the user and remove its first occurrence using
`remove()`. Display the updated list.

**Sample Test Case**

**Input**

``` text
Enter value to remove: 20
```

**Expected Output**

``` text
Updated list: [10, 30, 20, 40, 20]
```

## Topic 8: `del` and `clear()`

### Q43. Delete an Element and a Slice

Given:

``` python
numbers = [10, 20, 30, 40, 50, 60, 70]
```

Perform the following operations in order: 1. Delete the element at
index `1`. 2. Delete the slice from index `2` to index `4` (excluding
index `4`). 3. Display the final list.

**Expected Output**

``` text
Final list: [10, 30, 60, 70]
```

### Q44. Clear a List

Given:

``` python
subjects = ["Python", "Maths", "English", "Physics"]
```

Use `clear()` to remove all elements. Display the list and its length.

**Expected Output**

``` text
Subjects: []
Length: 0
```

## Topic 9: `index()` and `count()` Methods

### Q45. Find the First Position of a Value

Given:

``` python
numbers = [12, 25, 18, 25, 30, 25]
```

Take a number from the user and display the index of its first
occurrence using `index()`.

**Sample Test Case**

**Input**

``` text
Enter number to search: 25
```

**Expected Output**

``` text
First occurrence index: 1
```

**Note:** Assume the entered value exists in the list.

### Q46. Count Occurrences of a Number

Given:

``` python
numbers = [2, 4, 2, 6, 2, 8, 4, 10]
```

Take a number from the user and count how many times it occurs using
`count()`.

**Sample Test Case**

**Input**

``` text
Enter number: 2
```

**Expected Output**

``` text
2 occurs 3 times.
```

## Topic 10: `sort()` and `reverse()` Methods

### Q47. Sort Numbers in Ascending and Descending Order

Given:

``` python
numbers = [45, 12, 78, 23, 9, 56]
```

Display the list in ascending order. Then display it in descending order
using `sort()` with the `reverse` argument.

**Expected Output**

``` text
Ascending order: [9, 12, 23, 45, 56, 78]
Descending order: [78, 56, 45, 23, 12, 9]
```

### Q48. Sort Student Names Alphabetically

Given:

``` python
names = ["Rohan", "Aman", "Meera", "Karan", "Asha"]
```

Sort the names alphabetically and display the result.

**Expected Output**

``` text
Sorted names: ['Aman', 'Asha', 'Karan', 'Meera', 'Rohan']
```

### Q49. Reverse a List Without Sorting

Given:

``` python
numbers = [10, 30, 20, 50, 40]
```

Use `reverse()` to reverse the list. Display the original order before
reversing and the updated order after reversing.

**Expected Output**

``` text
Before reverse: [10, 30, 20, 50, 40]
After reverse: [40, 50, 20, 30, 10]
```

## Topic 11: Nested Lists and Nested Loops

### Q50. Work with a 3 × 3 Matrix

Given:

``` python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]
```

Complete all the following tasks:

1.  Display the element at row index `0`, column index `0`.
2.  Change the element at row index `0`, column index `0` to `10`.
3.  Display the updated matrix.
4.  Print every element of the matrix using nested `for` loops, with one
    element per line.

**Expected Output**

``` text
First element: 1

Updated matrix: [[10, 2, 3], [4, 5, 6], [7, 8, 9]]

Matrix elements:
10
2
3
4
5
6
7
8
9
```

------------------------------------------------------------------------
