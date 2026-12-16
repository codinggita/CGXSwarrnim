# Practice Worksheet: Lists, Tuples, and Sets

**Total Questions:** 30  
**Sections:** Set (10) · Tuple (10) · Mixed List, Tuple, and Set (10)

## Instructions

1. Solve every question using Python.
2. Read the complete problem statement before writing your code.
3. Use the sample input and output to understand the expected behaviour.
4. Your program should work for other valid inputs too. Do not hardcode the sample values.
5. Use only concepts covered in class.
6. Do not use list, tuple, or set comprehension in this worksheet. Comprehension will be practised separately.
7. Set elements may be displayed in any order. The sample output shows one possible order.
8. For questions that ask for a collection as output, print the collection in the requested format.

---

# Section A: Set Practice (10 Questions)

## Q1. Create a Set and Remove Duplicates

**Difficulty:** Easy

### Problem

Take `n` integers as input. Store them in a set and print the set. The set should contain each number only once.

### Sample Input

```text
7
10 20 10 30 20 40 10
```

### Sample Output

```text
{10, 20, 30, 40}
```

### Hint

- Read the numbers.
- Convert the entered numbers into a set.
- A set automatically removes duplicate values.
- The order of elements in the output may vary.

---

## Q2. Count Unique Elements

**Difficulty:** Easy

### Problem

Take `n` words as input. Store them in a set and print how many unique words are present.

### Sample Input

```text
6
apple mango apple banana mango orange
```

### Sample Output

```text
4
```

### Hint

- Create a set from the entered words.
- Use `len()` to count the elements in the set.

---

## Q3. Check Whether an Element Exists

**Difficulty:** Easy

### Problem

Take `n` integers as input and store them in a set. Then take another integer `target`.

Print `Found` if the target is present in the set. Otherwise, print `Not Found`.

### Sample Input 1

```text
5
10 20 30 40 50
30
```

### Sample Output 1

```text
Found
```

### Sample Input 2

```text
5
10 20 30 40 50
70
```

### Sample Output 2

```text
Not Found
```

### Hint

- Use the `in` membership operator.
- Check whether `target` belongs to the set.

---

## Q4. Find Common Subjects

**Difficulty:** Easy

### Problem

Two groups of students have selected subjects. You are given the subjects selected by Group A and Group B.

Store each group's subjects in a set and print the subjects selected by both groups.

### Sample Input

```text
4
Python Java C++ SQL
3
Java Python HTML
```

### Sample Output

```text
{'Python', 'Java'}
```

### Hint

- Create two sets.
- Use the intersection operation (`&`) or the `intersection()` method.
- The output order may vary.

---

## Q5. Find Subjects Selected Only by Group A

**Difficulty:** Easy

### Problem

You are given the subjects selected by two groups of students.

Print the subjects that are selected by Group A but not selected by Group B.

### Sample Input

```text
5
Python Java C++ SQL HTML
3
Java Python HTML
```

### Sample Output

```text
{'C++', 'SQL'}
```

### Hint

- Create two sets.
- Use the difference operation (`-`).
- Remember that `A - B` and `B - A` can produce different results.

---

## Q6. Find All Unique Participants

**Difficulty:** Easy

### Problem

Two classes participated in a coding competition. You are given the names of participants from both classes.

Print all unique participants who participated in the competition.

### Sample Input

```text
4
Aman Riya Karan Neha
4
Riya Rahul Neha Priya
```

### Sample Output

```text
{'Aman', 'Riya', 'Karan', 'Neha', 'Rahul', 'Priya'}
```

### Hint

- Store the names of each class in a set.
- Use the union operation (`|`) to combine both sets.
- Duplicate names will appear only once.

---

## Q7. Find Participants Who Joined Exactly One Event

**Difficulty:** Medium

### Problem

A college organised two events. You are given the names of students who participated in Event A and Event B.

Print the students who participated in exactly one of the two events. Students who participated in both events should not be included.

### Sample Input

```text
4
Aman Riya Karan Neha
4
Riya Rahul Neha Priya
```

### Sample Output

```text
{'Aman', 'Karan', 'Rahul', 'Priya'}
```

### Hint

- Create two sets.
- Use symmetric difference (`^`) or `symmetric_difference()`.
- Do not use union for this question.

---

## Q8. Check Whether All Required Skills Are Available

**Difficulty:** Medium

### Problem

A job requires a candidate to know certain skills. You are given the required skills and the skills known by a candidate.

Print `Eligible` if the candidate knows all the required skills. Otherwise, print `Not Eligible`.

### Sample Input 1

```text
3
Python SQL Excel
4
Python Java SQL Excel
```

### Sample Output 1

```text
Eligible
```

### Sample Input 2

```text
3
Python SQL Excel
2
Python Java
```

### Sample Output 2

```text
Not Eligible
```

### Hint

- Create a set of required skills and a set of candidate skills.
- Use `issubset()` to check whether every required skill is present in the candidate's set.
- The required skills set should be checked against the candidate skills set.

---

## Q9. Find the Number of Common and Unique Values

**Difficulty:** Medium

### Problem

Take two sets of integers as input.

Print:
1. The number of common elements.
2. The number of elements that are present in exactly one of the two sets.

### Sample Input

```text
5
1 2 3 4 5
4
4 5 6 7
```

### Sample Output

```text
Common elements: 2
Elements in exactly one set: 5
```

### Hint

- Use intersection to find common elements.
- Use symmetric difference to find elements present in exactly one set.
- Use `len()` to count the elements in each result.

---

## Q10. Find Unique Words in a Sentence

**Difficulty:** Medium

### Problem

Take a sentence as input. Find and print the number of unique words in the sentence.

For this question, treat uppercase and lowercase versions of a word as the same word. You may assume that the sentence contains only words separated by single spaces and no punctuation.

### Sample Input

```text
Python is easy and Python is powerful
```

### Sample Output

```text
6
```

### Hint

- Convert the sentence to lowercase using `lower()`.
- Use `split()` to get the words.
- Convert the resulting words into a set.
- Use `len()` to count the unique words.

---

# Section B: Tuple Practice (10 Questions)

## Q11. Create a Tuple and Display Its Elements

**Difficulty:** Easy

### Problem

Take `n` integers as input. Store them in a tuple and print the tuple.

### Sample Input

```text
5
10 20 30 40 50
```

### Sample Output

```text
(10, 20, 30, 40, 50)
```

### Hint

- Read the values.
- Convert the values into a tuple.
- Remember that a tuple is immutable.

---

## Q12. Find the First and Last Elements

**Difficulty:** Easy

### Problem

Take `n` integers as input and store them in a tuple.

Print the first and last elements of the tuple.

You may assume that `n` is at least 1.

### Sample Input

```text
5
12 25 36 48 60
```

### Sample Output

```text
First element: 12
Last element: 60
```

### Hint

- Use positive indexing to access the first element.
- Use negative indexing to access the last element.

---

## Q13. Print a Tuple in Reverse Order

**Difficulty:** Easy

### Problem

Take `n` integers as input and store them in a tuple. Print the elements in reverse order as a tuple.

### Sample Input

```text
5
10 20 30 40 50
```

### Sample Output

```text
(50, 40, 30, 20, 10)
```

### Hint

- Use tuple slicing.
- A negative step can move through a sequence in reverse order.

---

## Q14. Find the Sum and Average

**Difficulty:** Easy

### Problem

Take `n` integers as input and store them in a tuple.

Print the sum and average of all the numbers. Print the average up to two decimal places.

### Sample Input

```text
4
10 20 30 40
```

### Sample Output

```text
Sum: 100
Average: 25.00
```

### Hint

- Use `sum()` to calculate the total.
- Use `len()` to find the number of elements.
- Average = sum of values / number of values.
- Use formatted output to display two decimal places.

---

## Q15. Count Occurrences of an Element

**Difficulty:** Easy

### Problem

Take `n` integers as input and store them in a tuple. Then take another integer `target`.

Print how many times the target occurs in the tuple.

### Sample Input

```text
8
10 20 10 30 10 40 20 10
10
```

### Sample Output

```text
4
```

### Hint

- Use the tuple's `count()` method.
- `count(value)` returns the number of occurrences of that value.

---

## Q16. Find the Position of an Element

**Difficulty:** Easy

### Problem

Take `n` integers as input and store them in a tuple. Then take an integer `target`.

If the target exists in the tuple, print its first index. Otherwise, print `Not Found`.

You may assume that the target occurs at most once for this question.

### Sample Input 1

```text
5
10 20 30 40 50
30
```

### Sample Output 1

```text
2
```

### Sample Input 2

```text
5
10 20 30 40 50
90
```

### Sample Output 2

```text
Not Found
```

### Hint

- Use the `in` operator to check whether the target exists.
- Use the tuple's `index()` method to find its position.
- `index()` raises a `ValueError` if the element is missing, so check membership first.

---

## Q17. Extract Elements Using Slicing

**Difficulty:** Medium

### Problem

Take `n` integers as input and store them in a tuple.

Print:
1. The first three elements.
2. The last three elements.
3. All elements except the first and last elements.

You may assume that `n` is at least 5.

### Sample Input

```text
7
10 20 30 40 50 60 70
```

### Sample Output

```text
First three: (10, 20, 30)
Last three: (50, 60, 70)
Without first and last: (20, 30, 40, 50, 60)
```

### Hint

- Use slicing with a start and stop index.
- Negative indexes can help you select elements from the end.
- Remember that the stop index is excluded.

---

## Q18. Unpack Student Details

**Difficulty:** Medium

### Problem

A tuple contains a student's name, age, and city.

Take these three values as input, create a tuple, and unpack the tuple into three variables. Print the values using separate labels.

### Sample Input

```text
Aman
19
Delhi
```

### Sample Output

```text
Name: Aman
Age: 19
City: Delhi
```

### Hint

- Create a tuple containing the three values.
- Use three variables on the left side of the assignment operator to unpack the tuple.
- Make sure the number of variables matches the number of tuple elements.

---

## Q19. Swap Two Values Using Tuple Unpacking

**Difficulty:** Medium

### Problem

Take two integers `a` and `b` as input. Swap their values without using a third variable.

Print the values after swapping.

### Sample Input

```text
10
25
```

### Sample Output

```text
After swapping:
a = 25
b = 10
```

### Hint

- Python supports multiple assignment.
- You can use tuple packing and unpacking in one statement.
- Try writing the swap in a single line.

---

## Q20. Find the Largest and Smallest Values

**Difficulty:** Medium

### Problem

Take `n` integers as input and store them in a tuple.

Print the largest and smallest values.

### Sample Input

```text
6
45 12 89 23 5 67
```

### Sample Output

```text
Largest: 89
Smallest: 5
```

### Hint

- Use `max()` to find the largest value.
- Use `min()` to find the smallest value.

---

# Section C: Mixed Practice — List, Tuple, and Set (10 Questions)

## Q21. Remove Duplicates but Keep the Original List Unchanged

**Difficulty:** Easy

### Problem

Take `n` integers as input and store them in a list.

Create a set from the list to remove duplicate values. Then convert the set back into a list and print it.

Also print the original list to show that it has not changed.

The order of the resulting unique list may vary.

### Sample Input

```text
7
10 20 10 30 20 40 10
```

### Sample Output

```text
Original list: [10, 20, 10, 30, 20, 40, 10]
Unique values: [10, 20, 30, 40]
```

### Hint

- First create a list from the input.
- Convert the list into a set.
- Convert that set back into a list.
- Do not modify the original list.

---

## Q22. Find Common Elements in Two Lists

**Difficulty:** Easy

### Problem

Take two lists of integers as input.

Find the elements that are present in both lists. Print the common elements without duplicates.

### Sample Input

```text
6
10 20 30 20 40 50
5
20 60 30 70 20
```

### Sample Output

```text
{20, 30}
```

### Hint

- Convert both lists into sets.
- Use intersection (`&`) to find common elements.
- The result should be a set.

---

## Q23. Convert a List into a Tuple and Extract Values

**Difficulty:** Easy

### Problem

Take `n` integers as input and store them in a list.

Convert the list into a tuple. Print the tuple, its first element, and its last element.

You may assume that `n` is at least 1.

### Sample Input

```text
5
5 10 15 20 25
```

### Sample Output

```text
Tuple: (5, 10, 15, 20, 25)
First element: 5
Last element: 25
```

### Hint

- Use `tuple()` to convert the list into a tuple.
- Use indexing to access the first and last elements.

---

## Q24. Store Unique Names in a List and a Tuple

**Difficulty:** Medium

### Problem

Take `n` names as input. Remove duplicate names while keeping the order of their first appearance.

Print the unique names as a list and then as a tuple.

Treat names as case-sensitive. For example, `Aman` and `aman` are considered different.

### Sample Input

```text
6
Aman Riya Aman Karan Riya Neha
```

### Sample Output

```text
Unique list: ['Aman', 'Riya', 'Karan', 'Neha']
Unique tuple: ('Aman', 'Riya', 'Karan', 'Neha')
```

### Hint

- Use an empty list to store the unique names in their original order.
- Use a set to check whether a name has already been added.
- For each name, check membership in the set.
- If it is not present, add it to both the list and the set.
- Convert the final list into a tuple.

---

## Q25. Find Numbers Present in Only One List

**Difficulty:** Medium

### Problem

Take two lists of integers as input.

Print the numbers that are present in exactly one list, without duplicates.

### Sample Input

```text
5
1 2 3 4 5
4
4 5 6 7
```

### Sample Output

```text
{1, 2, 3, 6, 7}
```

### Hint

- Convert both lists into sets.
- Use symmetric difference (`^`).
- Values present in both lists should not appear in the result.

---

## Q26. Separate Even and Odd Numbers

**Difficulty:** Medium

### Problem

Take `n` integers as input and store them in a list.

Create two separate lists:
- One list containing even numbers.
- One list containing odd numbers.

Convert both lists into tuples and print them.

Keep the original order of the numbers.

### Sample Input

```text
7
10 15 20 25 30 35 40
```

### Sample Output

```text
Even tuple: (10, 20, 30, 40)
Odd tuple: (15, 25, 35)
```

### Hint

- Create two empty lists.
- Use a loop to visit each number in the original list.
- Use `% 2` to check whether a number is even or odd.
- Append each number to the correct list.
- Convert both lists into tuples.

---

## Q27. Find the Common Subjects of Three Students

**Difficulty:** Medium

### Problem

Three students have selected different subjects. Take the subjects selected by each student and store them in separate sets.

Print the subjects that all three students have selected.

### Sample Input

```text
4
Python Java C++ SQL
4
Java Python HTML SQL
3
Python Java SQL
```

### Sample Output

```text
{'Python', 'Java', 'SQL'}
```

### Hint

- Create three sets.
- Find the intersection of the first two sets.
- Find the intersection of that result with the third set.
- You can also chain intersection operations.

---

## Q28. Find the Second Largest Unique Number

**Difficulty:** Medium

### Problem

Take `n` integers as input and store them in a list.

Find the second largest **unique** number. If there are fewer than two unique numbers, print `Not Possible`.

### Sample Input 1

```text
7
10 40 20 40 30 10 50
```

### Sample Output 1

```text
40
```

### Sample Input 2

```text
4
10 10 10 10
```

### Sample Output 2

```text
Not Possible
```

### Hint

- Convert the list into a set to remove duplicates.
- Check whether at least two unique numbers exist.
- Use `sorted()` to get the values in ascending order.
- The second largest value is at index `-2` in the sorted list.

---

## Q29. Compare Two Class Attendance Records

**Difficulty:** Medium

### Problem

Two teachers recorded student roll numbers in separate lists. Some roll numbers may have been entered more than once.

Print:
1. The unique students present in both classes' records.
2. The unique students present in the first class's record but not in the second.
3. The total number of unique students across both records.

### Sample Input

```text
6
101 102 103 102 104 105
5
103 104 106 104 107
```

### Sample Output

```text
Present in both: {103, 104}
Only in first record: {101, 102, 105}
Total unique students: 7
```

### Hint

- Convert both lists into sets.
- Use intersection for students present in both records.
- Use difference for students present only in the first record.
- Use union to find all unique students.
- Use `len()` to count the unique students.

---

## Q30. Manage a Student's Subject Records

**Difficulty:** Medium

### Problem

A student has selected some subjects. The selected subjects are initially stored in a list.

Perform the following operations:

1. Convert the list into a tuple to keep a fixed record of the original subjects.
2. Create a set from the tuple to get unique subjects.
3. Take one additional subject as input and add it to the set.
4. Print the original tuple.
5. Print the updated set.
6. Print the total number of unique subjects after adding the new subject.

### Sample Input

```text
5
Python Java Python SQL C++
JavaScript
```

### Sample Output

```text
Original subjects: ('Python', 'Java', 'Python', 'SQL', 'C++')
Updated unique subjects: {'Python', 'Java', 'SQL', 'C++', 'JavaScript'}
Total unique subjects: 5
```

### Hint

- Create a list from the first set of inputs.
- Convert the list into a tuple.
- Convert the tuple into a set.
- Use `add()` to add the additional subject.
- Use `len()` to count the unique subjects.
- Adding an element to the set must not change the original tuple.

---

# End of Worksheet

**Practice advice:** Try to solve the questions in order. First understand the input, then identify which collection (list, tuple, or set) is most suitable. Use the hints only when needed, and test your code with additional inputs after solving each question.
